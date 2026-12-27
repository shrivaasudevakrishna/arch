<div align="center">

# 🤖 Jarvis

### Arch Linux AI Workstation

![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![GNOME Wayland](https://img.shields.io/badge/GNOME_Wayland-4A86CF?style=for-the-badge&logo=gnome&logoColor=white)
![RTX 4070](https://img.shields.io/badge/RTX_4070_12GB-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![OpenCode](https://img.shields.io/badge/OpenCode-000000?style=for-the-badge&logo=terminal&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Btrfs](https://img.shields.io/badge/Btrfs-F3A712?style=for-the-badge&logo=linux&logoColor=white)

**Fast desktop on the iGPU. Full 12GB VRAM for AI. Snapshots for bad updates, restic for bad days.**

</div>

---

## 📋 Table of Contents

- [Hardware](#hardware)
- [Storage](#storage)
- [Part 0: BIOS Tweaks](#bios)
- [Part 1: Pre-Install Backup](#backup)
- [Part 2: Boot the Arch ISO](#iso)
- [Part 3: Partitioning](#partitioning)
- [Part 4: Base Install](#base)
- [Part 5: System Configuration](#config)
- [Part 6: Bootloader](#bootloader)
- [Part 7: GNOME Desktop on iGPU](#gnome)
- [Part 8: NVIDIA Headless Setup](#nvidia)
- [Part 9: Zram Swap](#zram)
- [Part 10: Snapshots with Snapper](#snapper)
- [Part 11: Firewall](#firewall)
- [Part 12: Docker with NVIDIA Runtime](#docker)
- [Part 13: Ollama and Model Stack](#ollama)
- [Part 14: Open WebUI and SearXNG](#open-webui)
- [Part 15: ComfyUI Full Stack](#comfyui)
- [Part 16: Developer Tools and OpenCode](#devtools)
- [Part 17: Git and SSH](#git)
- [Part 18: Shell Setup](#shell)
- [Part 19: Media and Daily Apps](#apps)
- [Part 20: Performance Tweaks](#performance)
- [Part 21: Backups with Restic](#restic)
- [Part 22: System cleaner setup](#clean)

---

<a id="hardware"></a>

## 🖥️ Hardware

| Component | Detail |
| :--- | :--- |
| **CPU** | AMD Ryzen 5 5600G, 6 cores, Vega iGPU |
| **GPU** | NVIDIA RTX 4070 12GB, headless, AI only |
| **RAM** | 48GB DDR4 3200, 16+8+16+8, dual channel |
| **Motherboard** | B550M |
| **Display** | 1440p 75Hz, connected to motherboard HDMI/DP |
| **Desktop** | GNOME on Wayland, rendered by the iGPU |

> [!IMPORTANT]
> Monitor cable goes into the motherboard, not the RTX 4070. The 4070 stays free so all 12GB VRAM is available for models.

### Design Principles

| Principle | How |
| :--- | :--- |
| **Stability** | LTS kernel daily driver, mainline kernel fallback |
| **Recovery** | Btrfs snapshots bootable from GRUB |
| **Isolation** | ComfyUI, Open WebUI, and SearXNG in Docker, data on the Hynix |
| **Privacy** | Web UIs bound to `127.0.0.1`, Ollama firewalled to Docker bridge only, UFW deny incoming, OpenCode defaults to local model |
| **Value** | Quantized models and MoE offload squeeze maximum from existing hardware |
| **No redundancy** | One tool per job. Voice input is Open WebUI's mic, not a separate dictation daemon |

---

<a id="storage"></a>

## 💽 Storage

| Drive | Device | Role |
| :--- | :--- |
| **WD_BLACK SN770 1TB** | `nvme1n1` | Arch system, GNOME, `/home`, hot AI models |
| **SK hynix Gold P31 1TB** | `nvme0n1` | `/data`: Docker, compose projects, cold models, ComfyUI output, backups |

> [!NOTE]
> The Ryzen 5 5600G is PCIe Gen3 only, so both drives run at Gen3 x4, 8.0 GT/s, roughly 3,500 MB/s. The SN770 is capped below its Gen4 rating in this system and only unlocks full speed if the CPU is upgraded later. Model loading speed is effectively identical on either drive.

### Layout

**SN770 `nvme1n1`, system drive, 931.5G:**

| Partition | Size | Mount | Filesystem |
| :--- | :--- | :--- | :--- |
| `nvme1n1p1` | 1GiB | `/boot` | FAT32, EFI |
| `nvme1n1p2` | Rest, ~930GiB | `/`, `/home`, `/var/log`, `/.snapshots` | Btrfs subvolumes, zstd, noatime |

**Hynix Gold P31 `nvme0n1`, data drive, 953.9G:**

| Partition | Size | Mount | Filesystem |
| :--- | :--- | :--- | :--- |
| `nvme0n1p1` | Full drive, ~954GiB | `/data` | Btrfs, zstd, noatime |

```text
/data
├── docker/        # Docker data root, root-owned, Docker manages it
├── compose/       # Compose projects, owned by krishna
├── models/        # Cold Ollama and ComfyUI models
├── comfyui/       # ComfyUI output, input, custom nodes, caches
└── backup/        # Restic repository
```

Hot models you use daily stay on the SN770 with the system. Everything bulky, cold, or regenerable lives on the Hynix, so a system reinstall or snapshot rollback never touches your data drive.

> [!WARNING]
> Device names can swap between boots and in the installer. Always verify by model with `lsblk -o NAME,SIZE,MODEL` before partitioning. SN770 is system, Hynix is data, regardless of the `nvme` number.

---

<a id="bios"></a>

## ⚙️ Part 0: BIOS Tweaks

Do this before booting the Arch ISO. Menu names vary slightly by board vendor, search function in BIOS helps.

**0.1 Display and iGPU**

| Setting | Value | Why |
| :--- | :--- | :--- |
| Primary Display / Initial Display Output | **IGFX / Integrated Graphics** | GNOME renders on the Vega, RTX 4070 stays headless for AI |
| Integrated Graphics | **Force / Enabled** | Never let it auto-disable because a dGPU is present |
| UMA Frame Buffer Size | **1G** | Enough for 1440p desktop, leaves RAM for model offload. Do not set 4G or 8G |

**0.2 Memory**

| Setting | Value | Why |
| :--- | :--- | :--- |
| XMP / DOCP / A-XMP | **Profile 1, DDR4-3200** | Your 48GB kit speed, matters for CPU offload bandwidth |
| Memory voltage | **1.35V** if XMP does not set it | Standard for 3200 kits |

> [!WARNING]
> 16+8+16+8 is a mixed configuration. If XMP 3200 is unstable, drop to 3000 or 2933 before debugging anything else in Arch. Run MemTest86 for one full pass after enabling XMP.

**0.3 GPU and PCIe**

| Setting | Value | Why |
| :--- | :--- | :--- |
| Above 4G Decoding | **Enabled** | Required for Resizable BAR |
| Re-Size BAR Support | **Enabled** | Better VRAM access for the 4070 |
| PCIe slot speed | **Auto** | 5600G is Gen3 only, both NVMe drives run Gen3 x4 regardless |

**0.4 CPU**

| Setting | Value | Why |
| :--- | :--- | :--- |
| SVM Mode | **Enabled** | Virtualization, Docker and VMs |
| IOMMU | **Enabled** | Device isolation, harmless to leave on |
| Precision Boost Overdrive | **Auto** | Stock boost behavior, no manual overclock on a workstation |
| Global C-State Control | **Enabled** | Idle power saving, no stability cost on Cezanne |

**0.5 Boot and Security**

| Setting | Value | Why |
| :--- | :--- | :--- |
| Boot Mode | **UEFI only** | No legacy boot |
| CSM | **Disabled** | Required for ReBAR and clean UEFI |
| Secure Boot | **Disabled** | Arch ISO and NVIDIA DKMS modules without signing hassle |
| Fast Boot | **Disabled** | So you can always reach BIOS and the boot menu |
| Boot order | **SN770 first** after install, USB first during install | System drive is the WD_BLACK SN770 |

**0.6 Power**

| Setting | Value | Why |
| :--- | :--- | :--- |
| ErP Ready | **Disabled** | Keeps USB wake and Wake-on-LAN available |
| Restore on AC Power Loss | **Power On** or Last State | Jarvis comes back after a power cut |
| Wake on LAN | **Enabled** if you want remote wake | Optional |

---

<a id="backup"></a>

## 📦 Part 1: Pre-Install Backup

Back up `/home`, browser profiles, SSH keys, and any model or ComfyUI files you cannot re-download. Verify the backup opens before wiping anything.

✅ **Checkpoint:** Backup verified on external media, not on either NVMe being wiped.

---

<a id="iso"></a>

## 💿 Part 2: Boot the Arch ISO

Boot the Arch ISO in UEFI mode, connect to network, verify both drives by model:

```bash
lsblk -o NAME,SIZE,MODEL
```

Set variables after verifying, SN770 is system, Hynix is data:

```bash
SYS=/dev/nvme1n1
DATA=/dev/nvme0n1
lsblk -o NAME,SIZE,MODEL $SYS $DATA
```

If the models are reversed in the installer, swap the variables.

✅ **Checkpoint:** Internet works, `SYS` is the SN770, `DATA` is the Hynix. No doubt.

---

<a id="partitioning"></a>

## 🗂️ Part 3: Partitioning

> [!CAUTION]
> This wipes both drives. Part 1 must be complete.

**3.1 SN770, system drive:**

```bash
cfdisk $SYS
```

Create a 1GiB EFI System partition and use the rest as Linux filesystem. Then:

```bash
mkfs.fat -F32 ${SYS}p1
mkfs.btrfs -f -L jarvis ${SYS}p2
```

**3.2 Hynix, data drive:**

```bash
cfdisk $DATA
```

Create one Linux filesystem partition using the full drive. Then:

```bash
mkfs.btrfs -f -L data ${DATA}p1
```

**3.3 Btrfs subvolumes on the SN770:**

```bash
mount ${SYS}p2 /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@var_log
btrfs subvolume create /mnt/@snapshots
umount /mnt
```

**3.4 Mount everything, including `/data`, so `genfstab` captures it all:**

```bash
mount -o subvol=@,compress=zstd:1,noatime ${SYS}p2 /mnt
mkdir -p /mnt/{home,var/log,.snapshots,boot,data}
mount -o subvol=@home,compress=zstd:1,noatime ${SYS}p2 /mnt/home
mount -o subvol=@var_log,compress=zstd:1,noatime ${SYS}p2 /mnt/var/log
mount -o subvol=@snapshots,compress=zstd:1,noatime ${SYS}p2 /mnt/.snapshots
mount ${SYS}p1 /mnt/boot
mount -o compress=zstd:1,noatime ${DATA}p1 /mnt/data
mkdir -p /mnt/data/{docker,compose,models,backup}
mkdir -p /mnt/data/comfyui/{output,input,custom_nodes,user/default/workflows,hf-hub,torch-hub}
```

✅ **Checkpoint:** `lsblk -f` shows SN770 with EFI plus Btrfs, Hynix as single Btrfs. `mount | grep btrfs` shows four subvolumes plus `/mnt/data`.

---

<a id="base"></a>

## 📦 Part 4: Base Install

LTS kernel is the daily driver, mainline kernel is the fallback:

```bash
pacstrap -K /mnt base base-devel linux-lts linux-lts-headers linux linux-headers \
  linux-firmware amd-ucode btrfs-progs networkmanager sudo vim git grub efibootmgr
genfstab -U /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab
arch-chroot /mnt
```

✅ **Checkpoint:** No pacstrap errors. `fstab` has UUIDs, subvolume options, and a `/data` entry for the Hynix.

---

<a id="config"></a>

## ⚙️ Part 5: System Configuration

```bash
ln -sf /usr/share/zoneinfo/Asia/Kolkata /etc/localtime
hwclock --systohc
echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
echo "jarvis" > /etc/hostname
```

Create your user:

```bash
useradd -m -G wheel -s /bin/bash krishna
passwd krishna
EDITOR=vim visudo
```

Uncomment `%wheel ALL=(ALL:ALL) ALL`.

Enable networking and give your user ownership of `/data` folders:

```bash
systemctl enable NetworkManager
chown -R krishna:krishna /data/compose /data/models /data/comfyui /data/backup
```

> [!NOTE]
> `/data/docker` stays root-owned. Docker manages it. Compose projects live in `/data/compose`, outside Docker's data root, so your user can edit them without sudo.

✅ **Checkpoint:** User created, sudo works, hostname set, `/data` folders owned correctly.

---

<a id="bootloader"></a>

## 🥾 Part 6: Bootloader

```bash
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
```

Edit `/etc/default/grub`:

```ini
GRUB_TIMEOUT=3
GRUB_CMDLINE_LINUX_DEFAULT="quiet loglevel=3 nvidia_drm.modeset=1"
```

```bash
grub-mkconfig -o /boot/grub/grub.cfg
exit
umount -R /mnt
reboot
```

✅ **Checkpoint:** GRUB shows both LTS and mainline entries, system boots to TTY, login works, `df -h /data` shows the Hynix mounted.

---

<a id="gnome"></a>

## 🖥️ Part 7: GNOME Desktop on iGPU

```bash
nmcli device wifi connect <ssid> password ********
sudo pacman -S --needed gnome gnome-tweaks mesa vulkan-radeon libva-mesa-driver \
  bluez bluez-utils noto-fonts noto-fonts-cjk noto-fonts-emoji noto-fonts-extra
sudo systemctl enable gdm
sudo systemctl enable --now bluetooth
sudo reboot
```

Set display to 1440p 75Hz in Settings. GNOME renders on the Vega iGPU, the 4070 does nothing yet.

✅ **Checkpoint:** GNOME Wayland session, smooth animations, correct refresh rate, Bluetooth toggle works.

---

<a id="nvidia"></a>

## 🎮 Part 8: NVIDIA Headless Setup

Open kernel modules with DKMS so both kernels get drivers:

```bash
sudo pacman -S --needed nvidia-open-dkms nvidia-utils nvidia-settings nvtop
sudo systemctl enable nvidia-persistenced
```

> [!NOTE]
> No `cuda` package. Ollama and Docker containers bring their own CUDA runtime. Install `cuda` only if you compile CUDA code yourself, it is several GB.

Verify the 4070 is visible and idle:

```bash
nvidia-smi
nvtop
```

VRAM usage should be near zero since nothing renders on it.

✅ **Checkpoint:** `nvidia-smi` shows RTX 4070, 12GB, almost no VRAM used at desktop.

---

<a id="zram"></a>

## 🧠 Part 9: Zram Swap

8GB zram is enough with 48GB RAM. It exists for pressure spikes during model offload, not daily use:

```bash
sudo pacman -S --needed zram-generator
sudo tee /etc/systemd/zram-generator.conf <<'EOF'
[zram0]
zram-size = 8192
compression-algorithm = zstd
EOF
sudo systemctl daemon-reload
sudo systemctl start systemd-zram-setup@zram0.service
```

✅ **Checkpoint:** `zramctl` shows 8GB, `free -h` shows swap present.

---

<a id="snapper"></a>

## 📸 Part 10: Snapshots with Snapper

Snapshots cover the SN770 root only. `/data` on the Hynix is never snapshotted or rolled back.

Snapper wants to create its own `/.snapshots` subvolume, but `@snapshots` from Part 3 is already mounted there. Unmount it, let Snapper create its config, delete the subvolume Snapper made, then remount yours:

```bash
sudo pacman -S --needed snapper grub-btrfs inotify-tools
sudo umount /.snapshots
sudo rm -rf /.snapshots
sudo snapper -c root create-config /
sudo btrfs subvolume delete /.snapshots
sudo mkdir /.snapshots
sudo mount -a
sudo chmod 750 /.snapshots
sudo systemctl enable --now grub-btrfsd
sudo systemctl enable --now snapper-timeline.timer snapper-cleanup.timer
```

Create a known-good baseline:

```bash
sudo snapper -c root create --description "clean install baseline"
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

✅ **Checkpoint:** `mount | grep snapshots` shows `@snapshots` mounted, snapshot appears in GRUB menu under the snapshots submenu, and you can boot into it.

---

<a id="firewall"></a>

## 🔥 Part 11: Firewall

Everything local, nothing exposed:

```bash
sudo pacman -S --needed ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw allow from 172.17.0.0/16 to any port 11434 proto tcp comment 'Ollama from Docker only'
```

Web UIs bind to `127.0.0.1` only. Ollama binds `0.0.0.0` for Docker, UFW only allows the Docker bridge. No ports open to the LAN except GSConnect in Part 23.

✅ **Checkpoint:** `sudo ufw status` shows active, deny incoming, and only `172.17.0.0/16` allowed to `11434`.

---

<a id="docker"></a>

## 🐳 Part 12: Docker with NVIDIA Runtime

Docker data root lives on the Hynix at `/data/docker`, keeping images and volumes off the system drive. Compose projects live separately in `/data/compose`:

```bash
sudo pacman -S --needed docker docker-compose nvidia-container-toolkit
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<'EOF'
{
  "data-root": "/data/docker"
}
EOF
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl enable --now docker
sudo usermod -aG docker krishna
docker info | grep "Docker Root Dir"
docker network create jarvis
```

> [!WARNING]
> The `docker` group is effectively root access. Anyone who can run Docker can mount the host filesystem into a container. Only add trusted users, which on Jarvis is just krishna.

Log out and back in, then test GPU passthrough:

```bash
docker run --rm --gpus all nvidia/cuda:12.4.0-base-ubuntu22.04 nvidia-smi
```

✅ **Checkpoint:** Docker Root Dir is `/data/docker`, container sees the RTX 4070, `docker network ls` shows `jarvis`.

---

<a id="ollama"></a>

## 🤖 Part 13: Ollama and Model Stack

Hot models stay on the SN770 in the default location. Cold models can be archived to `/data/models` and copied back when needed:

```bash
sudo pacman -S --needed ollama-cuda
sudo mkdir -p /etc/systemd/system/ollama.service.d
cat << 'EOF' | sudo tee /etc/systemd/system/ollama.service.d/override.conf
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_CONTEXT_LENGTH=16384"
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
Environment="OLLAMA_NUM_PARALLEL=1"
Environment="OLLAMA_KEEP_ALIVE=30m"
EOF
```

> [!NOTE]
> `OLLAMA_HOST=0.0.0.0` is required for Docker. `127.0.0.1` only works for host apps like OpenCode, Open WebUI will fail with `Connect call failed ('172.17.0.1', 11434)` because `host.docker.internal` is the Docker bridge, not localhost. LAN access is blocked by UFW in Part 11, only `172.17.0.0/16` is allowed. One loaded model at a time is ideal on 12GB VRAM, small models reload quickly from NVMe.

Persistent `vm.swappiness=10`, so model offload prefers RAM over zram:

```bash
echo "vm.swappiness=10" | sudo tee /etc/sysctl.d/99-ollama.conf
sudo sysctl --system
sudo systemctl daemon-reload
sudo systemctl enable --now ollama
ss -tlnp | grep 11434
curl http://127.0.0.1:11434
curl http://172.17.0.1:11434
```

**Model stack:**

```bash
ollama pull embeddinggemma-2:440m
ollama pull gemma4:e4b
ollama pull qwen3.5:9b
ollama pull gemma4:12b
ollama pull phi4:14b
ollama pull qwen3.8:27b
cat << 'EOF' > ~/Modelfile.qwen38-16k
FROM qwen3.8:27b
PARAMETER num_ctx 16384
PARAMETER num_thread 6
EOF
ollama create qwen3.8-16k -f ~/Modelfile.qwen38-16k
rm ~/Modelfile.qwen38-16k
ollama rm qwen3.8:27b
ollama pull smtek/Qwen4-35B-A3B:IQ4_XS
cat << 'EOF' > ~/Modelfile.qwen4-16k
FROM smtek/Qwen4-35B-A3B:IQ4_XS
PARAMETER num_ctx 16384
PARAMETER num_thread 6
EOF
ollama create qwen4-16k -f ~/Modelfile.qwen4-16k
rm ~/Modelfile.qwen4-16k
ollama rm smtek/Qwen4-35B-A3B:IQ4_XS
ollama pull flint:40b
cat << 'EOF' > ~/Modelfile.flint-16k
FROM flint:40b
PARAMETER num_ctx 16384
PARAMETER num_thread 6
EOF
ollama create flint-16k -f ~/Modelfile.flint-16k
rm ~/Modelfile.flint-16k
ollama rm flint:40b
ollama pull inkling-2-mini:latest
cat << 'EOF' > ~/Modelfile.inkling-16k
FROM inkling-2-mini:latest
PARAMETER num_ctx 16384
EOF
ollama create inkling-2-mini-16k -f ~/Modelfile.inkling-16k
rm ~/Modelfile.inkling-16k
ollama rm inkling-2-mini:latest
ollama list
```

| Model | Role |
| :--- | :--- |
| `embeddinggemma-2:440m` | Open WebUI document embeddings |
| `gemma4:e4b` | All-VRAM chat and vision |
| `qwen3.5:9b` | Instant subagents, OpenCode small model |
| `gemma4:12b` | All-VRAM chat and vision, larger |
| `phi4:14b` | Dense math / logic / STEM, text only, 16K context |
| `qwen3.8-16k` | Deep reasoning and vision, 27B at 16K context |
| `qwen4-16k` | Best coder, primary agentic coder, 35B-A3B MoE at 16K context |
| `flint-16k` | Second, fastest coder, 40B-A2.5B MoE offload at 16K context |
| `inkling-2-mini-16k` | Surgical coder, 26B-A5B at 16K context |

✅ **Checkpoint:** `ollama list` shows all nine, `sysctl vm.swappiness` shows 10, `ss -tlnp | grep 11434` shows `*:11434`, and both `curl http://127.0.0.1:11434` and `curl http://172.17.0.1:11434` return `Ollama is running`.

---

<a id="open-webui"></a>

## 💬 Part 14: Open WebUI and SearXNG

**14.1 Open WebUI**

Compose project in `/data/compose`, volume data inside `/data/docker`:

```bash
mkdir -p /data/compose/open-webui && cd /data/compose/open-webui
cat > compose.yaml <<'EOF'
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://host.docker.internal:11434
    extra_hosts:
      - "host.docker.internal:host-gateway"
    volumes:
      - open-webui:/app/backend/data
    networks:
      - jarvis
volumes:
  open-webui:
networks:
  jarvis:
    external: true
EOF
docker compose up -d
```

**Local embedding model:**

1. Open Admin Panel, Settings, Documents in Open WebUI at `http://localhost:3000`
2. Change Embedding Model Engine from Default to Ollama
3. Set the Ollama Base URL to `http://host.docker.internal:11434`
4. Set Embedding Model to `embeddinggemma-2:440m` and click Save

**Voice input:** Open WebUI's mic button is the dictation tool for Jarvis, no separate daemon. In Admin Settings, Audio, set the STT engine to local Whisper, not an external API, so voice stays on this machine. Speak a prompt here, copy the transcript, paste into any other app when needed.

**14.2 SearXNG, local web search**

Private, zero-rate-limit web search for Open WebUI across Google, Brave, DuckDuckGo, and GitHub, no API keys. JSON output format is required by Open WebUI:

```bash
mkdir -p /data/compose/searxng && cd /data/compose/searxng
cat > settings.yml <<'EOF'
use_default_settings: true
server:
  secret_key: "change-me-generate-a-long-random-secret"
  limiter: false
search:
  formats:
    - html
    - json
EOF
cat > compose.yaml <<'EOF'
services:
  searxng:
    image: docker.io/searxng/searxng:latest
    container_name: searxng
    restart: unless-stopped
    ports:
      - "127.0.0.1:8081:8080"
    volumes:
      - ./settings.yml:/etc/searxng/settings.yml
    networks:
      - jarvis
networks:
  jarvis:
    external: true
EOF
docker compose up -d
```

> [!NOTE]
> No `:Z` volume suffix, that was Fedora SELinux. Arch does not need it. Open WebUI reaches SearXNG by container name on the `jarvis` network, not via `host.docker.internal:8081`, because that port is published on `127.0.0.1` only.

**Connect SearXNG to Open WebUI:**

1. Open `http://localhost:3000`, profile icon, Admin Panel, Settings, Web Search
2. Toggle Web Search On
3. Set Web Search Engine to `searxng`
4. Set SearXNG Query URL to `http://searxng:8080/search?q=<query>`
5. Click Save. Toggle the Web Search globe icon in any chat to search live docs

✅ **Checkpoint:** `http://localhost:3000` loads, models listed, mic transcribes locally, document upload embeds with `embeddinggemma-2:440m`, web search returns results.

---

<a id="comfyui"></a>

## 🎨 Part 15: ComfyUI Full Stack

Image, video, audio, music, and TTS. `yanwk/comfyui-boot:cu130-slim-v2` runs ComfyUI under `/root/ComfyUI` with PyTorch, CUDA 13, Triton, and SageAttention pre-installed.

> [!WARNING]
> Do not run ComfyUI generation and a large Ollama model at the same time. Stop one before starting the other, or both will fight for the 12GB VRAM and system RAM.

Hot models on the SN770 in your home. Output, input, custom nodes, user workflows, and caches on the Hynix:

```bash
mkdir -p ~/comfyui/models/{checkpoints,diffusion_models,unet,vae,text_encoders,loras,upscale_models,kokoro}
mkdir -p /data/compose/comfyui && cd /data/compose/comfyui
cat > compose.yaml <<'EOF'
services:
  comfyui:
    image: yanwk/comfyui-boot:cu130-slim-v2
    container_name: comfyui
    restart: unless-stopped
    ports:
      - "127.0.0.1:8188:8188"
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    environment:
      - CLI_ARGS=--listen 0.0.0.0 --port 8188 --enable-cors-header --reserve-vram 1.5 --lowvram
      - PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
      - HF_XET_HIGH_PERFORMANCE=1
    volumes:
      - /home/krishna/comfyui/models:/root/ComfyUI/models
      - /data/comfyui/output:/root/ComfyUI/output
      - /data/comfyui/input:/root/ComfyUI/input
      - /data/comfyui/custom_nodes:/root/ComfyUI/custom_nodes
      - /data/comfyui/user:/root/ComfyUI/user
      - /data/comfyui/hf-hub:/root/.cache/huggingface/hub
      - /data/comfyui/torch-hub:/root/.cache/torch/hub
    networks:
      - jarvis

networks:
  jarvis:
    external: true
EOF
docker compose up -d
```

**Download Complete Model Stack (12GB VRAM Optimized)**
* Install `huggingface_hub` on the host and take ownership of `~/comfyui` so your `krishna` user can create directories and save model files inside `models/`:
```bash
docker exec -it comfyui sed -i 's/security_level = .*/security_level = weak/' /root/ComfyUI/user/__manager/config.ini
docker exec -it comfyui bash -c '
for f in /root/ComfyUI/user/__manager/config.ini /default-comfyui-bundle/ComfyUI/user/__manager/config.ini; do
  grep -q "^allow_flagged_nodepack_install" "$f" || echo "allow_flagged_nodepack_install = true" >> "$f"
done
'
docker restart comfyui

sudo pacman -S python-huggingface-hub
sudo chown -R $USER:$USER ~/comfyui
```
* Every model below fits RTX 4070 12GB using FP8/INT8/Q4 weights while offloading text encoders and VAEs into your 48GB system RAM (`--lowvram`).
```bash
HF_XET_HIGH_PERFORMANCE=1 python3 - << 'EOF'
from huggingface_hub import hf_hub_download
import shutil, os

downloads = [
    # 1. IMAGE MODELS
    ("Comfy-Org/Flux-1-Dev", "flux1-dev-fp8.safetensors", "checkpoints"),
    ("Kijai/flux-fp8", "flux-vae-bf16.safetensors", "vae"),
    ("comfyanonymous/flux_text_encoders", "clip_l.safetensors", "text_encoders"),
    ("comfyanonymous/flux_text_encoders", "t5xxl_fp8_e4m3fn_scaled.safetensors", "text_encoders"),
    ("Comfy-Org/z_image_turbo", "split_files/diffusion_models/z_image_turbo_bf16.safetensors", "diffusion_models"),
    ("Comfy-Org/z_image_turbo", "split_files/text_encoders/qwen_3_4b.safetensors", "text_encoders"),
    ("city96/Qwen-Image-gguf", "qwen-image-Q4_K_M.gguf", "unet"),
    ("Comfy-Org/Qwen-Image_ComfyUI", "split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors", "text_encoders"),
    ("Comfy-Org/Qwen-Image_ComfyUI", "split_files/vae/qwen_image_vae.safetensors", "vae"),

    # 2. VIDEO MODELS (LTX-2 + Wan 2.2 5B)
    ("Kijai/LTXV2_comfy", "diffusion_models/ltx-2-19b-distilled_Q4_K_M.gguf", "unet"),
    ("Kijai/LTXV2_comfy", "VAE/LTX2_video_vae_bf16.safetensors", "vae"),
    ("Kijai/LTXV2_comfy", "VAE/LTX2_audio_vae_bf16.safetensors", "vae"),
    ("Kijai/LTXV2_comfy", "text_encoders/ltx-2-19b-embeddings_connector_distill_bf16.safetensors", "text_encoders"),
    ("Comfy-Org/ltx-2", "split_files/text_encoders/gemma_3_12B_it_fp4_mixed.safetensors", "text_encoders"),
    ("Comfy-Org/Wan_2.2_ComfyUI_Repackaged", "split_files/diffusion_models/wan2.2_ti2v_5B_fp16.safetensors", "diffusion_models"),
    ("Comfy-Org/Wan_2.2_ComfyUI_Repackaged", "split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors", "text_encoders"),
    ("Comfy-Org/Wan_2.2_ComfyUI_Repackaged", "split_files/vae/wan2.2_vae.safetensors", "vae"),

    # 3. AUDIO / MUSIC / TTS (ACE-Step 1.5 + Kokoro-82M)
    ("Comfy-Org/ACE-Step-1.5", "checkpoints/ace_step_1.5_turbo_aio.safetensors", "checkpoints"),
    ("hexgrad/Kokoro-82M", "kokoro-v1_0.pth", "kokoro"),
    ("hexgrad/Kokoro-82M", "config.json", "kokoro"),

    # 4. IMAGE & VIDEO UPSCALERS
    ("Kim2091/UltraSharp", "4x-UltraSharp.pth", "upscale_models"),
    ("Kim2091/AnimeSharp", "4x-AnimeSharp.safetensors", "upscale_models"),
    ("ai-forever/Real-ESRGAN", "RealESRGAN_x2.pth", "upscale_models"),
]

base = os.path.expanduser("~/comfyui/models")
for repo, filename, subdir in downloads:
    dest_dir = os.path.join(base, subdir)
    os.makedirs(dest_dir, exist_ok=True)
    dest_file = os.path.join(dest_dir, os.path.basename(filename))
    if os.path.exists(dest_file):
        print(f"[SKIP] {dest_file}")
        continue
    print(f"[DOWN] {repo} -> {filename}")
    downloaded = hf_hub_download(repo_id=repo, filename=filename, local_dir=dest_dir)
    if downloaded != dest_file and os.path.exists(downloaded):
        shutil.move(downloaded, dest_file)
print("ALL DOWNLOADS COMPLETE!")
EOF

find ~/comfyui/models -type d -empty -delete
ln -sf ~/comfyui/models/vae/flux-vae-bf16.safetensors ~/comfyui/models/vae/ae.safetensors
```

**C. Install Custom Nodes**
1. Open http://localhost:8188 → click Manager → Custom Nodes Manager.
2. Install these four nodes:
	- ComfyUI-GGUF (city96) - loads `ltx-2-19b-distilled_Q4_K_M.gguf` and `qwen-image-Q4_K_M.gguf`.
	- ComfyUI-KJNodes (kijai) - VRAM management and LTX-2 helper nodes.
	- ComfyUI-VideoHelperSuite (Kosinkadink) - video/audio muxing and MP4 export.
	- ComfyUI-KokoroTTS - lightweight TTS narration on CPU/GPU.
3. Restart the container to load the nodes:
```bash
docker restart comfyui
```

Cold ComfyUI models archive to `/data/models`, copy into `~/comfyui/models` when needed.

✅ **Checkpoint:** `http://localhost:8188` loads, image, video, and TTS test generations complete, VRAM stays under 12GB, output lands in `/data/comfyui/output`.

---

<a id="devtools"></a>

## 💻 Part 16: Developer Tools and OpenCode

```bash
sudo pacman -S --needed code nodejs npm python python-pip go rustup uv \
  ripgrep fd fzf bat eza zoxide jq tmux neovim github-cli \
  gcc cmake curl wget htop btop fastfetch ffmpeg
rustup default stable
uv --version
```

AUR helper:

```bash
git clone https://aur.archlinux.org/yay.git /tmp/yay
cd /tmp/yay && makepkg -si
```

**OpenCode, local coding agent:**

OpenCode 2 is in the official Arch repos. Avoid AUR `opencode-bin`, that is still v1.

```bash
sudo pacman -S --needed opencode
mkdir -p ~/.config/opencode
cat > ~/.config/opencode/opencode.json <<'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (Local)",
      "options": {
        "baseURL": "http://127.0.0.1:11434/v1"
      },
      "models": {
        "qwen4-16k": {
          "name": "Qwen4 35B-A3B IQ4_XS (Best Coder, Primary)",
          "tools": true,
          "reasoning": true,
          "limit": { "context": 16384, "output": 4096 }
        },
        "flint-16k": {
          "name": "Flint 40B-A2.5B (Second, Fastest Coder)",
          "tools": true,
          "limit": { "context": 16384, "output": 4096 }
        },
        "inkling-2-mini-16k": {
          "name": "Inkling 2 Mini 26B-A5B (16K Surgical Coder)",
          "tools": true,
          "limit": { "context": 16384, "output": 4096 }
        },
        "phi4:14b": {
          "name": "Phi-4 14B (Dense Math, Logic and Reasoning)",
          "tools": true,
          "limit": { "context": 16384, "output": 4096 }
        },
        "gemma4:e4b": {
          "name": "Gemma 4 e4B (All-VRAM Chat & Vision)",
          "tools": true,
          "limit": { "context": 16384, "output": 4096 }
        },
        "gemma4:12b": {
          "name": "Gemma 4 12B (All-VRAM Chat & Vision)",
          "tools": true,
          "limit": { "context": 16384, "output": 4096 }
        },
        "qwen3.5:9b": {
          "name": "Qwen3.5 9B (Instant Subagents)",
          "tools": true,
          "limit": { "context": 16384, "output": 4096 }
        },
        "qwen3.8-16k": {
          "name": "Qwen3.8 27B (Deep Reasoning & Vision)",
          "tools": true,
          "limit": { "context": 16384, "output": 4096 }
        }
      }
    }
  },
  "model": "ollama/qwen4-16k",
  "small_model": "ollama/qwen3.5:9b",
  "mcp": {
    "context7": {
      "type": "local",
      "command": ["npx", "-y", "@upstash/context7-mcp"],
      "enabled": true
    }
  }
}
EOF
opencode --version
```

> [!WARNING]
> The `model` default matters. Without it, OpenCode may pick a free cloud model and your code leaves the machine. With this config, default is local `qwen4-16k`, the best coder. Flint is the second, fastest coder. Add cloud providers later with `/connect` only if you want them. Context7 MCP fetches live library docs over the network, disable it if you want fully offline sessions.

In VS Code, install the OpenCode extension from sst.

✅ **Checkpoint:** `code`, `node`, `python`, `cargo`, `uv`, `yay` all run. `opencode` opens in a project folder, `/models` shows all eight local models with qwen4-16k selected, and a test edit works.

**Coder benchmark checkpoint:**

Test Qwen4 and Flint on the same small repo task in OpenCode. Record tokens per second, VRAM, RAM, tool-call success, and whether the edit passes tests.

```bash
ollama ps
nvidia-smi
free -h
```

Qwen4 stays primary only if it completes tool calls reliably. Flint stays second and fastest for quick edits. If Qwen4 fails tool calls repeatedly, swap their roles.

---

<a id="git"></a>

## 🔐 Part 17: Git and SSH

```bash
git config --global user.name "krishna"
git config --global user.email "shrivaasudevakrishna@gmail.com"
git config --global init.defaultBranch main
ssh-keygen -t ed25519 -C "shrivaasudevakrishna@gmail.com"
cat ~/.ssh/id_ed25519.pub
```

Copy the output to GitHub SSH keys, as both an authentication key and a signing key. Then:

```bash
ssh -T git@github.com
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git config --list
```

✅ **Checkpoint:** `ssh -T git@github.com` works, a test commit shows as Verified.

---

<a id="shell"></a>

## 🐚 Part 18: Shell Setup

```bash
sudo pacman -S --needed zsh starship
chsh -s /bin/zsh
echo 'eval "$(starship init zsh)"' >> ~/.zshrc
echo 'eval "$(zoxide init zsh)"' >> ~/.zshrc
```

Useful aliases in `~/.zshrc`:

```bash
alias ll='eza -la --icons'
alias cat='bat'
alias gpu='watch -n 1 nvidia-smi'
alias models='ollama list'
alias data='cd /data'
```

✅ **Checkpoint:** New terminal opens in zsh with Starship prompt, aliases work.

---

<a id="apps"></a>

## 🎵 Part 19: Media and Daily Apps

```bash
sudo pacman -S --needed firefox vlc mpv libreoffice-fresh gimp obs-studio \
  telegram-desktop discord
yay -S spotify visual-studio-code-bin
```

> [!NOTE]
> Skip `visual-studio-code-bin` if the open source `code` package from Part 16 is enough. The OpenCode extension from sst needs the marketplace, which the open source build may not have.

✅ **Checkpoint:** Browser, media, and chat apps installed, hardware video decode works in Firefox via the iGPU.

---

<a id="performance"></a>

## ⚡ Part 20: Performance Tweaks

Trim services you do not use, check boot time:

```bash
systemd-analyze
systemd-analyze blame | head -20
```

Enable TRIM for both NVMe drives:

```bash
sudo systemctl enable fstrim.timer
```

CPU governor for responsiveness during offload:

```bash
sudo pacman -S --needed power-profiles-daemon
sudo systemctl enable --now power-profiles-daemon
powerprofilesctl set performance
```

✅ **Checkpoint:** Boot under ~15 seconds to GDM, no failed services: `systemctl --failed`.

---

<a id="restic"></a>

## 💽 Part 21: Backups with Restic

The repository lives on the Hynix at `/data/backup/restic`. The drive was already partitioned and mounted in Part 3, nothing to format here.

Password file first, then init with it, so the interactive setup and the automated script can never disagree:

```bash
sudo pacman -S --needed restic
mkdir -p ~/scripts ~/.config/restic
echo "change-me-use-a-strong-unique-password" > ~/.config/restic/password
chmod 600 ~/.config/restic/password
restic -r /data/backup/restic --password-file ~/.config/restic/password init
restic -r /data/backup/restic --password-file ~/.config/restic/password backup /home/krishna /data/compose
restic -r /data/backup/restic --password-file ~/.config/restic/password snapshots
```

✅ **Checkpoint:** Snapshot listed, test restore of one file works.

---

<a id="clean"></a>

## Part 22: System cleaner setup
```bash
## 🧹 Part 22: System Cleaner Setup

Install `pacman-contrib` (for `paccache`) and create `~/.local/bin/clean`:

```bash
sudo pacman -S --needed pacman-contrib
mkdir -p ~/.local/bin
```

Create the cleanup script:

```bash
cat << 'EOF' > ~/.local/bin/clean
#!/usr/bin/env bash
# System cleanup utility for Arch Linux
# Usage: clean [-n dry-run] [-y yes] [-d prune-docker]
set -euo pipefail

DRY=false; YES=false; DKR=false
while getopts "nydh" opt; do
  case $opt in
    n) DRY=true ;;
    y) YES=true ;;
    d) DKR=true ;;
    *) echo "Usage: clean [-n] [-y] [-d]"; exit 0 ;;
  esac
done

exec_cmd() {
  if $DRY; then echo "  [dry] $*"; else echo "  \$ $*"; "$@" || true; fi
}

if ! $DRY && ! $YES; then
  read -rp "Proceed with system cleanup? [y/N] " ans
  [[ "${ans,,}" == y* ]] || exit 0
fi

echo "==> Orphan packages"
orphans=$(pacman -Qtdq 2>/dev/null || true)
[[ -n "$orphans" ]] && exec_cmd sudo pacman -Rns --noconfirm $orphans || echo "  none"

echo "==> Pacman cache (keep 2 versions)"
exec_cmd sudo paccache -rk2

echo "==> Systemd journal (7 days)"
exec_cmd sudo journalctl --vacuum-time=7d

echo "==> User cache and trash"
for dir in "$HOME/.cache" "$HOME/.thumbnails" "$HOME/.local/share/Trash/files" "$HOME/.local/share/Trash/info"; do
  [[ -d "$dir" ]] || continue
  if $DRY; then
    echo "  [dry] clear $dir ($(du -sh "$dir" 2>/dev/null | cut -f1))"
  else
    find "$dir" -mindepth 1 -delete 2>/dev/null || true
    echo "  cleared $dir"
  fi
done

echo "==> Temp files (older than 2 days)"
for tmp in /tmp /var/tmp; do
  if $DRY; then
    echo "  [dry] prune $tmp"
  else
    sudo find "$tmp" -mindepth 1 -mtime +2 -delete 2>/dev/null || true
    echo "  pruned $tmp"
  fi
done

if $DKR && command -v docker >/dev/null 2>&1; then
  echo "==> Docker prune"
  exec_cmd docker system prune -f
fi

echo "Done."
EOF
chmod +x ~/.local/bin/clean
```

Ensure `~/.local/bin` is in your `~/.zshrc` `PATH`:

```bash
grep -q '.local/bin' ~/.zshrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

✅ **Checkpoint:** `clean -n` previews all cleanup targets without errors, and `clean -y` runs cleanly as `krishna`.

<div align="center">

### 🤖 Jarvis is done.

*SN770 for system and hot models. Hynix for data, Docker, and backups. iGPU for desktop, 4070 for AI.*

</div>

---

<a id="license"></a>
