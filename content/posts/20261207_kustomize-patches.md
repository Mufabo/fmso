---
title: "Kustomize Patches: Changing Manifests Without Copying Them"
date: 2026-12-07
draft: false
description: "How Kustomize patches work: strategic merge patches, JSON patches, targeting many resources at once, deleting things, and the pitfalls that silently produce the wrong YAML."
summary: "A practical guide to Kustomize patches: the two patch formats, when to use which, how to target resources, how to delete fields and objects, and the traps that bite in real overlays."
tags: ["kubernetes", "kustomize", "gitops", "platform engineering"]
---

Sooner or later every Kubernetes setup needs the same app in several shapes: one replica in dev, three in prod, a debug sidecar here, a node selector there. The lazy answer is to copy the YAML and edit it. The slightly less lazy answer is a templating engine. Kustomize takes a third route: keep plain, valid manifests as a **base**, and describe the differences per environment as **patches** in an **overlay**.[^1]

Patches are the part of Kustomize that does the real work, and also the part with the most surprising behaviour. This post walks through both patch formats, how to aim them at the right resources, how to delete things, and the pitfalls that produce valid but wrong YAML.

Every example below was rendered with `kubectl kustomize` (Kustomize v5.7.1, bundled with kubectl v1.34). The output shown is what it actually printed.

## The setup: a base and an overlay

The base is ordinary Kubernetes YAML plus a `kustomization.yaml` that lists it:

```text
base/
  kustomization.yaml
  deployment.yaml
  service.yaml
  worker.yaml
overlays/
  prod/
    kustomization.yaml
    replicas-and-resources.yaml
```

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
  - worker.yaml
```

The Deployment we'll be patching has two containers, an app and a log shipper:

```yaml
# base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: app
          image: ghcr.io/example/web:1.0.0
          ports:
            - containerPort: 8080
          env:
            - name: LOG_LEVEL
              value: debug
        - name: log-shipper
          image: fluent/fluent-bit:3.1
```

`worker.yaml` is a second, smaller Deployment named `worker` (label `app: worker`) whose single container starts with `args: ["--queue=default", "--concurrency=4"]`. The Service is a plain one pointing at port 8080 and won't matter until we delete it.

You can render any directory with `kubectl kustomize <dir>` (or `kustomize build <dir>`) and apply it with `kubectl apply -k <dir>`. Rendering first and reading the output is the single best habit you can have with patches.

## The `patches` field

Modern Kustomize has one field for all patches: `patches`.[^2] Each entry provides the patch either from a file (`path`) or inline (`patch`), and optionally a `target` that says which resources it applies to:

```yaml
patches:
  - path: some-patch.yaml          # patch from a file
  - patch: |-                      # patch inline
      - op: replace
        path: /spec/replicas
        value: 3
    target:                        # optional: which resources
      kind: Deployment
      name: web
```

You will still see `patchesStrategicMerge` and `patchesJson6902` in older repos and blog posts. Both are deprecated; `kustomize edit fix` rewrites them into `patches` for you.

Kustomize decides the patch format by looking at its content. If it looks like a Kubernetes object (`apiVersion`, `kind`, `metadata`), it's a **strategic merge patch**. If it's a list of operations, it's a **JSON patch**.

## Strategic merge patches

A strategic merge patch (SMP) is a partial copy of the resource containing only the fields you want to change.[^3] Kustomize finds the resource with the same kind and name and merges the two:

```yaml
# overlays/prod/replicas-and-resources.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: app
          env:
            - name: LOG_LEVEL
              value: info
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
```

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
patches:
  - path: replicas-and-resources.yaml
```

The interesting part of the output is the containers list:

```yaml
spec:
  replicas: 3
  template:
    spec:
      containers:
      - env:
        - name: LOG_LEVEL
          value: info
        image: ghcr.io/example/web:1.0.0
        name: app
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 250m
            memory: 256Mi
      - image: fluent/fluent-bit:3.1
        name: log-shipper
```

The patch didn't replace the containers list with a one-element list. It found the container **named** `app`, merged into it, left `log-shipper` alone, and within `env` it found the variable named `LOG_LEVEL` and changed its value. That's the "strategic" part: for built-in Kubernetes types, certain lists have a **merge key** (`name` for containers and env vars, `containerPort` for ports, and so on), and SMP merges list items by that key instead of by position.

This is why SMPs are the default choice: they read like the resource itself, they don't care about list order, and they survive the base adding another container.

## JSON patches

A JSON patch (RFC 6902) is a list of explicit operations: `add`, `remove`, `replace`, `move`, `copy` and `test`, each with a `path` into the document.[^4] JSON patches always need a `target`, because they carry no kind or name of their own:

```yaml
patches:
  - target:
      kind: Deployment
      name: web
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 3
      - op: add
        path: /spec/template/spec/containers/0/args
        value: ["--metrics"]
      - op: remove
        path: /spec/template/spec/containers/1
      - op: add
        path: /metadata/annotations
        value:
          example.com/owner: team-web
```

Result:

```yaml
metadata:
  annotations:
    example.com/owner: team-web
  labels:
    app: web
  name: web
spec:
  replicas: 3
  # selector and pod labels unchanged
  template:
    spec:
      containers:
      - args:
        - --metrics
        env:
        - name: LOG_LEVEL
          value: debug
        image: ghcr.io/example/web:1.0.0
        name: app
        ports:
        - containerPort: 8080
```

JSON patches are precise and dumb. `containers/0` means "whatever is first", not "the container called app". If someone reorders the base, the patch keeps applying, to the wrong container. On the other hand, they can do things SMP can't express cleanly:

- **Append to a list without a merge key** with the special index `-`: `path: /spec/template/spec/containers/0/args/-`.
- **Make small, deep edits** in two lines instead of repeating ten lines of SMP scaffolding, including removing one item from a plain list by index (say, a single flag from `args`).
- **Work on custom resources**, where SMP has no merge keys to go on (more on that below).
- **Escape awkward keys**: `/` in a key becomes `~1` and `~` becomes `~0`, so the annotation `example.com/owner` is addressed as `/metadata/annotations/example.com~1owner`.

One gotcha: `add` on `/metadata/annotations` *replaces* the whole annotations map if one already exists. To add a single key without clobbering the others, target the key directly (`/metadata/annotations/example.com~1owner`). But that only works if the parent already exists: JSON patches follow RFC 6902 strictly, and a missing intermediate map or list fails the build:

```text
error: add operation does not apply: doc is missing path: "/spec/template/spec/nodeSelector/foo": missing value
```

Confusingly, top-level `/metadata/annotations/<key>` *does* work on a resource with no annotations, because Kustomize keeps its own bookkeeping annotations on every resource during the build and strips them before printing. Pod annotations (`/spec/template/metadata/annotations/<key>`), labels on a resource without any, or `nodeSelector/<key>` all fail. So JSON patches suit "I know exactly what's there". When a map may or may not exist, an SMP is the easier tool, because it creates whatever is missing.

## Targeting: one patch, many resources

A `target` selects resources by any combination of `group`, `version`, `kind`, `name`, `namespace`, `labelSelector` and `annotationSelector`. `name` and `namespace` accept regular expressions, and Kustomize anchors them for you: `name: web` matches exactly `web`, not `web-canary`, so there's no need to write `^web$`. For a prefix match you have to say so (`name: web-.*`). `labelSelector` is not a regex; it uses the usual Kubernetes selector syntax (`app=web`, `tier in (api,worker)`).

When you give an SMP a target, the `metadata.name` inside the patch is ignored and the patch applies to every match.

That makes cluster-wide policies easy. This overlay adds a security context and a node selector to *every* Deployment, and appends a flag only to the worker:

```yaml
patches:
  - target:
      kind: Deployment
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: not-important
      spec:
        template:
          spec:
            securityContext:
              runAsNonRoot: true
            nodeSelector:
              kubernetes.io/arch: amd64
  - target:
      kind: Deployment
      labelSelector: app=worker
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/args/-
        value: --metrics
```

Both `web` and `worker` get the security context and node selector; only `worker` ends up with `--queue=default`, `--concurrency=4`, `--metrics`.

## Deleting things

Patches can remove as well as add. With SMP you use the `$patch: delete` directive. On a list item it removes that item, matched by its merge key. On a whole resource it removes the resource from the output:

```yaml
patches:
  # drop the log-shipper sidecar
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: web
      spec:
        template:
          spec:
            containers:
              - name: log-shipper
                $patch: delete
  # drop the Service entirely
  - patch: |-
      $patch: delete
      apiVersion: v1
      kind: Service
      metadata:
        name: web
```

The rendered output contains only the Deployment, with a single `app` container.

To remove a single field or map key, set it to `null` in the patch:

```yaml
patches:
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: web
      spec:
        template:
          spec:
            containers:
              - name: app
                ports: null
```

The `app` container comes out without its `ports` list; everything else stays. `$patch: delete`'s sibling, `$patch: replace`, makes a map or list in the patch replace the base's version wholesale instead of merging into it.

In JSON patch terms the same thing is just `op: remove`, with the usual caveat that list items are addressed by index.

## Pitfalls

### Lists without a merge key are replaced, not merged

Merge keys exist only on some lists. `args` and `command` are plain string lists, so an SMP *replaces* them. The worker's base has `args: ["--queue=default", "--concurrency=4"]`. This patch looks like it adds a flag:

```yaml
containers:
  - name: worker
    args: ["--metrics"]
```

but the output is:

```yaml
containers:
- args:
  - --metrics
  image: ghcr.io/example/worker:1.0.0
  name: worker
```

The other two flags are gone. To append, use a JSON patch with `/args/-`, as in the targeting example above.

### Custom resources don't merge strategically

Merge keys come from the Go types of the built-in Kubernetes API. Kustomize doesn't know them for CRDs such as cert-manager's `Certificate`, Argo CD's `Application` or Prometheus' `ServiceMonitor`, so **every list** in an SMP against a custom resource is replaced. Patching a Certificate with `dnsNames: [api.example.com]` leaves exactly one name, not three. In practice, the answer is a JSON patch. Kustomize does let you supply the missing merge keys through the `openapi` field,[^5] but that means extracting and maintaining an OpenAPI schema file for the CRD, which few teams bother with.

### A typo'd target fails silently

Without a `target`, an SMP that matches nothing is a hard error, which is what you want:

```text
Error: no resource matches strategic merge patch "Deployment.v1.apps/wbe.[noNs]": ...
```

*With* a `target`, a patch that matches nothing applies to nothing and the build succeeds. A `name: wbe` typo, a label selector that's slightly off, or a resource renamed in the base, and your prod overlay quietly loses its replica count. Diffing the rendered output in CI (for example `kubectl diff -k`, or a rendered-manifests check in your GitOps pipeline) is how you catch this.

### Overlays can only reach downwards

Kustomize's load restrictor refuses files outside the kustomization's own directory tree. An overlay can reference `../../base` as a *kustomization directory*, but not `../../base/worker.yaml` as a single file:

```text
error: ... security; file '.../base/worker.yaml' is not in or below '.../overlays/prod'
```

Either list the file in the base's `kustomization.yaml`, or split shared pieces into their own small kustomization (or a component, see below) and reference the directory. `--load-restrictor LoadRestrictionsNone` turns the check off, but it's usually a sign the layout wants restructuring.

### Target original names, not prefixed ones

`namePrefix`, `namespace`, `labels` and `images` are transformers too, and you might expect patches to see their results. Within the same kustomization they don't, because `patches` runs first. Patches match against the resource's name as written in the base, before the overlay's own `namePrefix` is applied, so write `name: web`, not `name: prod-web`. The same ordering means a patch's `labelSelector` won't match a label added by that overlay's `labels:` field. It cuts the other way too: `images:` will happily rewrite an image that a patch just introduced.

The same holds through layers. If the base itself sets `namePrefix: base-`, the overlay's patch with `name: web` still finds `prod-base-web`, because Kustomize remembers each resource's original name. (`name: base-web` works too, but there's no reason to couple the overlay to the base's prefix.) When in doubt, render it.

## Patches or something else?

Patches are the general tool, but not always the best one:

- **Image tags**: use the `images` field. It's one line and doesn't care where the container lives.
- **Replica counts**: the `replicas` field does exactly that.
- **Copying a value from one resource into another** (a Service name into an Ingress, a ConfigMap hash into an env var): use `replacements`.[^6]
- **Optional features shared across overlays** (monitoring sidecars, an "enable TLS" bundle): put the patches in a `Component` and include it with `components:` from whichever overlays need it.[^7]

My rule of thumb: built-in resource, structural change → strategic merge patch. Custom resource, appending to a plain list, or a single surgical removal → JSON patch. And always look at the rendered YAML before trusting it.

## References

[^1]: [Declarative Management of Kubernetes Objects Using Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/), Kubernetes documentation.
[^2]: [patches](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/patches/), Kustomize reference, Kubernetes SIG CLI.
[^3]: [Strategic Merge Patch](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-api-machinery/strategic-merge-patch.md), Kubernetes community, SIG API Machinery.
[^4]: [RFC 6902: JavaScript Object Notation (JSON) Patch](https://datatracker.ietf.org/doc/html/rfc6902), IETF.
[^5]: [openapi](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/openapi/), Kustomize reference, Kubernetes SIG CLI.
[^6]: [replacements](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/replacements/), Kustomize reference, Kubernetes SIG CLI.
[^7]: [Kustomize Components](https://kubectl.docs.kubernetes.io/guides/config_management/components/), Kustomize guides, Kubernetes SIG CLI.
