# Setting up Kokoro for spoken weather

MetarMap2 can read an airport's METAR (AWOS) and its real ATIS aloud. The Chart is a small Raspberry Pi, so it doesn't make the speech itself: it sends the words to a **speech server** on another computer and plays back the audio it gets.

[Kokoro](https://github.com/remsky/Kokoro-FastAPI) (Kokoro-FastAPI) is one of the two servers MetarMap2 can use. It's free and open source (Apache 2.0), natural sounding, and runs on your own hardware: a spare PC, a NAS, a Mac, or a Proxmox box. (The other option is Piper in Home Assistant; see *Spoken weather* in the README.)

This page gets a Kokoro server running three ways, then connects the Chart to it:

1. [Docker](#1-docker): the quickest
2. [uv, no Docker](#2-native-install-with-uv): a plain install on Linux or macOS
3. [Proxmox LXC](#3-proxmox-lxc), including [GPU passthrough](#4-gpu-passthrough-on-proxmox)

Then: [connect MetarMap2](#5-connect-metarmap2), [test it](#6-test-it) and [troubleshooting](#7-troubleshooting).

## Before you start

- **CPU or GPU?** Kokoro runs fine on a CPU, just slower. A GPU makes it much faster, which matters most for ATIS (a minute of speech). For a sense of scale: on the author's Kokoro server, a 73-second ATIS took about 26 seconds to generate the first time. After that the Chart keeps the audio, so playing it again is instant, until the text changes.
- **Where it runs:** any computer on the same network as the Chart. Give it a fixed address (a static IP or a DHCP reservation), because you'll type that address into the Chart.
- **Port:** Kokoro listens on **8880**.
- **Security:** Kokoro-FastAPI has no login unless you set one, and MetarMap2 doesn't send a key. Keep it on your home network; don't expose port 8880 to the internet.

---

## 1. Docker

Pre-built images include the model, so there's nothing else to download.

Install [Docker Engine](https://docs.docker.com/engine/install/) first.

### CPU

```sh
docker run -d --name kokoro --restart unless-stopped \
  -p 8880:8880 \
  ghcr.io/remsky/kokoro-fastapi-cpu:latest
```

### NVIDIA GPU

You need the NVIDIA driver and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) on the Docker host. After installing the toolkit:

```sh
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# check Docker can see the GPU
docker run --rm --gpus all ubuntu nvidia-smi
```

Then run Kokoro with the GPU image:

```sh
docker run -d --name kokoro --restart unless-stopped \
  --gpus all -p 8880:8880 \
  ghcr.io/remsky/kokoro-fastapi-gpu:latest
```

Pick the image tag for your card (from the project's README):

| Your GPU | Image |
|---|---|
| GTX 900-series through RTX 40 | `ghcr.io/remsky/kokoro-fastapi-gpu:latest` (CUDA 12.6) |
| RTX 50-series (Blackwell) | `ghcr.io/remsky/kokoro-fastapi-gpu:latest-cu128` |
| AMD (ROCm, experimental) | `ghcr.io/remsky/kokoro-fastapi-rocm:latest`, run with `--device=/dev/kfd --device=/dev/dri` instead of `--gpus all` |

The project suggests pinning a release tag instead of `:latest` once it works, so an update doesn't surprise you. Find the release tags on the project's [releases page](https://github.com/remsky/Kokoro-FastAPI/releases) and put one after the colon in place of `latest`.

### Docker Compose (optional)

If you'd rather keep it in a file:

```sh
git clone https://github.com/remsky/Kokoro-FastAPI.git
cd Kokoro-FastAPI/docker/cpu      # or docker/gpu for NVIDIA
docker compose up -d --build
```

### Updating and logs

```sh
docker logs -f kokoro      # what it's doing

# to update: pull the image, remove the old container, then run the docker run command above again
docker pull ghcr.io/remsky/kokoro-fastapi-cpu:latest
docker rm -f kokoro
```

Skip ahead to [Connect MetarMap2](#5-connect-metarmap2).

---

## 2. Native install with uv

No Docker: Kokoro runs straight on the computer, managed by [uv](https://docs.astral.sh/uv/), a fast Python package and project manager. uv installs the right Python and the dependencies by itself, so you don't need to set up a virtual environment.

### Install the pieces

**Debian / Ubuntu:**

```sh
sudo apt update
sudo apt install -y git curl espeak-ng
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**macOS (Homebrew):**

```sh
brew install git espeak-ng uv
```

`espeak-ng` is a speech tool Kokoro uses as a fallback for words it doesn't know. Close and reopen the terminal after installing uv, so it's on your path.

### Get Kokoro and start it

```sh
git clone https://github.com/remsky/Kokoro-FastAPI.git
cd Kokoro-FastAPI

./start-cpu.sh        # CPU
# ./start-gpu.sh      # NVIDIA GPU (needs the NVIDIA driver; see section 4 for Proxmox)
# ./start-gpu_mac.sh  # Apple Silicon (uses the GPU through Metal)
```

The first start downloads Python packages and the model, so it takes a few minutes. The project's README also lists a one-time model download you can run yourself if the start script doesn't fetch it:

```sh
python docker/scripts/download_model.py --output api/src/models/v1_0
```

You'll know it's up when this lists voices:

```sh
curl http://localhost:8880/v1/audio/voices
```

On Windows the same scripts exist as `start-cpu.ps1` and `start-gpu.ps1`.

> **About `uvx`:** `uvx` runs a tool published as a package, in a throwaway environment. Kokoro-FastAPI is run from a clone of its repository with its start scripts (which use uv for you), so that's the route on this page. I didn't find a `uvx` one-liner in the project's README.

### Run it at boot (Linux, systemd)

The start script runs in the foreground, so a small systemd service keeps it running and restarts it:

```sh
sudo useradd --system --create-home --shell /usr/sbin/nologin kokoro
sudo -u kokoro -H bash -c 'curl -LsSf https://astral.sh/uv/install.sh | sh'
sudo -u kokoro -H git clone https://github.com/remsky/Kokoro-FastAPI.git /home/kokoro/Kokoro-FastAPI
```

Create `/etc/systemd/system/kokoro.service`:

```ini
[Unit]
Description=Kokoro-FastAPI speech server (for MetarMap2)
After=network-online.target
Wants=network-online.target

[Service]
User=kokoro
WorkingDirectory=/home/kokoro/Kokoro-FastAPI
Environment=PATH=/home/kokoro/.local/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/home/kokoro/Kokoro-FastAPI/start-cpu.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Use `start-gpu.sh` instead of `start-cpu.sh` for an NVIDIA GPU. Then:

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now kokoro
journalctl -u kokoro -f        # watch it start
```

The project's start scripts run it in development mode (with automatic reload), which is fine on a home network. Settings (like the log level) go in a `.env` file in the Kokoro-FastAPI folder; the project's `docs/configuration.md` lists them. Leave `API_KEYS` unset: MetarMap2 can't send a key.

Skip ahead to [Connect MetarMap2](#5-connect-metarmap2).

---

## 3. Proxmox LXC

An LXC container is a good home for Kokoro on Proxmox: it's light, starts in seconds, and (unlike a VM) can share the host's GPU. Inside it you can run Kokoro with uv (simplest) or with Docker.

> These steps follow Proxmox's container documentation and community GPU guides for **Proxmox VE 8.1 or newer** (the `--dev` option below arrived in 8.1). If a step looks different on your version, check the [`pct` documentation](https://pve.proxmox.com/pve-docs/chapter-pct.html).

### Create the container

In the Proxmox web UI:

1. **Templates:** on your storage, *CT Templates > Templates*, download a **Debian 12 (or newer) standard** template.
2. **Create CT:**
   - *General:* a name (`kokoro`), a password or SSH key. **Leave "Unprivileged container" ticked.**
   - *Template:* the Debian one.
   - *Disk:* **20 GB** leaves plenty of room (the Python packages, which include PyTorch, and the model take several GB; Docker images take more).
   - *CPU:* **4 cores**. *Memory:* **4 GB** (8 GB if you use Docker).
   - *Network:* a bridge, with a **static IP** or a DHCP reservation. This is the address you'll give the Chart.
3. Don't start it yet if you plan to add the GPU (next section); otherwise start it.

If you'll use Docker inside the container, turn on nesting (the container's *Options > Features*, or on the host):

```sh
pct set <CTID> --features nesting=1,keyctl=1
```

Replace `<CTID>` with the container's number (like `105`). Open a shell in it from the host with `pct enter <CTID>`, or use SSH.

### Install Kokoro in the container

Pick one:

**A. uv (simplest):** inside the container, follow [section 2](#2-native-install-with-uv) (Debian steps), including the systemd service. No Docker needed.

**B. Docker:** inside the container:

```sh
apt update && apt install -y curl ca-certificates
curl -fsSL https://get.docker.com | sh
```

then follow [section 1](#1-docker) (CPU).

That's enough for a CPU-only server. For the GPU, continue below.

---

## 4. GPU passthrough on Proxmox

This is for an **NVIDIA** card. It shares the host's GPU with the container: the **driver lives on the Proxmox host**, and the container gets the GPU's device files plus a matching driver userspace. The GPU stays usable by the host and by other containers too.

> **Container or VM?** This is *not* PCIe passthrough (VFIO). With VFIO the GPU is handed to one VM and the host can't use it. That also works for Kokoro, but needs IOMMU set up and gives the card to one VM only; see Proxmox's [PCI passthrough guide](https://pve.proxmox.com/wiki/PCI%28e%29_Passthrough) if you prefer that. The LXC way below is simpler and sharable.

### Step 1: install the NVIDIA driver on the Proxmox host

Run these on the **host** (not in a container).

1. **Secure Boot** must be off, or you must sign the driver module. Check in the BIOS.
2. Install the build tools and the headers for your running kernel:

   ```sh
   apt update
   apt install -y build-essential proxmox-headers-$(uname -r)
   ```

   (On older Proxmox releases the package is called `pve-headers-$(uname -r)`.)

3. Stop the open-source `nouveau` driver loading:

   ```sh
   cat > /etc/modprobe.d/blacklist-nouveau.conf <<'EOF'
   blacklist nouveau
   options nouveau modeset=0
   EOF
   update-initramfs -u
   reboot
   ```

4. Install the driver. Download the **Linux x86_64 `.run`** installer for your card from NVIDIA's [driver page](https://www.nvidia.com/Download/index.aspx), then:

   ```sh
   chmod +x NVIDIA-Linux-x86_64-<VERSION>.run
   ./NVIDIA-Linux-x86_64-<VERSION>.run --dkms
   ```

   (`--dkms` rebuilds the driver automatically when Proxmox installs a new kernel.)

5. Check it:

   ```sh
   nvidia-smi
   ```

   You should see your card. **Write down the driver version** (top right, e.g. `575.57.08`): the container needs the very same one.

   ```sh
   nvidia-smi --query-gpu=driver_version --format=csv,noheader
   ```

### Step 2: make the device files appear at every boot

The container will be given these files, so they must exist on the host. Some, like `/dev/nvidia-uvm`, only appear after the GPU is first used. Load the modules at boot and add a udev rule:

```sh
cat > /etc/modules-load.d/nvidia.conf <<'EOF'
nvidia
nvidia_uvm
EOF

cat > /etc/udev/rules.d/70-nvidia.rules <<'EOF'
KERNEL=="nvidia", RUN+="/bin/bash -c '/usr/bin/nvidia-smi -L && /bin/chmod 666 /dev/nvidia*'"
KERNEL=="nvidia_uvm", RUN+="/bin/bash -c '/usr/bin/nvidia-modprobe -c0 -u && /bin/chmod 0666 /dev/nvidia-uvm*'"
EOF

reboot
```

After the reboot, check:

```sh
ls -l /dev/nvidia*
```

You need at least `/dev/nvidia0`, `/dev/nvidiactl`, `/dev/nvidia-uvm` and `/dev/nvidia-uvm-tools`. If `nvidia-uvm` is missing, run `nvidia-smi` once; that creates it. (The `666` permissions let an unprivileged container use them; fine on a home server, but they let any process on the host use the GPU.)

### Step 3: give the devices to the container

**Recommended (Proxmox VE 8.1+):** pass each device with `--dev`, from the host, with the container stopped:

```sh
pct stop <CTID>
pct set <CTID> \
  --dev0 /dev/nvidia0,mode=0666 \
  --dev1 /dev/nvidiactl,mode=0666 \
  --dev2 /dev/nvidia-uvm,mode=0666 \
  --dev3 /dev/nvidia-uvm-tools,mode=0666
pct start <CTID>
```

You can do the same in the UI: the container's *Resources > Add > Device Passthrough*, one per device. If you have `/dev/nvidia-modeset`, you don't need it for Kokoro.

**Older way (or if `--dev` isn't available):** edit `/etc/pve/lxc/<CTID>.conf` on the host and add lines like these. The `195` is the number NVIDIA uses for `nvidia0` and `nvidiactl`; the `nvidia-uvm` number varies per machine, so read it from `ls -l /dev/nvidia-uvm`: it's the first of the two numbers where the file size would be, before the comma (for `crw-rw-rw- 1 root root 511, 0 ...` it's `511`). Use yours in place of `511`:

```
lxc.cgroup2.devices.allow: c 195:* rwm
lxc.cgroup2.devices.allow: c 511:* rwm
lxc.mount.entry: /dev/nvidia0 dev/nvidia0 none bind,optional,create=file
lxc.mount.entry: /dev/nvidiactl dev/nvidiactl none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-uvm dev/nvidia-uvm none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-uvm-tools dev/nvidia-uvm-tools none bind,optional,create=file
```

Then restart the container (`pct reboot <CTID>`).

### Step 4: install the driver's userspace inside the container

Inside the container, install **the same driver version** as the host, **without** the kernel module (the host already has that):

```sh
apt update && apt install -y wget kmod libc6-dev pkg-config

wget https://us.download.nvidia.com/XFree86/Linux-x86_64/<VERSION>/NVIDIA-Linux-x86_64-<VERSION>.run
chmod +x NVIDIA-Linux-x86_64-<VERSION>.run
./NVIDIA-Linux-x86_64-<VERSION>.run --no-kernel-module
```

(`<VERSION>` is the version from step 1. If that download address isn't found, get the installer from NVIDIA's driver page, or copy the file you used on the host with `pct push`.) Accept the defaults; ignore warnings about the X server or about 32-bit libraries. Then:

```sh
nvidia-smi
```

It should show the **same** card and version as on the host. If it does, the GPU is available in the container.

### Step 5: run Kokoro on the GPU

**With uv:** in the container, as in section 2, but with the GPU start script (and in the systemd unit):

```sh
./start-gpu.sh
```

**With Docker:** install the NVIDIA Container Toolkit in the container (NVIDIA's [install guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), the apt steps), then:

```sh
nvidia-ctk runtime configure --runtime=docker
# inside a container the toolkit usually can't manage cgroups itself:
sed -i 's/^#\?no-cgroups = .*/no-cgroups = true/' /etc/nvidia-container-runtime/config.toml
systemctl restart docker

docker run --rm --gpus all ubuntu nvidia-smi        # should show the card
docker run -d --name kokoro --restart unless-stopped --gpus all -p 8880:8880 \
  ghcr.io/remsky/kokoro-fastapi-gpu:latest
```

(RTX 50-series: use the `latest-cu128` image. See the table in section 1.) The container needs `nesting=1,keyctl=1` set, as above.

To confirm the GPU is working, watch `nvidia-smi` **on the host** while you play an ATIS: you'll see a python process using the card and some of its memory.

### Keeping it working

- **The host and container driver versions must stay identical.** If you update the driver on the host, install the same new version in the container, or `nvidia-smi` in the container fails with a "driver/library version mismatch".
- A new Proxmox kernel rebuilds the driver by itself if you installed with `--dkms`; reboot after a kernel update and check `nvidia-smi` on the host.
- After a host reboot, if the container has no GPU, check `ls -l /dev/nvidia*` on the host first (step 2).

---

## 5. Connect MetarMap2

On the Chart: **Config > System > Spoken weather**.

1. Turn on **Enable speech**.
2. **Speech server:** choose **Kokoro**.
3. **Kokoro server:** the computer's address and port, e.g. `http://192.168.0.164:8880` (for Proxmox, the container's IP).
4. **Voice:** `af_heart` is a good start. `af_` and `am_` are American (female, male), `bf_` and `bm_` British. See all of them at `http://<server>:8880/v1/audio/voices`.
5. **Speed:** 1 is normal.
6. Press **Test**. It plays the first airport's weather, or says what's wrong.

For airports with a digital ATIS, also turn on **Spoken ATIS**; see *Spoken ATIS* in the README.

The first time you play an airport, the Chart waits for Kokoro to make the audio: an AWOS is short, and an ATIS (a minute or more of speech) takes longer, about half a minute on the author's server. The Chart allows up to **2 minutes** by default (**Time limit**, right below Spoken ATIS in the same card, 5 to 300 seconds). A Kokoro without a GPU may need a longer Time limit for a long ATIS. The Copilot waits 120 s for the first audio. After that the audio is kept until the text changes.

If Kokoro doesn't answer in time, the Chart says "Kokoro didn't answer in N s", then stops asking it for 30 seconds (longer each time, up to 5 minutes) and answers at once "The speech server isn't answering; trying again in N s". **Test** in Config and the speaker on the Pronunciation page still ask Kokoro at once, so you can try again right after restarting it. Asking for the same text twice at once makes one recording.

---

## 6. Test it

Check the server on its own first, from any computer (change the address):

```sh
# 1. is it up? lists the voices
curl http://192.168.0.164:8880/v1/audio/voices

# 2. make a clip and play it
curl http://192.168.0.164:8880/v1/audio/speech \
  -H "Content-Type: application/json" \
  -d '{"model":"kokoro","input":"Wind two seven zero at one two. Altimeter tree zero zero five.","voice":"af_heart","response_format":"wav"}' \
  -o test.wav
```

Open `test.wav`. Kokoro also has a web page to try voices at `http://<server>:8880/web` and API docs at `http://<server>:8880/docs`.

Then check the Chart can reach it (run on the Pi, or from any computer on the same network): `curl http://<server>:8880/v1/audio/voices`.

---

## 7. Troubleshooting

| What you see | Try |
|---|---|
| "Couldn't reach Kokoro at http://…" on Test | The server isn't running, or the address or port is wrong. From another computer: `curl http://<server>:8880/v1/audio/voices`. Check the container or service is running (`docker ps`, `systemctl status kokoro`) and the address is the one it has now. A firewall on the server may block 8880. |
| It worked, then stopped after a reboot | Docker: add `--restart unless-stopped`. uv: use the systemd service. Proxmox: tick *Start at boot* in the container's *Options*. |
| The first play is very slow | Normal: Kokoro loads the model on the first request, and an ATIS is a minute of speech. The next one of the same text is instant. On a CPU, expect longer; a GPU helps a lot. |
| "Kokoro said 500: …" | Look at its log: `docker logs kokoro` or `journalctl -u kokoro`. |
| It runs but is slow with a GPU | Check the GPU is used: `nvidia-smi` on the machine running Kokoro while it speaks. If not, you're on the CPU image/script, or the container lost the GPU (`nvidia-smi` inside it fails). |
| `nvidia-smi` in the Proxmox container fails | Driver versions differ between host and container; `/dev/nvidia*` is missing on the host; or the container wasn't restarted after adding the devices. Compare `nvidia-smi` on both. |
| `docker run --gpus all` errors in an LXC | The container needs `nesting=1,keyctl=1`, the NVIDIA Container Toolkit configured for Docker, and `no-cgroups = true` in `/etc/nvidia-container-runtime/config.toml`. |
| Spoken weather takes minutes, or downloads are slow on the Chart | Check Wi-Fi power saving on the Chart: `iw dev wlan0 get power_save` should say `Power save: off`. With it on, a Pi Zero W downloaded from other hosts at about 19 KB/s (about 690 KB/s with it off). `./install.sh` now turns it off for good (it installs `iw` and adds a `wifi-powersave-off.service` systemd unit, or sets NetworkManager's `wifi.powersave = 2`), so re-run `./install.sh` on an existing Chart to get it. Also check the network path between the Chart and the speech server (Wi-Fi signal, a slow router). |
| "Kokoro didn't answer in N s" | The server is slow or stuck. Raise **Time limit** in Config > System > Spoken weather (a Kokoro without a GPU may need more), and look at its log. |
| A voice sounds wrong, or says an ATIS word oddly | Change the voice or speed in Config. For an ATIS word the Chart says badly, use the Chart's **Pronunciation** page (Config > System > Spoken weather). The word "ATIS" itself is handled already: the Chart sends it to Kokoro with its pronunciation override (`[ATIS](/ˈAtɪs/)`), so it should not need an entry. |

## See also

- [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI): the server (docs, voices, configuration, troubleshooting)
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- [NVIDIA Container Toolkit install guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
- [Proxmox VE container (`pct`) documentation](https://pve.proxmox.com/pve-docs/chapter-pct.html)
- MetarMap2 README: *Spoken weather* and *Spoken ATIS*
