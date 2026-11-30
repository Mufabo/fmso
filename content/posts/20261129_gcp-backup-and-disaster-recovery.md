---
title: "Backup and Disaster Recovery in Google Cloud"
date: 2026-11-30
draft: false
description: "How to protect workloads on Google Cloud: zones and regions as failure domains, RPO and RTO, snapshots and Persistent Disk replication, Cloud Storage soft delete and locks, database backups and PITR, the Backup and DR Service with immutable vaults, quotas, capacity and SLAs, and the account-level disasters most plans forget."
summary: "In April 2023 a water leak took down most of Google Cloud's Paris region. In 2024 a misconfigured deletion wiped a customer's private cloud in two regions at once. Here is what zones, regions and backups in GCP actually protect you from, and what they don't."
tags: ["gcp", "google cloud", "backup", "disaster recovery", "cloud", "storage"]
---

On 25 April 2023, a cooling pipe leaked in a data center in Google Cloud's Paris region, `europe-west9`. Water reached the battery room and a fire followed. Google's status page soon spoke of a "multi-cluster failure" and a shutdown of multiple zones, and expected "general unavailability of the europe-west9 region".[^1] Zone `europe-west9-a` stayed offline for weeks.[^2]

A year later, Google Cloud deleted the entire VMware Engine private cloud of UniSuper, an Australian pension fund, because a parameter had been left blank during setup. UniSuper had duplicated its environment across two regions. The deletion removed both. What saved them were backups in Cloud Storage that the deletion didn't touch, plus copies they kept with another provider.[^3]

The two incidents show the two halves of disaster recovery. The first is about **location**: how many independent places hold your data. The second is about **independence**: whether one mistake, one compromised account or one bad automation run can reach every copy at once. Replicas solve the first. Only backups solve the second.

This post covers how Google Cloud's zones and regions behave as failure domains, how to choose RPO and RTO, and then the concrete tools per service: Compute Engine disks, Cloud Storage, databases, GKE and the Backup and DR Service. It ends with the account-level disasters that most plans forget, and with restore testing.

If you run Kubernetes, the [Kubernetes Backup and Disaster Recovery](/posts/20261117_kubernetes-backup-and-disaster-recovery/) post on this blog covers the cluster side in more depth.

## Zones and regions are your failure domains

Google Cloud is organised into **regions** (such as `europe-west3`, Frankfurt), each made of usually three **zones** (`europe-west3-a`, `-b`, `-c`).[^4] Each zone is its own failure domain with separate power, cooling and networking, and the zones of a region are connected by low-latency links. Resources come in three scopes:

- **Zonal**: a VM, a zonal Persistent Disk, a zonal GKE cluster. If the zone goes down, so does the resource.
- **Regional**: a regional disk, a regional GKE cluster, a regional Cloud Storage bucket, a Cloud SQL instance with high availability. These survive the loss of one zone.
- **Multi-regional or global**: multi-region buckets, multi-region Spanner and Firestore, global load balancers. These survive the loss of a region.

The Paris incident is the reason not to treat zones as fully independent. Zones of a region can share buildings, and a fire or flood doesn't care about the logical split. Google's own DR guidance states that a regional outage is a scenario you have to plan for.[^5] A good working assumption:

- **Multi-zone** protects you from hardware failures, maintenance and most zonal incidents. It is cheap and should be the default for anything that matters.
- **Multi-region** protects you from rare but real events like Paris. Whether you need it depends on your RTO.
- **Neither** protects you from deletion, corruption, ransomware or a lost account. That needs backups that live outside the blast radius.

## Start with RPO and RTO

Two numbers decide everything that follows:

- **RPO (Recovery Point Objective)**: how much data you can afford to lose, measured in time. A daily snapshot gives an RPO of up to 24 hours.
- **RTO (Recovery Time Objective)**: how long you can afford to be down.

Google's DR planning guide sorts the answers into three patterns,[^6] which map well onto cost:

| Pattern | What runs in the DR region | Typical RTO | Cost |
|---|---|---|---|
| **Cold** | Nothing. Backups and images, plus infrastructure as code to rebuild. | Hours to a day | Storage only |
| **Warm** | A scaled-down copy, with data replicated. Scale up on failover. | Minutes to an hour | Replication plus a small footprint |
| **Hot** | A full copy serving traffic (active-active), or a ready standby. | Seconds to minutes | Roughly double |

Pick per workload, not per company. A stateless frontend can be cold: redeploy it from the container image. A payments database might need warm replication with an RPO of seconds. A build cache needs nothing at all.

The cold pattern only works if you can actually rebuild. If your VPC, firewall rules, IAM bindings and service accounts were clicked together in the console, "restore from backup" includes reconstructing all of that from memory under pressure. Keep the infrastructure in Terraform or a similar tool (see [Infrastructure as Code](/posts/20261116_infrastructure-as-code/)), and keep that code outside the project it describes.

## Compute Engine: disks, snapshots and replication

A VM's state lives on its disks, so protecting VMs mostly means protecting disks. Google Cloud offers four mechanisms that differ in what they protect against.

### Standard and archive snapshots

A **snapshot** is a point-in-time, incremental copy of a disk. The first snapshot copies the whole disk; later ones store only the changed blocks. Unless you change the project's snapshot settings, standard and archive snapshots are stored in the **Cloud Storage multi-region nearest to the source disk**: a disk in `us-central1` lands in the `us` multi-region.[^7] So a plain snapshot already survives the loss of the disk's region. You can restrict the location, for example to a single region for data residency reasons, but then you give that property up.

**Archive snapshots** cost less to store and more to restore, which suits long retention for compliance.[^8]

Don't take snapshots by hand. A **snapshot schedule** is a resource policy that you attach to disks; it takes snapshots at a fixed interval and deletes them after a retention period:[^9]

```bash
gcloud compute resource-policies create snapshot-schedule daily-7d \
    --region=europe-west3 \
    --daily-schedule \
    --start-time=02:00 \
    --max-retention-days=7 \
    --on-source-disk-delete=keep-auto-snapshots

gcloud compute disks add-resource-policies app-data \
    --zone=europe-west3-a \
    --resource-policies=daily-7d
```

`--on-source-disk-delete=keep-auto-snapshots` matters: without it, the "delete the disk" mistake can take its snapshots along.

Snapshots are crash-consistent by default: the same state as pulling the power cord. File systems survive that; databases usually do too, but not always cleanly. For databases on VMs, either flush and freeze the application before the snapshot (on Linux, Compute Engine can run pre and post scripts for application-consistent snapshots), or rely on the database's own backup tooling instead.

### Instant snapshots

**Instant snapshots** are taken in seconds and restored quickly, but they are stored in the same zone or region as the source disk.[^7] Think of them as an undo button before a risky change (an OS upgrade, a schema migration), not as a backup. If the zone burns down, they go with it.

### Machine images

A **machine image** captures a whole VM: all its disks plus the configuration (machine type, metadata, network interfaces, service account).[^10] Snapshots give you the data back; machine images give you the VM back. They are useful for cold DR of hand-built servers, which is another way of saying they are a stopgap until those servers are built from code.

### Regional disks and asynchronous replication

Snapshots have an RPO equal to their interval. When that's too much, replicate the disk itself:

- **Regional Persistent Disk** (and Hyperdisk Balanced High Availability) replicates **synchronously** between two zones of the same region.[^11] If the zone of the VM fails, you attach the disk to a VM in the other zone with no data loss. RPO zero, RTO minutes, but only for a zonal failure.
- **Asynchronous Replication** copies a disk to a disk in a **second region**. Google says it typically achieves an RPO under a minute, depending on how fast the disk changes, and failover takes minutes: stop the replication and attach the secondary disk to a VM in the other region.[^12] It only works between supported region pairs, and Google explicitly doesn't detect the outage for you: you decide when to fail over.

Both are replication. If ransomware encrypts the primary disk, the replica faithfully encrypts too. They complement snapshots; they don't replace them.

## Cloud Storage: location, versions and locks

For buckets, the location type is the first DR decision:[^13]

- **Region**: data stored redundantly across zones of one region.
- **Dual-region**: two specific regions you choose. Optional **turbo replication** gives a 15-minute RPO target for newly written objects; without it, most objects replicate within an hour.
- **Multi-region**: a large area such as `EU` or `US`.

That handles location. For independence, Cloud Storage has three layers, each stronger than the last:

1. **Soft delete** is on by default with a 7-day window, configurable from 7 to 90 days.[^14] Deleted or overwritten objects can be restored during that window. It's the cheapest protection against `gsutil rm -r` accidents, so don't turn it off to save a few cents.
2. **Object Versioning** keeps noncurrent versions of overwritten or deleted objects until a lifecycle rule removes them.[^15] Combine it with a lifecycle rule like "delete noncurrent versions after 30 days, keep at most 5" or the bill grows without bound.
3. **Retention policies with Bucket Lock** and **object retention lock** make objects impossible to delete or overwrite before a retention period ends, for anyone, including project owners.[^16] Once a bucket's retention policy is locked, it can't be removed or shortened. This is the WORM (write once, read many) storage that protects against ransomware and malicious admins. Test with an unlocked policy first: a locked mistake lasts until the retention expires.

For backups specifically, write them to a bucket **in a separate project** with a locked retention policy, and give the workload's service account only permission to create objects, never to delete them. Then a compromised workload can add backups but not destroy them.

## Databases

Managed databases have their own backup mechanisms, and they are almost always better than snapshotting the underlying disk.

### Cloud SQL

- **Automated backups** run daily, default to multi-region storage nearest the instance (unless you pin them to a single region), and are kept for 7 backups by default (configurable). **Point-in-time recovery** (PITR) uses transaction logs to restore to any second within the log retention window.[^17] Turn PITR on: it turns "we lost everything since 2 a.m." into "we lost nothing before the bad `DELETE`".
- **High availability** keeps a standby in a second zone and fails over automatically. That's zonal protection, not backup.
- **Cross-region read replicas** can be promoted in a regional outage, giving warm DR with an RPO of the replication lag.
- **Deleting the instance** has historically been the sharpest edge: by default, Cloud SQL deletes all of an instance's backups along with it. You can enable **retained backups**, which survive instance deletion, or take a **final backup** at deletion time.[^18] Enable retained backups on every instance that matters. And enable deletion protection.

### Spanner

Spanner offers **multi-region configurations** that survive the loss of a region with RPO zero, plus **backups** and **PITR** with a version retention period of up to 7 days.[^19] As always, multi-region covers availability; backups and PITR cover mistakes.

### Firestore

Firestore supports **scheduled backups** (daily or weekly, kept up to 14 weeks) and **PITR** for the last 7 days.[^20] Neither is on by default.

### BigQuery

BigQuery keeps deleted and changed data for a **time travel** window of 2 to 7 days (7 by default), which you can query with `FOR SYSTEM_TIME AS OF` or restore from. After that comes a 7-day **fail-safe** period you can't query; only Cloud Customer Care can recover data from it. After fail-safe, the data is gone for good.[^21] For longer protection, use table snapshots or copy datasets to another project. For regional outages, BigQuery offers cross-region dataset replication and managed disaster recovery.[^22]

## GKE

A regional GKE cluster runs its control plane and nodes across three zones and survives a zonal outage. For everything else, **Backup for GKE** backs up Kubernetes resources and persistent volume data on a schedule and restores them into the same or a different cluster, including one in another region.[^23] It's the managed equivalent of Velero. The [Kubernetes backup post](/posts/20261117_kubernetes-backup-and-disaster-recovery/) explains what to back up in a cluster and why Git should hold most of it.

## The Backup and DR Service

Everything above is configured per product, with different consoles, retention models and permissions. Google's **Backup and DR Service** puts Compute Engine VMs, disks, Cloud SQL, file shares and several other workloads under central **backup plans** that set the schedule and retention in one place.[^24]

Its most important feature is the **backup vault**. A vault has a **minimum enforced retention** between 1 day and 99 years, and backups in it can't be deleted before that period ends, not even by a project owner.[^25] Vaults can be locked, after which the enforced retention can only grow, never shrink. Since November 2026, Backup and DR also places a lien on any project that holds a vault with enforced-retention backups, so the project itself can't be deleted casually.[^26]

That combination is what the UniSuper incident called for: backups that survive not just a failed zone or region, but also a deletion with full administrative rights. If you take one thing from this post, put your critical backups into a locked vault in a separate project.

## The disasters above the infrastructure

The failures that hurt most in the cloud are rarely hardware. They are at the level of accounts, projects and keys.

**Project deletion.** Deleting a project schedules it for deletion and shuts down its resources; you can restore it within 30 days, after which it's removed permanently.[^27] Put a **lien** on production projects to block deletion until someone deliberately removes the lien:

```bash
gcloud resource-manager liens create \
    --project=prod-payments \
    --restrictions=resourcemanager.projects.delete \
    --reason="Production: remove lien before deletion"
```

**Key destruction and key ring location.** If you encrypt data with customer-managed keys (CMEK) in Cloud KMS, destroying the key makes the data unreadable, including the backups encrypted with it. Destruction is scheduled, 30 days by default (configurable down to 24 hours), so there's a window to undo it—though an attacker with KMS admin rights can shorten that window to a single day before scheduling destruction.[^28] Watch key ring location too: if your snapshots or backups are encrypted with a key ring in `europe-west3` and that region goes offline, Cloud KMS there is unreachable and you can't decrypt the backups in `europe-west4`. Use a multi-region (`eu`, `us`) or `global` key ring for cross-region backups, restrict `cloudkms.cryptoKeyVersions.destroy` to very few people, and alert on scheduled destructions.

**Compromised credentials.** An attacker with owner rights on the production project can delete everything in it. The defence is separation: backups in a different project, ideally in a different folder with different admins, written by a service account that can create but not delete, and protected by locked retention. Organization policies such as restricting resource locations, and alerting on deletion events from Cloud Audit Logs, help as well.

**Lost access to the organization.** If your only super admin leaves or loses their second factor, everything is technically intact but unreachable. Keep at least two break-glass admin accounts with hardware keys, stored securely and tested.

## Quotas, capacity and what Google actually guarantees

A warm or cold DR plan assumes that when the primary region fails, you can start a lot of machines in another one. That assumption has three ways to fail, and none of them shows up until you try.

### Quotas are per project and per region

Compute Engine quotas (CPUs, GPUs, SSD disk space, static IP addresses, instance counts) apply per project and per region.[^29] A DR region you have never used usually has default quotas well below what production needs. Scaling a warm standby from 2 VMs to 200 then fails on the first quota limit. Quota increases are requests that Google reviews. They are not instant and not guaranteed, and a regional outage is the worst moment to file one. Raise the DR region's quotas to production levels in advance, and check them again whenever production grows.

### Quota is not capacity

A quota is permission to request resources, not a promise that they exist. If a zone has run out of a machine type, VM creation fails with `ZONE_RESOURCE_POOL_EXHAUSTED` no matter how much quota you have.[^30] In a regional outage this gets worse: every affected customer fails over to the neighbouring regions at the same time. GPUs and large machine types run out first.

The only thing that guarantees capacity is a **reservation**: you reserve a number of VMs of a given machine type in a specific zone, and you pay for them whether you use them or not.[^31] For a hot or warm standby with a short RTO, that is the honest cost of the RTO. **Committed use discounts** are a pricing commitment, not a capacity guarantee, unless you attach them to reservations.[^32] For planned events, **future reservations** let you request capacity ahead of time.[^33]

Two more limits only show up during large restores:

- **Rate limits.** API request quotas, the limit on how often you can snapshot a single disk, and the number of disks you can create from snapshots at once. A restore tested on one VM can take far longer for three hundred.
- **Your own policies.** An organization policy that restricts resource locations,[^34] a VPC Service Controls perimeter or a firewall setup that only covers the primary region will block the failover as effectively as a missing quota.

### SLAs are credits, not guarantees

Google publishes an SLA for each service. For Compute Engine, Google's reliability guide gives the pattern: 99.9% monthly uptime for resources in a single zone, 99.99% for a deployment spread across multiple zones.[^35] Three things are easy to miss:

- **The remedy is a financial credit** on that service's bill, which you have to claim. It does not cover lost revenue, lost data or the cost of your recovery.
- **The SLA assumes a matching architecture.** A single-zone deployment only qualifies for the single-zone figure.
- **SLAs are about availability, not data.** Cloud Storage is *designed* for eleven nines of annual durability,[^13] but that is a design target. No SLA covers a deleted project, a destroyed key or a wrong `DELETE`. Under the shared responsibility model, protecting data against those events is your job.

Commitments on RPO are rare. Turbo replication on dual-region buckets is one of the few features whose 15-minute RPO is backed by the SLA.[^36] Asynchronous Replication for disks quotes an RPO of typically under a minute, which describes normal behaviour, not a commitment. Cross-region Cloud SQL replicas have no RPO commitment at all: the RPO is whatever the replication lag is when the region fails. Read the current SLA pages for exact figures and credit terms, since they change over time.

## Worked example: a large C3D VM

To put the last two sections together, take a database server on a `c3d-standard-180`: 180 vCPUs from Google's AMD-based C3D series,[^37] a boot disk and several terabytes of data on Hyperdisk, in `europe-west3`. The key idea is to **back up the data, not the machine**. Snapshots don't need any C3D quota. Quota and capacity only matter on the day you restore, so the plan has two halves.

### Back up the disks

```bash
gcloud compute resource-policies create snapshot-schedule c3d-6h \
    --region=europe-west3 \
    --hourly-schedule=6 \
    --start-time=00:00 \
    --max-retention-days=14 \
    --on-source-disk-delete=keep-auto-snapshots

gcloud compute disks add-resource-policies db-boot db-data \
    --zone=europe-west3-a \
    --resource-policies=c3d-6h
```

A few things are specific to a VM this size:

- **The first snapshot copies the whole disk.** On a multi-terabyte disk that takes a while. Later snapshots only store the blocks that changed.
- **Several disks aren't snapshotted at the same moment.** If the data spans several disks (data plus logs, or an LVM or RAID set), separate snapshots can come from slightly different points in time. Freeze the file systems or the application first (Compute Engine can run pre and post scripts for application-consistent snapshots on Linux),[^38] or use the Backup and DR Service. Asynchronous Replication also has consistency groups that replicate several disks to the same point in time.[^12]
- **Local SSD isn't in snapshots.** The `-lssd` variants of C3D come with Local SSD, which snapshots and machine images don't capture.[^39] Anything on it needs an application-level backup, such as a database dump or a file sync to Cloud Storage.
- **Snapshots aren't enough for a database.** A snapshot every six hours means an RPO of up to six hours. Use the database's own log shipping or point-in-time recovery for a tighter RPO, and keep the snapshots for rebuilding the whole machine.

### Make sure you can restore it

The restore needs four things, and each one can fail.

1. **CPU quota.** C3D has its own per-family CPU quota in each region, separate from the general CPU quota.[^29] A `c3d-standard-180` needs 180 of it, and default quotas are often far below that. Check and raise it in the region you'd fail over to as well, not only the primary:

   ```bash
   gcloud compute regions describe europe-west4 \
       --flatten=quotas \
       --format="table(quotas.metric,quotas.limit,quotas.usage)" \
       | grep -i c3d
   ```

2. **Disk quota** for the disk type you restore to, such as Hyperdisk, in that region.
3. **Real capacity in the zone.** Even with quota, large C3D shapes can be sold out in a zone, and in a regional outage everyone fails over at once. If the RTO is tight, a reservation is the only guarantee:[^31]

   ```bash
   gcloud compute reservations create c3d-dr \
       --zone=europe-west4-a \
       --vm-count=1 \
       --machine-type=c3d-standard-180
   ```

   You pay for the reservation all the time, which for a VM this size is a real budget decision. One way to soften it is to let other work use the reserved capacity day to day (batch jobs, CI, a staging copy) and shut that work down during a failover.
4. **A fallback machine type.** Without a reservation, decide in advance what you'd run on if C3D isn't available: a smaller C3D, or another family such as C3, C4D or N2D. Test the fallback, because changing family isn't always just swapping the name:
   - **Disk types:** not every family supports the same ones. Some newer families only take Hyperdisk, some older ones only Persistent Disk. You may have to restore the snapshot onto a different disk type.
   - **Disk and network interfaces:** C3D attaches disks over NVMe and uses the gVNIC network driver. Make sure the image has those drivers, and mount disks by UUID or label in `/etc/fstab` rather than by device name, which can change between families.

The restore itself, into the reservation (the snapshot from `europe-west3` is readable in `europe-west4-a` because default snapshots live in the `eu` multi-region; pass `--provisioned-iops` and `--provisioned-throughput` on the data disk so Hyperdisk doesn't fall back to baseline defaults during database recovery):

```bash
gcloud compute disks create db-boot-restored \
    --zone=europe-west4-a \
    --source-snapshot=db-boot-20261129 \
    --type=hyperdisk-balanced

gcloud compute disks create db-data-restored \
    --zone=europe-west4-a \
    --source-snapshot=db-data-20261129 \
    --type=hyperdisk-balanced \
    --provisioned-iops=20000 \
    --provisioned-throughput=1000

gcloud compute instances create db-restored \
    --zone=europe-west4-a \
    --machine-type=c3d-standard-180 \
    --disk=name=db-boot-restored,boot=yes \
    --disk=name=db-data-restored \
    --reservation-affinity=specific \
    --reservation=c3d-dr
```

Keep the VM's definition in Terraform with the machine type and zone as variables. Then switching to the fallback during an incident is a one-line change, not a guess.

### Test it, and watch the quota

A test restore uses C3D quota too. If production already uses most of the quota in its region, the drill either fails or competes with production for the same headroom. Run drills in the DR region, or include them when you size the quota request. Time the whole thing: creating disks from snapshots, booting, and the database catching up. That's your real RTO for this machine.

In short: frequent snapshots plus database-level backups, quota already raised in the DR region, and then either a reservation (guaranteed and expensive) or a tested fallback machine type (cheap, but slower and degraded).

## Test the restore

A backup you haven't restored is a hypothesis. Restore drills turn it into a fact, and they measure your real RTO instead of the one in the spreadsheet.

- **Restore regularly and automatically.** A scheduled job that restores last night's Cloud SQL backup into a scratch instance, runs a few queries, and deletes it again catches most problems early.
- **Do a full DR exercise at least once a year.** Pretend the primary region is gone. Rebuild in the DR region from code and backups, with the people who would actually do it, using only the runbook. Time it.
- **Write down the order.** Networking and IAM come first, then data, then applications, then DNS. Dependencies you forgot about (a secret in Secret Manager stored only in the failed region, a container image in a regional Artifact Registry) show up here, not in the design document.
- **Watch the backups themselves.** Alert when a scheduled snapshot, backup plan or export fails. Silent backup failures are the classic way to discover, during the disaster, that the last good backup is four months old.

## A checklist

- [ ] RPO and RTO written down per workload, and a cold, warm or hot pattern chosen to match.
- [ ] Everything that matters is at least multi-zone.
- [ ] Infrastructure, IAM and networking in code, stored outside the project they describe.
- [ ] Snapshot schedules on all important disks, with `keep-auto-snapshots` on disk deletion.
- [ ] Cloud SQL with automated backups, PITR, retained backups and deletion protection.
- [ ] Firestore, Spanner and BigQuery backup and PITR settings checked; none of them protects you by default for long.
- [ ] Cloud Storage soft delete left on; versioning with lifecycle rules where data changes.
- [ ] Critical backups in a separate project, in a locked backup vault or a bucket with locked retention.
- [ ] Liens on production projects; cross-region backups use multi-region or global KMS key rings, with key destruction restricted and monitored.
- [ ] Quotas in the DR region raised to production levels, and rechecked as production grows.
- [ ] Reservations in the DR region for workloads whose RTO can't wait for free capacity.
- [ ] Organization policies, VPC Service Controls and firewall rules allow the DR region.
- [ ] SLAs read for what they are: credits for downtime, not protection for data.
- [ ] At least two tested break-glass admin accounts.
- [ ] Automated restore tests, alerts on failed backups, and a yearly regional DR exercise.

None of this is exotic. Most of it is a setting that's off by default, and most data loss in the cloud happens because a setting was off when it mattered. Paris showed that regions can fail; UniSuper showed that replicas can't save you from a deletion. Plan for both.

## References

[^1]: [Multiple Google Cloud services in the europe-west9 region are impacted](https://status.cloud.google.com/incidents/dS9ps52MUnxQfyDGPfkY), Google Cloud Service Health.
[^2]: [Google Cloud's watery Parisian outage enters third week, with no end in sight](https://www.theregister.com/2023/05/10/google_cloud_paris_outage_persists/), The Register.
[^3]: [Details of Google Cloud GCVE incident](https://cloud.google.com/blog/products/infrastructure/details-of-google-cloud-gcve-incident), Google Cloud blog. See also the [joint statement from UniSuper and Google Cloud](https://unisuper.com.au/about-us/media-centre/2024/a-joint-statement-from-unisuper-and-google-cloud).
[^4]: [Regions and zones](https://docs.cloud.google.com/compute/docs/regions-zones), Google Cloud documentation.
[^5]: [Architecting disaster recovery for cloud infrastructure outages](https://docs.cloud.google.com/architecture/disaster-recovery), Google Cloud Architecture Center.
[^6]: [Disaster recovery planning guide](https://docs.cloud.google.com/architecture/dr-scenarios-planning-guide), Google Cloud Architecture Center.
[^7]: [Set default storage locations for globally scoped snapshots](https://docs.cloud.google.com/compute/docs/disks/snapshot-settings), Google Cloud documentation.
[^8]: [Create archive and standard disk snapshots](https://docs.cloud.google.com/compute/docs/disks/create-snapshots), Google Cloud documentation.
[^9]: [Create schedules for disk snapshots](https://docs.cloud.google.com/compute/docs/disks/scheduled-snapshots), Google Cloud documentation.
[^10]: [Machine images](https://docs.cloud.google.com/compute/docs/machine-images), Google Cloud documentation.
[^11]: [About synchronous disk replication](https://docs.cloud.google.com/compute/docs/disks/about-regional-persistent-disk), Google Cloud documentation.
[^12]: [About Asynchronous Replication](https://docs.cloud.google.com/compute/docs/disks/async-pd/about), Google Cloud documentation, and [Introducing Persistent Disk Asynchronous Replication](https://cloud.google.com/blog/products/compute/introducing-persistent-disk-asynchronous-replication), Google Cloud blog.
[^13]: [Bucket locations](https://docs.cloud.google.com/storage/docs/locations) and [Data availability and durability](https://docs.cloud.google.com/storage/docs/availability-durability), Google Cloud documentation.
[^14]: [Soft delete](https://docs.cloud.google.com/storage/docs/soft-delete), Google Cloud documentation.
[^15]: [Object Versioning](https://docs.cloud.google.com/storage/docs/object-versioning), Google Cloud documentation.
[^16]: [Bucket Lock](https://docs.cloud.google.com/storage/docs/bucket-lock) and [Object Retention Lock](https://docs.cloud.google.com/storage/docs/object-lock), Google Cloud documentation.
[^17]: [About Cloud SQL backups](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/backups) and [Point-in-time recovery](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/pitr), Google Cloud documentation.
[^18]: [Manage retained backups](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/manage-retained-backups) and [Manage final backups](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/final-backup), Google Cloud documentation.
[^19]: [Backups overview](https://docs.cloud.google.com/spanner/docs/backup) and [Point-in-time recovery](https://docs.cloud.google.com/spanner/docs/pitr), Spanner documentation.
[^20]: [Back up and restore data](https://docs.cloud.google.com/firestore/docs/backups) and [Point-in-time recovery](https://docs.cloud.google.com/firestore/docs/pitr), Firestore documentation.
[^21]: [Data retention with time travel and fail-safe](https://docs.cloud.google.com/bigquery/docs/time-travel), BigQuery documentation.
[^22]: [Managed disaster recovery](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery), BigQuery documentation.
[^23]: [About Backup for GKE](https://docs.cloud.google.com/kubernetes-engine/docs/add-on/backup-for-gke/concepts/backup-for-gke), Google Cloud documentation.
[^24]: [Backup and DR Service overview](https://docs.cloud.google.com/backup-disaster-recovery/docs/concepts/backup-dr), Google Cloud documentation.
[^25]: [Backup vault](https://docs.cloud.google.com/backup-disaster-recovery/docs/concepts/backup-vault), Google Cloud documentation.
[^26]: [Backup and DR Service release notes](https://docs.cloud.google.com/backup-disaster-recovery/docs/release-notes), Google Cloud documentation.
[^27]: [Creating and managing projects](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects) and [Protecting projects from accidental deletion with liens](https://docs.cloud.google.com/resource-manager/docs/project-liens), Google Cloud documentation.
[^28]: [Destroy and restore key versions](https://docs.cloud.google.com/kms/docs/destroy-restore), Cloud KMS documentation.
[^29]: [Allocation quotas](https://docs.cloud.google.com/compute/resource-usage), Compute Engine documentation.
[^30]: [Troubleshooting resource availability errors](https://docs.cloud.google.com/compute/docs/troubleshooting/troubleshooting-resource-availability), Compute Engine documentation.
[^31]: [Reservations of Compute Engine zonal resources](https://docs.cloud.google.com/compute/docs/instances/reservations-overview), Compute Engine documentation.
[^32]: [Committed use discounts](https://docs.cloud.google.com/compute/docs/instances/committed-use-discounts-overview), Compute Engine documentation.
[^33]: [About future reservation requests](https://docs.cloud.google.com/compute/docs/instances/future-reservations-overview), Compute Engine documentation.
[^34]: [Restricting resource locations](https://docs.cloud.google.com/resource-manager/docs/organization-policy/defining-locations), Resource Manager documentation.
[^35]: [Building blocks of reliability in Google Cloud](https://docs.cloud.google.com/architecture/infra-reliability-guide/building-blocks), Google Cloud Architecture Center. The binding terms are in the [Compute Engine SLA](https://cloud.google.com/compute/sla).
[^36]: [Turbo replication](https://docs.cloud.google.com/storage/docs/turbo-replication), Google Cloud documentation, and the [Cloud Storage SLA](https://cloud.google.com/storage/sla).
[^37]: [General-purpose machine family](https://docs.cloud.google.com/compute/docs/general-purpose-machines), Compute Engine documentation (C3D series).
[^38]: [Create Linux application consistent snapshots](https://docs.cloud.google.com/compute/docs/disks/creating-linux-application-consistent-pd-snapshots), Compute Engine documentation.
[^39]: [About Local SSD disks](https://docs.cloud.google.com/compute/docs/disks/local-ssd), Compute Engine documentation.
