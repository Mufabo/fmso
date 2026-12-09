---
title: "Your Own Cloud Gaming Rig on AWS, Google Cloud and Azure: Scripts and Real Costs"
date: 2026-12-09
draft: true
description: "How to run AAA games on a rented GPU VM on AWS, Google Cloud or Azure with Sunshine, Moonlight and Tailscale: one-command deployment scripts, Spot pricing, the egress costs nobody mentions, and which setup is cheapest."
summary: "Renting a GPU from a hyperscaler and streaming it home gets around the hour caps of the cloud gaming services. Here are deployment scripts for AWS, Google Cloud and Azure, real December 2026 prices, and the one cost that decides everything: data egress."
tags: ["cloud gaming", "game streaming", "sunshine", "moonlight", "aws", "google cloud", "azure", "spot instances", "self-hosting", "linux"]
---

The [last post]({{< relref "20261121_cloud-gaming-and-remote-desktop-streaming.md" >}}) ended with two ways to stream games: rent the frames from a service like GeForce NOW, or stream from a PC you own. There is a third option in between: rent a GPU virtual machine from a hyperscaler (AWS, Google Cloud or Azure), install the same self-hosted streaming stack on it, and play from anywhere. No hour caps, no game catalogue, and you only pay while it runs.

This post works out what that costs at December 2026 prices, which setup is the cheapest one that can still run modern AAA games, and gives scripts that build the whole thing with one command per cloud.

**The short answer:** the cheapest AAA-capable setup is a **Google Cloud `g2-standard-4` Spot VM** (one NVIDIA L4) running Linux. It costs about **$0.42 an hour** for the VM, but the real bill is dominated by **data egress**: streaming 1080p at 20 Mbit/s adds roughly $0.70 to $0.80 an hour on every cloud once the free allowance is used up. At 20 hours a month that's about $34 all-in. At 60 hours it's about $76, and GeForce NOW Ultimate (100 hours for $19.99) wins easily.

## What "AAA-capable" means in a data centre

Cloud GPUs are built for AI and visualisation, not gaming, but several of them have the two things a game stream needs: enough graphics performance and a hardware video encoder (NVENC). The candidates at the cheap end:

| GPU | Architecture | VRAM | Power | Hardware AV1 encode | Where |
| --- | --- | --- | --- | --- | --- |
| NVIDIA T4 | Turing (2018) | 16 GB | 70 W | No | AWS `g4dn`, Azure `NCasT4_v3`, GCP `n1` + T4 |
| NVIDIA A10 / A10G | Ampere | 24 GB | 150 W | No | AWS `g5`, Azure `NVadsA10_v5` (also as 1/6, 1/3 or 1/2 of a GPU) |
| NVIDIA L4 | Ada Lovelace | 24 GB | 72 W | Yes | AWS `g6` (and fractional `g6f`), GCP `g2` |

Specifications from NVIDIA's product pages.[^1][^2][^3]

These GPUs were not benchmarked for this post. As a rough guide: the T4 is a low-power card from 2018 and suits older or lighter games at 1080p with modest settings. The L4 is a generation newer, has 24 GB of VRAM and DLSS-capable tensor cores, and is the better choice for recent AAA games at 1080p. It also encodes AV1, which gives better picture quality at the same bitrate. A full A10 is the fastest of the three, but at full-GPU prices it isn't a budget option. Azure's fractional A10 slices are cheap, but a third of a GPU with 8 GB of VRAM is borderline for new releases.

Two families are left out of the scripts. AWS `g4ad` (AMD Radeon Pro V520) and Azure `NVads_V710_v5` (AMD Radeon Pro V710) are cheap on Spot, but they need AMD's own drivers and a different encoder setup.[^4] Google's new `g4` machines with a slice of an RTX PRO 6000 look interesting, but the small slices need NVIDIA's vGPU drivers.

## Instance prices

Prices for Linux in `us-east-1` (AWS), `us-central1` (GCP) and `eastus` (Azure), taken from the providers' price lists on 8 December 2026.[^5][^6][^7][^8] AWS Spot prices are the 30-day average from Vantage's EC2 data,[^9] because AWS doesn't publish a single Spot price. Spot prices on all three clouds change with demand and differ between regions and zones.

| Instance | GPU | vCPU / RAM | On-demand $/h | Spot $/h |
| --- | --- | --- | --- | --- |
| AWS `g4dn.xlarge` | T4 | 4 / 16 GiB | 0.526 | ~0.25 |
| AWS `g6.xlarge` | L4 | 4 / 16 GiB | 0.805 | ~0.70 (us-west-2: ~0.66, min 0.41) |
| AWS `g6f.4xlarge` | ½ L4, 12 GB | 16 / 64 GiB | 0.950 | ~0.30 |
| GCP `g2-standard-4` | L4 | 4 / 16 GiB | 0.707 | 0.423 |
| Azure `NC4as_T4_v3` | T4 | 4 / 28 GiB | 0.526 | 0.180 |
| Azure `NV12ads_A10_v5` | ⅓ A10, 8 GB | 12 / 110 GiB | 0.908 | 0.168 |
| Azure `NV18ads_A10_v5` | ½ A10, 12 GB | 18 / 220 GiB | 1.600 | 0.296 |

**Spot** (called Spot VMs on GCP and Azure) is spare capacity sold at a discount that the provider can take back at short notice: two minutes' warning on AWS, about 30 seconds on GCP and Azure.[^10][^11][^12] For gaming that's acceptable: you lose your session, not your data, because all three scripts below *stop* the VM on interruption instead of deleting it. Compare the AWS L4: in us-east-1 its Spot price is barely below on-demand right now, because L4s are in demand for AI inference.

**Windows costs extra.** A Windows licence adds about $0.18 an hour to an on-demand `g4dn.xlarge` or `NC4as_T4_v3` ($0.71 instead of $0.526).[^5][^7] Windows also needs the cloud's licensed GRID or gaming driver. These scripts use Ubuntu with Steam's Proton compatibility layer instead, which runs most Windows games but not those with kernel-level anti-cheat (see [Caveats](#caveats)).

## The hidden cost: egress

The VM price is the number everyone compares, and it is the wrong number. A game stream is video that leaves the cloud, and all three hyperscalers charge for outbound internet traffic:

| | Free per month | Then per GB | Cost per hour at 20 Mbit/s (~9 GB) |
| --- | --- | --- | --- |
| AWS | 100 GB | $0.09 | $0.81 |
| Google Cloud, Standard network tier | 200 GiB | $0.085 per GiB | $0.71 |
| Google Cloud, Premium tier (default) | 1 GiB | $0.12 per GiB | $1.01 |
| Azure | 100 GB | $0.087 | $0.78 |

Sources: AWS's free tier and EC2 pricing, Google's network pricing, Azure's bandwidth pricing.[^13][^5][^14][^15]

The free allowances cover roughly 11 hours of play a month on AWS and Azure, and 24 hours on Google Cloud's Standard tier. After that, **egress costs more than the GPU** on every cheap option: a $0.18/h Azure T4 becomes a $0.96/h T4. The GCP script therefore uses the Standard network tier. It's slightly less direct routing than Premium, and noticeably cheaper.

The bitrate is the lever you control. A 1080p60 stream in HEVC or AV1 still looks good at 10 to 15 Mbit/s, which cuts the egress bill by a third to a half. Set it in Moonlight's settings.

The smaller items:

- **Disk.** A 250 GB system disk is enough for Ubuntu and two or three big games: $20/month on AWS (gp3), $25 on GCP (pd-balanced), $19.20 on Azure (Standard SSD E15).[^16][^17][^8] You pay for it whether the VM runs or not.
- **Public IPv4 address.** $0.005/h on AWS while running, $0.0025/h for a Spot VM on GCP, and $0.005/h on Azure. Azure's Standard IP is static, so you pay it even while the VM is deallocated, about $3.65/month.[^18][^14][^8]

## Monthly cost comparison

Everything included: Spot VM, egress at 20 Mbit/s after the free allowance, IP address and a 250 GB disk.

| Setup | 10 h/month | 20 h/month | 40 h/month | 60 h/month |
| --- | --- | --- | --- | --- |
| Azure `NC4as_T4_v3` Spot (T4) | $25 | $33 | $53 | $72 |
| Azure `NV12ads_A10_v5` Spot (⅓ A10) | $25 | $33 | $52 | $71 |
| AWS `g4dn.xlarge` Spot (T4) | $23 | $32 | $54 | $75 |
| **GCP `g2-standard-4` Spot (L4)** | **$29** | **$34** | **$54** | **$76** |
| AWS `g6.xlarge` Spot (L4, us-east-1) | $27 | $41 | $72 | $102 |
| GeForce NOW Ultimate (for comparison) | $19.99 | $19.99 | $19.99 | $19.99 |

Three things stand out:

1. **Up to about 25 hours a month, an L4 on GCP costs the same as a T4 elsewhere**, because Google's bigger free egress allowance cancels out the more expensive GPU. That makes it the cheapest *AAA-capable* option: full L4, 24 GB VRAM, AV1.
2. **Beyond the free allowance, everything costs roughly $1 to $1.50 an hour**, and most of that is traffic.
3. **For heavy players, a cloud gaming service is far cheaper.** GeForce NOW includes 100 hours for $19.99.[^19] Renting your own GPU makes sense when you need what the services can't offer: games that aren't on GeForce NOW, mods, no hour cap, or full control of the machine. At about $34 a month, a $900 gaming PC pays for itself in a little over two years.

## Latency: the region matters more than the GPU

Cost isn't the only thing that decides whether this works. Distance does too. The scripts were tested on a `g4dn.xlarge` that happened to be in AWS's Mumbai region (`ap-south-1`), with the round trip measured from a home connection:

| Measurement | Min | Average / median | Max |
| --- | --- | --- | --- |
| Ping, 10 packets, no loss | 136 ms | 149 ms | 175 ms |
| TCP connect to port 22, 10 attempts | 139 ms | 143 ms | 174 ms |

Add 10 to 20 ms for capture, encoding and decoding, and a button press shows up on screen about 160 to 190 ms later. The ping also varied by up to 40 ms, which you notice as uneven frame pacing. That machine was fine for testing, and a turn-based strategy game or a slow RPG would be playable on it. A shooter, racing game or fighting game would not.

As a rough guide to round-trip times:

- **Under 40 ms:** feels close to local.
- **40 to 80 ms:** fine for most single-player games.
- **Over 100 ms:** clearly laggy. Only turn-based and other slow games remain enjoyable.

No GPU upgrade fixes distance. Before you deploy, check which regions are close. [cloudping.info](https://www.cloudping.info/) measures the latency from your browser to every AWS region, and [Azure Speed Test](https://www.azurespeed.com/Azure/Latency) does the same for Azure. Google Cloud has no equivalent any more. GCPing, the community tool that did this, was shut down in November 2026, and its endpoints are gone.[^20] Google's Performance Dashboard in Network Intelligence Center shows latency from each Google Cloud region to internet locations by area. That gives a rough estimate, though it needs a Google Cloud project and doesn't measure from your own connection. In practice, Google Cloud regions are usually in the same metro areas as AWS and Azure regions with similar names. Then set `REGION`, `ZONE` or `LOCATION` in the script to the closest region that offers your GPU type. After `up`, `tailscale ping cloud-rig` shows the real round trip to the VM, through the same tunnel Moonlight uses. If it's too high, `down` and try another region. GPU availability and prices both vary by region, so the cheapest region in the tables above is only the cheapest one *for you* if it's also nearby.

## The cheapest AAA setup

The setup the scripts build:

- **Ubuntu 24.04 with the NVIDIA data-centre driver**, so there is no Windows licence. On full GPUs the driver comes from Canonical's signed, prebuilt packages. Azure's fractional A10 sizes need Azure's GRID driver,[^21] which the Azure script can install instead.
- **A headless X server on the GPU** with a 1920×1080 virtual screen, a minimal Openbox window manager, and **Steam** with Proton.
- **[Sunshine](https://github.com/SunshineStream/Sunshine)** as the streaming host (the project now lives at `SunshineStream` on GitHub), with NVENC encoding. **Moonlight** is the client on your PC, phone or TV.
- **Tailscale** as the only way in. The cloud firewall allows **no inbound traffic at all**: Moonlight, the Sunshine web UI and SSH (via Tailscale SSH) all go over your tailnet. Sunshine treats Tailscale's 100.64.0.0/10 addresses as LAN, so its web UI works there without changes.
- **Spot pricing with stop-on-interruption**, so the disk and your installed games survive an interruption.
- **An idle watchdog** that powers the VM off after 20 minutes without network activity (no stream, no download). On Azure it *deallocates* the VM through the VM's managed identity, because shutting down from inside an Azure VM leaves it allocated and billed.[^22]

### Before you start

- **GPU quota.** New accounts usually have a GPU quota of zero. Request it before you need it: on AWS the "All G and VT Spot Instance Requests" vCPU quota, on GCP `GPUS_ALL_REGIONS` plus the regional `PREEMPTIBLE_NVIDIA_L4_GPUS`, and on Azure the vCPU quota for the VM family plus "Total Regional Spot vCPUs".[^23] Approval can take a day or two.
- **A Tailscale auth key.** Create a one-off key that expires after an hour in the Tailscale admin console.[^24] It ends up in the VM's user data, so don't use a reusable one.
- **Moonlight and Tailscale** on the device you play on.
- **The cloud CLI** for your provider (`aws`, `gcloud` or `az`), logged in. Run the scripts from Linux, macOS or WSL.
- **Pick the closest region** (see [Latency](#latency-the-region-matters-more-than-the-gpu)). The scripts default to `us-east-1`, `us-central1-a` and `eastus`. Change `REGION`, `ZONE` or `LOCATION` if those are far from you.

### The bootstrap script

All three deployment scripts pass the same `bootstrap.sh` to the VM as cloud-init user data, after filling in the placeholders. It runs once as root on first boot, then reboots into the finished setup. It joins the tailnet as its first step, so if a later step fails you can still log in over Tailscale SSH and read the log.

```bash
#!/bin/bash
# bootstrap.sh: turns a fresh Ubuntu 24.04 GPU VM into a Sunshine game streaming host.
# Runs once as root via cloud-init user data. The rig-*.sh scripts fill in the __PLACEHOLDERS__.
set -euxo pipefail
install -m 600 /dev/null /var/log/rig-bootstrap.log   # the log contains the secrets below
exec > >(tee -a /var/log/rig-bootstrap.log) 2>&1

TS_AUTHKEY="__TS_AUTHKEY__"       # Tailscale auth key
SUNSHINE_PASS="__SUNSHINE_PASS__" # password for the Sunshine web UI (user "gamer")
DRIVER="__DRIVER__"               # "server" for a full GPU, or the URL of a GRID .run driver
IDLE_MINUTES="__IDLE_MINUTES__"   # power off after this many minutes without streaming
RESOLUTION="__RESOLUTION__"       # virtual screen size, e.g. 1920x1080
CLOUD="__CLOUD__"                 # aws, gcp or azure
export DEBIAN_FRONTEND=noninteractive

# --- Tailscale first: the only way in ------------------------------------------
# Joining the tailnet before anything else means a failure further down still
# leaves a way to log in and read this script's log.
apt-get update
apt-get install -y curl ca-certificates
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up --auth-key="$TS_AUTHKEY" --hostname=cloud-rig --ssh

# --- Packages: Steam needs multiverse and 32-bit libraries ------------------
dpkg --add-architecture i386
apt-get update
apt-get install -y software-properties-common
add-apt-repository -y multiverse
echo "steam steam/question select I AGREE" | debconf-set-selections
echo "steam steam/license note ''" | debconf-set-selections
apt-get install -y --no-install-recommends \
  xserver-xorg-core xserver-xorg-input-libinput x11-xserver-utils openbox \
  pipewire pipewire-pulse wireplumber dbus-user-session \
  curl jq pciutils ca-certificates
apt-get install -y steam-installer

# --- NVIDIA driver ------------------------------------------------------------
if [ "$DRIVER" = server ]; then
  # Full GPUs (T4, L4, A10G): Canonical's signed, prebuilt data-centre driver.
  # Its modules are linked at install time for the newest kernel of this
  # flavour (aws, gcp, azure), which needs that kernel's headers.
  flavour=$(uname -r | cut -d- -f3-)
  apt-get install -y ubuntu-drivers-common "linux-headers-$(uname -r)" "linux-headers-$flavour"
  ubuntu-drivers install nvidia:580-server
  apt-get install -y libnvidia-gl-580-server:i386
else
  # Fractional vGPUs (e.g. Azure NVadsA10 v5) need the cloud's GRID driver
  apt-get install -y build-essential "linux-headers-$(uname -r)" pkg-config libglvnd-dev
  curl -fsSL -o /tmp/grid.run "$DRIVER"
  sh /tmp/grid.run --silent --dkms --install-compat32-libs
fi

# --- Headless X server on the GPU ---------------------------------------------
# Xorg wants the GPU's PCI address in decimal: PCI:bus@domain:device:function
bdf=$(lspci -D -d 10de: | awk '/VGA|3D/ {print $1; exit}')
IFS=':.' read -r dom bus dev fn <<<"$bdf"
busid="PCI:$((16#$bus))@$((16#$dom)):$((16#$dev)):$((16#$fn))"
cat >/etc/X11/xorg.conf <<EOF
Section "Device"
    Identifier "gpu"
    Driver     "nvidia"
    BusID      "$busid"
    Option     "AllowEmptyInitialConfiguration" "True"
    Option     "HardDPMS" "False"
EndSection
Section "Screen"
    Identifier   "screen"
    Device       "gpu"
    DefaultDepth 24
    Option       "MetaModes" "$RESOLUTION"
    SubSection "Display"
        Depth   24
        Virtual ${RESOLUTION%x*} ${RESOLUTION#*x}
    EndSubSection
EndSection
EOF

cat >/usr/local/bin/rig-wait-x <<'EOF'
#!/bin/sh
# Wait up to 60 s for the X server on :0
for _ in $(seq 60); do [ -S /tmp/.X11-unix/X0 ] && exit 0; sleep 1; done
exit 1
EOF
chmod +x /usr/local/bin/rig-wait-x

cat >/etc/systemd/system/rig-xorg.service <<'EOF'
[Unit]
Description=Headless X server for game streaming
After=systemd-user-sessions.service

[Service]
ExecStart=/usr/lib/xorg/Xorg :0 -config /etc/X11/xorg.conf -nolisten tcp -noreset vt7
ExecStartPost=/bin/sh -c '/usr/local/bin/rig-wait-x && DISPLAY=:0 xhost +SI:localuser:gamer'
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

# --- The "gamer" user and its session ------------------------------------------
useradd -m -s /bin/bash -G input,video,render,audio gamer
loginctl enable-linger gamer   # start gamer's user services at boot, without a login

# Sunshine's virtual mouse, keyboard and gamepads use uinput and uhid. Its
# package sets their group to "input"; make sure uinput is loaded too.
echo uinput >/etc/modules-load.d/rig.conf

cat >/etc/systemd/user/rig-openbox.service <<'EOF'
[Unit]
Description=Openbox window manager on the streamed display
ConditionUser=gamer

[Service]
Environment=DISPLAY=:0
ExecStartPre=/usr/local/bin/rig-wait-x
ExecStart=/usr/bin/openbox
Restart=always
RestartSec=3

[Install]
WantedBy=default.target
EOF

# --- Sunshine -------------------------------------------------------------------
url=$(curl -fsSL https://api.github.com/repos/SunshineStream/Sunshine/releases/latest |
  jq -r '.assets[].browser_download_url | select(endswith("ubuntu24.04_amd64.deb"))')
curl -fsSL -o /tmp/sunshine.deb "$url"
apt-get install -y /tmp/sunshine.deb

# Sunshine's own user unit waits for a graphical login; this one starts at boot
cat >/etc/systemd/user/rig-sunshine.service <<'EOF'
[Unit]
Description=Sunshine game stream host
ConditionUser=gamer
After=rig-openbox.service

[Service]
Environment=DISPLAY=:0
ExecStartPre=/usr/local/bin/rig-wait-x
ExecStart=/usr/bin/sunshine
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
EOF

install -d -o gamer -g gamer /home/gamer/.config /home/gamer/.config/sunshine
cat >/home/gamer/.config/sunshine/sunshine.conf <<'EOF'
sunshine_name = cloud-rig
capture = x11
encoder = nvenc
EOF
chown gamer:gamer /home/gamer/.config/sunshine/sunshine.conf
sudo -u gamer -H sunshine --creds gamer "$SUNSHINE_PASS"
# Steam's UI draws only a black window on these GPUs unless GPU compositing is off
sed -i 's|setsid steam steam://open/bigpicture|setsid steam -cef-disable-gpu-compositing steam://open/bigpicture|' /home/gamer/.config/sunshine/apps.json

systemctl --global enable rig-openbox.service rig-sunshine.service
systemctl enable rig-xorg.service

# --- Power off when idle ------------------------------------------------------------
cat >/usr/local/bin/rig-idle-check <<EOF
#!/bin/bash
# Runs every minute. Counts the minutes in which the VM moved less than
# 256 KiB over the network (no stream, no download) and powers it off
# after $IDLE_MINUTES such minutes in a row.
set -euo pipefail
state=/run/rig-idle
total=0
for i in /sys/class/net/*; do
  [ "\${i##*/}" = lo ] && continue
  total=\$(( total + \$(<"\$i/statistics/rx_bytes") + \$(<"\$i/statistics/tx_bytes") ))
done
read -r last idle 2>/dev/null <"\$state" || { last=\$total; idle=0; }
if (( total - last > 262144 )); then idle=0; else idle=\$(( idle + 1 )); fi
echo "\$total \$idle" >"\$state"
(( idle >= $IDLE_MINUTES )) || exit 0
logger "rig: idle for $IDLE_MINUTES minutes, powering off"
if [ "$CLOUD" = azure ]; then
  # A guest shutdown keeps an Azure VM allocated (and billed): deallocate instead
  imds=http://169.254.169.254/metadata
  token=\$(curl -fsS -H Metadata:true "\$imds/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/" | jq -r .access_token)
  vm=\$(curl -fsS -H Metadata:true "\$imds/instance/compute/resourceId?api-version=2021-02-01&format=text")
  curl -fsS -X POST -H "Authorization: Bearer \$token" -H "Content-Length: 0" \
    "https://management.azure.com\$vm/deallocate?api-version=2024-07-01"
else
  systemctl poweroff
fi
EOF
chmod +x /usr/local/bin/rig-idle-check

cat >/etc/systemd/system/rig-idle.service <<'EOF'
[Unit]
Description=Power off the game streaming VM when idle

[Service]
Type=oneshot
ExecStart=/usr/local/bin/rig-idle-check
EOF
cat >/etc/systemd/system/rig-idle.timer <<'EOF'
[Unit]
Description=Check every minute whether the game streaming VM is idle

[Timer]
OnBootSec=10min
OnUnitActiveSec=1min

[Install]
WantedBy=timers.target
EOF
systemctl enable rig-idle.timer

# Reboot once to load the GPU driver and start everything
systemctl reboot
```

Four parts of this script changed after a test on a real `g4dn.xlarge` with a T4:

- **Kernel headers.** The NVIDIA kernel modules are linked when they are installed, for the newest kernel of the image's flavour (`aws`, `gcp`, `azure`). Cloud images often boot an older kernel than the archive's newest, and without that kernel's headers the driver install fails. So the script installs the headers first.
- **No `UseDisplayDevice "None"`.** The T4 on AWS comes with a virtual monitor ("NVIDIA VGX"), and with that often-recommended option Xorg refuses to start. `AllowEmptyInitialConfiguration` and a virtual screen size are enough.
- **`MetaModes`.** The virtual monitor defaults to 1024×768 inside the 1920×1080 screen, so Steam opened in a small window in the corner. Pinning the mode to `RESOLUTION` fixes that.
- **`-cef-disable-gpu-compositing`.** Steam's UI is an embedded Chromium. With GPU compositing on, it logged thousands of `GLXBadPixmap` errors and showed a black screen. Tested with and without the flag on the same machine: with the flag, Big Picture renders normally. The script adds it to Sunshine's "Steam Big Picture" entry.

Xorg also wants the GPU's PCI address in decimal, which the script converts from `lspci`'s hexadecimal output.

### Google Cloud

The recommended option. The default network allows SSH and RDP from anywhere, so the script adds a priority-100 deny-all rule for the VM's network tag. `--instance-termination-action=STOP` keeps the disk when Google reclaims the Spot capacity.[^11]

```bash
#!/bin/bash
# rig-gcp.sh: a Spot GPU gaming VM on Compute Engine.  Usage: ./rig-gcp.sh up|start|stop|status|down
set -euo pipefail
NAME=${NAME:-cloud-rig}
ZONE=${ZONE:-us-central1-a}
TYPE=${TYPE:-g2-standard-4}      # one NVIDIA L4 is built in
ACCEL=${ACCEL:-}                 # for a T4: TYPE=n1-standard-4 ACCEL=type=nvidia-tesla-t4,count=1
DISK_GB=${DISK_GB:-250}
IDLE_MINUTES=${IDLE_MINUTES:-20}
RESOLUTION=${RESOLUTION:-1920x1080}

case ${1:-} in
up)
  : "${TS_AUTHKEY:?set TS_AUTHKEY to a Tailscale auth key}"
  pass=$(LC_ALL=C tr -dc A-Za-z0-9 </dev/urandom | head -c 20)
  userdata=$(mktemp)
  sed -e "s|__TS_AUTHKEY__|$TS_AUTHKEY|" -e "s|__SUNSHINE_PASS__|$pass|" \
      -e "s|__DRIVER__|server|" -e "s|__IDLE_MINUTES__|$IDLE_MINUTES|" \
      -e "s|__RESOLUTION__|$RESOLUTION|" -e "s|__CLOUD__|gcp|" bootstrap.sh >"$userdata"

  # The default network allows SSH and RDP from anywhere; block all inbound for this VM
  gcloud compute firewall-rules create "$NAME-deny-inbound" --network=default \
    --direction=INGRESS --action=DENY --rules=all --source-ranges=0.0.0.0/0 \
    --target-tags="$NAME" --priority=100
  gcloud compute instances create "$NAME" --zone="$ZONE" \
    --machine-type="$TYPE" ${ACCEL:+--accelerator="$ACCEL"} \
    --provisioning-model=SPOT --instance-termination-action=STOP \
    --maintenance-policy=TERMINATE \
    --image-family=ubuntu-2404-lts-amd64 --image-project=ubuntu-os-cloud \
    --boot-disk-size="${DISK_GB}GB" --boot-disk-type=pd-balanced \
    --network-tier=STANDARD --tags="$NAME" \
    --metadata-from-file=user-data="$userdata"
  rm -f "$userdata"
  echo "Sunshine web UI: https://cloud-rig:47990 (user gamer, password $pass)"
  ;;
start)  gcloud compute instances start "$NAME" --zone="$ZONE" ;;
stop)   gcloud compute instances stop "$NAME" --zone="$ZONE" ;;
status) gcloud compute instances describe "$NAME" --zone="$ZONE" --format='value(status)' ;;
down)
  gcloud compute instances delete "$NAME" --zone="$ZONE" --quiet
  gcloud compute firewall-rules delete "$NAME-deny-inbound" --quiet
  ;;
*) echo "usage: $0 up|start|stop|status|down" >&2; exit 1 ;;
esac
```

### AWS

The AWS script creates a security group with no inbound rules and requests a *persistent* Spot instance that stops when interrupted.[^10] A persistent request comes back when you start the instance again, so `down` cancels the request before terminating. Otherwise AWS would launch a replacement.[^25]

```bash
#!/bin/bash
# rig-aws.sh: a Spot GPU gaming VM on EC2.  Usage: ./rig-aws.sh up|start|stop|status|down
set -euo pipefail
NAME=${NAME:-cloud-rig}
export AWS_DEFAULT_REGION=${REGION:-us-east-1}
TYPE=${TYPE:-g4dn.xlarge}        # g6.xlarge for an NVIDIA L4
DISK_GB=${DISK_GB:-250}
SPOT=${SPOT:-1}                  # SPOT=0 for on-demand
IDLE_MINUTES=${IDLE_MINUTES:-20}
RESOLUTION=${RESOLUTION:-1920x1080}

instance_id() {
  aws ec2 describe-instances --output text \
    --filters "Name=tag:Name,Values=$NAME" \
              "Name=instance-state-name,Values=pending,running,stopping,stopped" \
    --query 'Reservations[].Instances[].InstanceId'
}

case ${1:-} in
up)
  : "${TS_AUTHKEY:?set TS_AUTHKEY to a Tailscale auth key}"
  pass=$(LC_ALL=C tr -dc A-Za-z0-9 </dev/urandom | head -c 20)
  userdata=$(mktemp)
  sed -e "s|__TS_AUTHKEY__|$TS_AUTHKEY|" -e "s|__SUNSHINE_PASS__|$pass|" \
      -e "s|__DRIVER__|server|" -e "s|__IDLE_MINUTES__|$IDLE_MINUTES|" \
      -e "s|__RESOLUTION__|$RESOLUTION|" -e "s|__CLOUD__|aws|" bootstrap.sh >"$userdata"

  ami=$(aws ssm get-parameter --output text --query Parameter.Value \
    --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id)
  vpc=$(aws ec2 describe-vpcs --output text --query 'Vpcs[0].VpcId' \
    --filters Name=is-default,Values=true)
  # A security group without inbound rules: Tailscale only needs outbound traffic
  sg=$(aws ec2 create-security-group --output text --query GroupId --vpc-id "$vpc" \
    --group-name "$NAME" --description "$NAME: no inbound, Tailscale only")
  market=()
  if [ "$SPOT" = 1 ]; then
    market=(--instance-market-options '{"MarketType":"spot","SpotOptions":{"SpotInstanceType":"persistent","InstanceInterruptionBehavior":"stop"}}')
  fi
  aws ec2 run-instances --output text --query 'Instances[0].InstanceId' \
    --image-id "$ami" --instance-type "$TYPE" --security-group-ids "$sg" \
    --block-device-mappings "DeviceName=/dev/sda1,Ebs={VolumeSize=$DISK_GB,VolumeType=gp3}" \
    "${market[@]}" --instance-initiated-shutdown-behavior stop \
    --metadata-options HttpTokens=required --user-data "file://$userdata" \
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=$NAME}]"
  rm -f "$userdata"
  echo "Sunshine web UI: https://cloud-rig:47990 (user gamer, password $pass)"
  ;;
start)  aws ec2 start-instances --instance-ids "$(instance_id)" --output text ;;
stop)   aws ec2 stop-instances --instance-ids "$(instance_id)" --output text ;;
status) aws ec2 describe-instances --instance-ids "$(instance_id)" --output text \
          --query 'Reservations[].Instances[].[InstanceType,State.Name]' ;;
down)
  id=$(instance_id)
  # Cancel the persistent Spot request first, or AWS launches a replacement
  sir=$(aws ec2 describe-instances --instance-ids "$id" --output text \
    --query 'Reservations[].Instances[].SpotInstanceRequestId')
  if [ -n "$sir" ] && [ "$sir" != None ]; then
    aws ec2 cancel-spot-instance-requests --spot-instance-request-ids "$sir" --output text
  fi
  aws ec2 terminate-instances --instance-ids "$id" --output text
  aws ec2 wait instance-terminated --instance-ids "$id"
  aws ec2 delete-security-group --group-name "$NAME"
  ;;
*) echo "usage: $0 up|start|stop|status|down" >&2; exit 1 ;;
esac
```

### Azure

`--nsg-rule NONE` creates a network security group without inbound rules. `--security-type Standard` turns off Secure Boot, which Azure's GRID driver install requires.[^21] The managed identity with the "Virtual Machine Contributor" role on the resource group is what lets the idle watchdog deallocate the VM. For a fractional A10, set `SIZE` and the `DRIVER` URL from the comment in the script.

```bash
#!/bin/bash
# rig-azure.sh: a Spot GPU gaming VM on Azure.  Usage: ./rig-azure.sh up|start|stop|status|down
set -euo pipefail
NAME=${NAME:-cloud-rig}
RG=${RG:-cloud-rig}
LOCATION=${LOCATION:-eastus}
SIZE=${SIZE:-Standard_NC4as_T4_v3}
# Fractional A10 sizes (Standard_NV12ads_A10_v5 etc.) need Azure's GRID driver instead:
# DRIVER=https://download.microsoft.com/download/4efc1974-7b6f-431f-ab2d-b8d99bb8a512/NVIDIA-Linux-x86_64-580.178.04-grid-azure.run
DRIVER=${DRIVER:-server}
DISK_GB=${DISK_GB:-256}
IDLE_MINUTES=${IDLE_MINUTES:-20}
RESOLUTION=${RESOLUTION:-1920x1080}

case ${1:-} in
up)
  : "${TS_AUTHKEY:?set TS_AUTHKEY to a Tailscale auth key}"
  pass=$(LC_ALL=C tr -dc A-Za-z0-9 </dev/urandom | head -c 20)
  userdata=$(mktemp)
  sed -e "s|__TS_AUTHKEY__|$TS_AUTHKEY|" -e "s|__SUNSHINE_PASS__|$pass|" \
      -e "s|__DRIVER__|$DRIVER|" -e "s|__IDLE_MINUTES__|$IDLE_MINUTES|" \
      -e "s|__RESOLUTION__|$RESOLUTION|" -e "s|__CLOUD__|azure|" bootstrap.sh >"$userdata"

  az group create --name "$RG" --location "$LOCATION" --output none
  scope=$(az group show --name "$RG" --query id --output tsv)
  # --nsg-rule NONE: no inbound rules. The managed identity lets the idle
  # watchdog deallocate the VM. Secure Boot off, so the GRID driver can load.
  az vm create --resource-group "$RG" --name "$NAME" --size "$SIZE" \
    --image Canonical:ubuntu-24_04-lts:server:latest --security-type Standard \
    --priority Spot --eviction-policy Deallocate --max-price -1 \
    --os-disk-size-gb "$DISK_GB" --storage-sku StandardSSD_LRS \
    --public-ip-sku Standard --nsg-rule NONE \
    --admin-username rig --generate-ssh-keys \
    --assign-identity --role "Virtual Machine Contributor" --scope "$scope" \
    --custom-data "$userdata" --output none
  rm -f "$userdata"
  echo "Sunshine web UI: https://cloud-rig:47990 (user gamer, password $pass)"
  ;;
start)  az vm start --resource-group "$RG" --name "$NAME" ;;
stop)   az vm deallocate --resource-group "$RG" --name "$NAME" ;;   # "stop" alone keeps billing
status) az vm get-instance-view --resource-group "$RG" --name "$NAME" \
          --query 'instanceView.statuses[1].displayStatus' --output tsv ;;
down)   az group delete --name "$RG" --yes ;;
*) echo "usage: $0 up|start|stop|status|down" >&2; exit 1 ;;
esac
```

## First connection

```bash
export TS_AUTHKEY=tskey-auth-...
./rig-gcp.sh up          # prints the Sunshine web UI password
```

1. `cloud-rig` appears in your Tailscale admin console after a minute or two. The rest of the bootstrap and the reboot take about ten minutes more. To watch it, or to see why it stopped, connect with `tailscale ssh ubuntu@cloud-rig` (`rig@cloud-rig` on Azure) and read `/var/log/rig-bootstrap.log` with `sudo`. If the VM never appears in the tailnet, nothing can reach it from outside, so read its boot output through the cloud instead: `gcloud compute instances get-serial-port-output`, `aws ec2 get-console-output --latest`, or `az vm run-command invoke` with a `tail` of the log.
2. In Moonlight, add the host `cloud-rig` (or its 100.x address). Moonlight shows a PIN.
3. Open `https://cloud-rig:47990` (self-signed certificate), log in as `gamer` with the printed password, and enter the PIN on the PIN page.
4. Start **Steam Big Picture** from Moonlight. The first time, Ubuntu's Steam package shows a "Steam installer" dialog: click *Install*. Steam then downloads and unpacks about 2.5 GB, which took around eight minutes on the test VM, before the sign-in screen appears.
5. Log in to Steam, and allow Proton for all titles under *Settings → Compatibility*. Then install a game.

Day to day it's `./rig-gcp.sh start`, play, and walk away. The watchdog switches the VM off 20 minutes after you stop. `./rig-gcp.sh down` deletes everything, including the disk.

## Caveats

- **Anti-cheat.** Games with kernel-level anti-cheat often don't run under Proton, and some refuse to run in any VM, Windows included. Check a game on [Are We Anti-Cheat Yet?](https://areweanticheatyet.com/) before you rely on it.[^26]
- **Spot interruptions.** You can lose a session at any time, with 30 seconds to two minutes of warning. Save often. If a zone keeps reclaiming your VM, try another zone, or switch to on-demand (`SPOT=0` in the AWS script).
- **Prices move.** Spot prices change daily, and the AWS L4 currently costs almost as much on Spot as on-demand. Check the current price before you pick a region.
- **The idle watchdog is a heuristic.** It treats less than 256 KiB of traffic per minute as idle. A stream always sends far more than that, even on a static screen, because the audio alone is above the threshold. A large Steam download also counts as activity. It was only tested with Steam at its sign-in screen. A signed-in Steam client talks to Valve in the background, and if that exceeds the threshold the VM stays on, so check that yours really powers off after the first session.
- **Secrets in logs.** The script traces every command, so the Tailscale key and the Sunshine password appear in `/var/log/rig-bootstrap.log` (readable by root only), in cloud-init's own output log and in the VM's console output, which anyone with access to the cloud project can read. The Tailscale key is single-use and short-lived. Change the Sunshine password in its web UI if others share the project.
- **What was tested.** All four scripts pass ShellCheck, and every cloud CLI call is accepted by the current `aws`, `gcloud` and `az` argument parsers. `bootstrap.sh` ran on a real AWS `g4dn.xlarge` (Tesla T4, Ubuntu 24.04), skipping only the Tailscale login. The Tailscale step has since moved from the end of the script to the start, and that order is untested too. The `MetaModes` and Steam-flag fixes came after that run and were applied on the same VM by hand, so the final script hasn't had a clean run from scratch. The tests covered the driver install, the X server, OpenGL 4.6 and Vulkan 1.4 on the T4, Sunshine's X11 capture with H.264 and HEVC NVENC (no AV1, as expected on a T4), the services starting at boot, Steam Big Picture up to the sign-in screen, and the idle watchdog powering the VM off after its 10-minute grace period and 20 quiet minutes. No game was streamed through Moonlight end to end, because the test VM wasn't on a tailnet. The GCP and Azure scripts have only been checked against their CLIs, not run, and Azure's self-deallocation and the GRID driver path for fractional A10s are untested. The L4 and A10 may not come with the virtual monitor the AWS T4 has. In that case `MetaModes` has nothing to apply to, and X runs on the empty virtual screen instead.

## Closing thoughts

Renting a hyperscaler GPU for gaming is not the bargain the Spot prices suggest. Once the egress meter starts, you pay $1 or more an hour, whichever cloud you pick. What you get for that is a machine that's entirely yours, with every game you own, no queue and no hour cap. For a few hours a week of games the streaming services don't carry, a Spot L4 on Google Cloud is the cheapest way to get there. For anything more, buy the PC, or pay NVIDIA the $19.99.

## References

[^1]: [NVIDIA T4](https://www.nvidia.com/en-us/data-center/tesla-t4/), NVIDIA.
[^2]: [NVIDIA A10](https://www.nvidia.com/en-us/data-center/products/a10-gpu/), NVIDIA.
[^3]: [NVIDIA L4](https://www.nvidia.com/en-us/data-center/l4/), NVIDIA.
[^4]: [Azure N-series AMD GPU driver installation guide for Linux](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/azure-n-series-amd-gpu-driver-linux-installation-guide), Microsoft Learn.
[^5]: [Amazon EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/), AWS.
[^6]: [Accelerator-optimized VM pricing](https://cloud.google.com/products/compute/pricing/accelerator-optimized), Google Cloud.
[^7]: [Linux Virtual Machines pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/), Microsoft Azure; queried through the [Azure Retail Prices API](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices).
[^8]: [Azure Retail Prices API](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices), Microsoft Learn: managed disk, public IP and Spot VM prices for East US.
[^9]: [Amazon EC2 instance comparison](https://instances.vantage.sh/), Vantage; see also [Amazon EC2 Spot Instances pricing](https://aws.amazon.com/ec2/spot/pricing/), AWS.
[^10]: [Behavior of Spot Instance interruptions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/interruption-behavior.html), AWS documentation.
[^11]: [Spot VMs](https://cloud.google.com/compute/docs/instances/spot), Google Cloud documentation.
[^12]: [Use Azure Spot Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms), Microsoft Learn.
[^13]: [AWS Free Tier data transfer expansion: 100 GB from regions](https://aws.amazon.com/blogs/aws/aws-free-tier-data-transfer-expansion-100-gb-from-regions-and-1-tb-from-amazon-cloudfront-per-month/), AWS News Blog.
[^14]: [Network pricing](https://cloud.google.com/vpc/network-pricing), Google Cloud.
[^15]: [Bandwidth pricing](https://azure.microsoft.com/en-us/pricing/details/bandwidth/), Microsoft Azure.
[^16]: [Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/), AWS.
[^17]: [Disk and image pricing](https://cloud.google.com/compute/disks-image-pricing), Google Cloud.
[^18]: [New: AWS public IPv4 address charge](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/), AWS News Blog.
[^19]: [GeForce NOW memberships](https://www.nvidia.com/en-us/geforce-now/memberships/), NVIDIA.
[^20]: [GCPing.com: service discontinued](https://gcping.com/), GCPing; archived source at [GoogleCloudPlatform/gcping](https://github.com/GoogleCloudPlatform/gcping). Alternative: [Performance Dashboard overview](https://cloud.google.com/network-intelligence-center/docs/performance-dashboard/concepts/overview), Google Cloud documentation.
[^21]: [Install NVIDIA GPU drivers on N-series VMs running Linux](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/n-series-driver-setup), Microsoft Learn.
[^22]: [States and billing status of Azure Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing), Microsoft Learn.
[^23]: [Resource usage and quotas](https://cloud.google.com/compute/resource-usage), Google Cloud documentation.
[^24]: [Auth keys](https://tailscale.com/kb/1085/auth-keys), Tailscale documentation.
[^25]: [Work with Spot Instance requests](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances-request.html), AWS documentation.
[^26]: [Are We Anti-Cheat Yet?](https://areweanticheatyet.com/), community database.
