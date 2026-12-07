---
title: "Under the Hood of Kubernetes DNS: How Pods Find Each Other (and Why It Breaks)"
date: 2026-12-07
draft: true
description: "How DNS works inside a Kubernetes cluster: CoreDNS and its Corefile, the records it serves for Services and Pods, the resolv.conf the kubelet writes, the ndots:5 trap, dnsPolicy, NodeLocal DNSCache, NetworkPolicy for DNS, Cilium Local Redirect Policy, and a troubleshooting playbook."
summary: "Pod IPs are disposable, so Kubernetes gives everything a DNS name. Here is how CoreDNS answers those names, why a single outbound call can turn into eight DNS queries, and what to change before DNS becomes your next outage."
tags: ["kubernetes", "dns", "coredns", "networking", "cilium"]
categories: ["Programming"]
---

In traditional infrastructure, IP addresses are long-lived. In Kubernetes, Pod IPs are disposable: Pods scale, get rescheduled onto other nodes, and receive a new IP every time they're recreated. Kubernetes solves this with an internal DNS layer that turns those unstable IPs into predictable names. When it works, nobody thinks about it. When it doesn't, the symptoms are latency spikes and timeouts that look like everything *except* DNS.

This post covers how cluster DNS works, the records it serves, how a Pod's resolver is configured, and the production changes that keep DNS from becoming the bottleneck. It builds on the general [DNS post]({{< relref "20261113_dns-how-the-internet-finds-anything.md" >}}), which explains resolvers, `resolv.conf` and `ndots` outside of Kubernetes.

## CoreDNS: the cluster's name server

Kubernetes clusters run **CoreDNS** as a Deployment in `kube-system`, behind a Service that is still called `kube-dns` for backward compatibility.[^1] CoreDNS watches Services and EndpointSlices through the Kubernetes API and answers queries from that in-memory view. Its configuration is a `Corefile` stored in the `coredns` ConfigMap. The one kubeadm installs looks like this:

```text
.:53 {
    errors
    health {
       lameduck 5s
    }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
       pods insecure
       fallthrough in-addr.arpa ip6.arpa
       ttl 30
    }
    prometheus :9153
    forward . /etc/resolv.conf {
       max_concurrent 1000
    }
    cache 30
    loop
    reload
    loadbalance
}
```

The plugins that matter most:[^2]

- **`kubernetes`** answers queries for the cluster domain (`cluster.local`) with Service ClusterIPs or Pod IPs.
- **`forward`** sends everything else (`github.com`, `api.stripe.com`) to upstream resolvers. `/etc/resolv.conf` here is the CoreDNS Pod's own file, which, because CoreDNS runs with `dnsPolicy: Default`, is the node's resolver configuration.
- **`cache`** keeps answers in memory for up to 30 seconds, which takes load off the upstream resolvers.
- **`loop`** detects forwarding loops, for example when the node's `/etc/resolv.conf` points at a local `systemd-resolved` stub (`127.0.0.53`), which inside the CoreDNS Pod means CoreDNS itself. CoreDNS then exits on purpose, which shows up as `CrashLoopBackOff`.
- **`prometheus`** exposes metrics on port 9153, which the troubleshooting section below uses.

### The records CoreDNS serves

| Resource | Name | Returns | Typical use |
|---|---|---|---|
| **ClusterIP Service** | `<service>.<ns>.svc.cluster.local` | One `A`/`AAAA` record: the ClusterIP | Ordinary REST/gRPC calls |
| **Headless Service** (`clusterIP: None`) | `<service>.<ns>.svc.cluster.local` | One `A`/`AAAA` record per ready Pod | Client-side load balancing, peer discovery |
| **StatefulSet Pod** (behind a headless Service) | `<pod>.<service>.<ns>.svc.cluster.local` | The IP of that one Pod | Databases and other clustered software (Kafka, PostgreSQL, Cassandra) |
| **Named port** | `_<port-name>._<proto>.<service>.<ns>.svc.cluster.local` | `SRV` records with port number and target host | Port discovery |
| **ExternalName Service** | `<service>.<ns>.svc.cluster.local` | A `CNAME` to the external name | Giving an external dependency an in-cluster name |
| **Pod** | `<pod-ip-with-dashes>.<ns>.pod.cluster.local` | The Pod's IP | Rarely needed. With `pods insecure` CoreDNS doesn't even check that the Pod exists |

Kubernetes documents these records in its DNS specification.[^3]

## Inside /etc/resolv.conf and the ndots:5 trap

When the kubelet starts a Pod in the `production` namespace, it writes this `/etc/resolv.conf` into the container:

```text
nameserver 10.96.0.10
search production.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

- **`nameserver`** is the ClusterIP of the `kube-dns` Service.
- **`search`** makes short names work: `http://payments-api` resolves as `payments-api.production.svc.cluster.local`, and `redis.data` finds the `redis` Service in the `data` namespace via `svc.cluster.local`.
- **`options ndots:5`** tells the resolver that any name with **fewer than five dots** is tried with every search suffix first, and only then as the name it is.

That last line is expensive. `api.github.com` has two dots, so a single outbound HTTP call with glibc's resolver goes through the whole search list before the real name:

```text
api.github.com.production.svc.cluster.local   A + AAAA  → NXDOMAIN
api.github.com.svc.cluster.local              A + AAAA  → NXDOMAIN
api.github.com.cluster.local                  A + AAAA  → NXDOMAIN
api.github.com.                               A + AAAA  → answer
```

That's **eight queries for one lookup**. If the node adds search domains of its own, which many cloud providers do, there are more. At high request rates this multiplies the load on CoreDNS and adds latency to every outbound call. It also makes the conntrack race described below more likely.

### Controlling resolution with dnsPolicy

A Pod's `spec.dnsPolicy` decides what goes into its `resolv.conf`:[^3]

- **`ClusterFirst`** (the default): use CoreDNS. Names outside the cluster domain are forwarded upstream.
- **`ClusterFirstWithHostNet`**: needed for `hostNetwork: true` Pods that still have to resolve Services. With plain `ClusterFirst`, a host-network Pod silently falls back to `Default`.
- **`Default`**: despite the name, *not* the default. The Pod inherits the node's resolver configuration and bypasses CoreDNS.
- **`None`**: ignore everything above, and take `nameservers`, `searches` and `options` from `spec.dnsConfig`.

## Production changes that prevent outages

### 1. Lower ndots, or use trailing dots

For workloads that call external APIs a lot, lower `ndots` in the Pod spec:

```yaml
spec:
  dnsConfig:
    options:
      - name: ndots
        value: "2"
```

With `ndots:2`, `api.github.com` is looked up as-is first, and short names like `payments-api` and `redis.data` still go through the search list.

The other option is a fully qualified name with a trailing dot, such as `api.stripe.com.`, which skips the search list completely. Use it in configuration you control, like connection strings for databases and caches. Be careful with it in HTTPS URLs: the trailing dot ends up in the `Host` header and the TLS server name, and some servers and proxies reject it.

### 2. Run NodeLocal DNSCache

Without a local cache, every DNS query from a Pod is a UDP packet to a ClusterIP, which kube-proxy DNATs to a CoreDNS Pod, possibly on another node, creating a conntrack entry on the way. glibc sends the `A` and `AAAA` queries in parallel from the same socket, and a race in conntrack can drop one of them. The client then waits for its timeout and retries, which shows up as the infamous **5-second DNS delay**.[^4] [^5]

**NodeLocal DNSCache** fixes this by running a caching DNS server on every node as a DaemonSet, listening on a link-local address (`169.254.20.10` by convention). It adds `NOTRACK` rules so queries to it skip conntrack, and it sends cache misses for `cluster.local` on to CoreDNS **over TCP**, which doesn't suffer from the race:[^6]

```text
┌──────────────────────── worker node ─────────────────────────┐
│                                                              │
│  Pod ──(1) UDP/TCP :53──▶ node-local-dns                     │
│      ◀──(2) cache hit────  169.254.20.10 (and 10.96.0.10     │
│                            in iptables mode), NOTRACK        │
└───────────────────────────────────┬──────────────┬───────────┘
            (3) miss for cluster.local, over TCP    │ (4) miss for anything
                                    ▼              ▼     else
                         CoreDNS (any node)    upstream resolver
                                    │          from the node's
                                    └────────▶ /etc/resolv.conf
```

1. The Pod sends its query to the local cache, either to `169.254.20.10` or, in iptables mode, to the unchanged `10.96.0.10`, which the cache also binds on every node.
2. A cache hit is answered on the node, without crossing the network and without conntrack.
3. A miss for `cluster.local` goes to CoreDNS over TCP, through a separate `kube-dns-upstream` Service.
4. A miss for any other domain goes straight to the upstream resolvers in the node's `/etc/resolv.conf`, **without passing through CoreDNS**. Stub domains and conditional forwarders you configured in the CoreDNS `Corefile` therefore don't apply to those names. Configure them in the node-local-dns `Corefile` as well.

The manifest is maintained in the Kubernetes repository, with placeholders you fill in for your cluster. The documented installation for a cluster whose kube-proxy runs in **iptables mode** is:[^6]

```sh
curl -LO https://raw.githubusercontent.com/kubernetes/kubernetes/master/cluster/addons/dns/nodelocaldns/nodelocaldns.yaml

kubedns=$(kubectl get svc kube-dns -n kube-system -o jsonpath='{.spec.clusterIP}')
domain=cluster.local
localdns=169.254.20.10

sed -i "s/__PILLAR__LOCAL__DNS__/$localdns/g; s/__PILLAR__DNS__DOMAIN__/$domain/g; s/__PILLAR__DNS__SERVER__/$kubedns/g" nodelocaldns.yaml

kubectl create -f nodelocaldns.yaml
```

The two remaining placeholders, `__PILLAR__CLUSTER__DNS__` and `__PILLAR__UPSTREAM__SERVERS__`, are filled in by the node-local-dns Pods themselves at startup. They resolve to the `kube-dns-upstream` Service and the node's resolvers. Don't replace them with the `kube-dns` ClusterIP: in iptables mode the cache binds that address itself, so it would forward to itself.

In iptables mode, nothing about existing Pods has to change. They keep sending queries to `10.96.0.10`, which now ends at the local cache.

In **IPVS mode**, kube-proxy already binds the ClusterIP to its `kube-ipvs0` interface, so the cache can't bind it too. The documented `sed` command is different: it removes the ClusterIP from the cache's listen addresses. Then you point the kubelet at the cache with `clusterDNS: [169.254.20.10]` in its configuration. That only affects Pods created afterwards, so restart workloads to pick it up.

### 3. Scale CoreDNS and allow DNS in NetworkPolicies

kubeadm deploys two CoreDNS replicas, whatever the cluster size. The `cluster-proportional-autoscaler` scales them with the number of nodes or cores.[^7]

When you lock egress down with a default-deny NetworkPolicy, DNS is the first thing that breaks. Allow **both UDP and TCP on port 53**: resolvers fall back to TCP when a response is truncated, and NodeLocal DNSCache uses TCP towards CoreDNS anyway.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
        - ipBlock:
            cidr: 169.254.20.10/32
        - ipBlock:
            cidr: 10.96.0.10/32
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

The first peer allows queries that reach the CoreDNS Pods after kube-proxy translated the ClusterIP. The two `ipBlock` peers are only there for NodeLocal DNSCache: its Pods use the host network, so a `podSelector` can't match them, and with `NOTRACK` the destination stays `169.254.20.10` or `10.96.0.10` instead of being translated to a Pod IP. Whether a NetworkPolicy sees the address before or after translation is up to the network plugin,[^8] so test this with your CNI rather than assuming it.

## NodeLocal DNSCache with Cilium: Local Redirect Policy

If you run **Cilium** with `kubeProxyReplacement: true`, standard NodeLocal DNSCache stops working the way you expect. Cilium's eBPF socket-level load balancer translates connections to `10.96.0.10` into a CoreDNS Pod IP inside the Pod's network namespace, at `connect()`/`sendmsg()` time. The packets never reach the address the cache bound, so the iptables tricks above don't apply.

Cilium's answer is a **Local Redirect Policy** (LRP): you run node-local-dns as an ordinary Pod-network Pod (`hostNetwork: false`, started with `-setupinterface=false` and `-setupiptables=false`, its `Corefile` binding `0.0.0.0`), and Cilium redirects traffic for the `kube-dns` Service to the cache Pod on the same node.[^9] LRPs have to be enabled first, with the Helm value `localRedirectPolicy=true`.

```yaml
apiVersion: cilium.io/v2
kind: CiliumLocalRedirectPolicy
metadata:
  name: nodelocaldns
  namespace: kube-system
spec:
  redirectFrontend:
    serviceMatcher:
      serviceName: kube-dns
      namespace: kube-system
  redirectBackend:
    localEndpointSelector:
      matchLabels:
        k8s-app: node-local-dns
    toPorts:
      - port: "53"
        name: dns
        protocol: UDP
      - port: "53"
        name: dns-tcp
        protocol: TCP
```

| | Standard NodeLocal DNSCache | NodeLocal DNSCache with Cilium LRP |
|---|---|---|
| **How traffic gets there** | Dummy interface with `169.254.20.10` plus iptables rules on the host | Cilium rewrites the `kube-dns` Service to the local cache Pod in eBPF |
| **Privileges** | `hostNetwork: true` and `NET_ADMIN` | Ordinary Pod network, no extra capabilities |
| **Visibility** | Queries leave the Pod network, so Cilium sees less of them | Queries stay Pod-to-Pod traffic, visible to Hubble and to Cilium's DNS-aware policies |

A few gotchas:

1. Cilium applies egress policies *after* the redirect, so client Pods need egress to port 53 on **both** the CoreDNS Pods (`k8s-app: kube-dns`) and the cache Pods (`k8s-app: node-local-dns`).
2. A redirect doesn't affect sockets that are already open. Restart client Pods after the first rollout.
3. Cilium doesn't support changing an LRP in place. To change one, delete it and create it again.

## Troubleshooting playbook

1. **Separate cluster DNS from external DNS.** Start a debug Pod with real DNS tools. Avoid `busybox`: its `nslookup` has a long history of mishandling search domains, and it produces misleading failures.

   ```sh
   kubectl run dnsutils --rm -it --restart=Never \
     --image=registry.k8s.io/e2e-test-images/jessie-dnsutils:1.3 -- bash
   # inside the Pod:
   nslookup kubernetes.default
   nslookup github.com
   cat /etc/resolv.conf
   ```

   If `kubernetes.default` fails, the problem is between the Pod and CoreDNS: network, NetworkPolicy, or CoreDNS itself. If it works but `github.com` returns `SERVFAIL`, CoreDNS can't reach its upstream resolvers.[^10]

2. **Check the CoreDNS Pods and their endpoints.** Look for restarts (`OOMKilled`, `CrashLoopBackOff` from the `loop` plugin) and for an empty EndpointSlice:

   ```sh
   kubectl get pods -n kube-system -l k8s-app=kube-dns
   kubectl get endpointslices -n kube-system -l kubernetes.io/service-name=kube-dns
   kubectl logs -n kube-system -l k8s-app=kube-dns
   ```

   To see every query, temporarily add the `log` plugin to the `Corefile`. The `reload` plugin picks up the change within a couple of minutes, without a restart.

3. **Read the metrics.** CoreDNS exposes Prometheus metrics on port 9153 and node-local-dns on 9253. Watch `coredns_dns_responses_total{rcode="SERVFAIL"}` for upstream problems, and `coredns_dns_request_duration_seconds` to see whether DNS latency explains the timeouts in your application.

## Bottom line

Cluster DNS is a single Deployment that every Pod depends on for every outbound connection. Most DNS trouble in Kubernetes comes from three things: `ndots:5` multiplying queries, conntrack dropping UDP packets, and NetworkPolicies that forget TCP. Lower `ndots` for workloads that talk to the outside world, run NodeLocal DNSCache (with an LRP on Cilium), scale CoreDNS with the cluster, and keep a debug Pod with real DNS tools at hand.

## References

[^1]: [Using CoreDNS for Service Discovery](https://kubernetes.io/docs/tasks/administer-cluster/coredns/), Kubernetes documentation.
[^2]: [CoreDNS plugins](https://coredns.io/plugins/), CoreDNS documentation: `kubernetes`, `forward`, `cache`, `loop`, `log`, `reload` and `prometheus`.
[^3]: [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/), Kubernetes documentation, and [Kubernetes DNS-Based Service Discovery](https://github.com/kubernetes/dns/blob/master/docs/specification.md), the DNS specification in the kubernetes/dns repository.
[^4]: [Racy conntrack and DNS lookup timeouts](https://www.weave.works/blog/racy-conntrack-and-dns-lookup-timeouts), Weaveworks blog.
[^5]: [A reason for unexplained connection timeouts on Kubernetes/Docker](https://tech.xing.com/a-reason-for-unexplained-connection-timeouts-on-kubernetes-docker-abd041cf7e02), XING engineering blog.
[^6]: [Using NodeLocal DNSCache in Kubernetes Clusters](https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/), Kubernetes documentation.
[^7]: [Autoscale the DNS Service in a Cluster](https://kubernetes.io/docs/tasks/administer-cluster/dns-horizontal-autoscaling/), Kubernetes documentation.
[^8]: [Network Policies: what you can't do (at least, not yet)](https://kubernetes.io/docs/concepts/services-networking/network-policies/), Kubernetes documentation, on IP rewriting before or after NetworkPolicy processing.
[^9]: [Local Redirect Policy](https://docs.cilium.io/en/stable/network/kubernetes/local-redirect-policy/), Cilium documentation, including the node-local-dns example.
[^10]: [Debugging DNS Resolution](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/), Kubernetes documentation.
