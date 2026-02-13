# OpenClaw on Azure VM Plan (Budget: CAD $100/month)

## 1) Quick answers

- **Can this work on Azure VM?** Yes.
- **Do you need to remote into it?** Yes, at least by **SSH** for setup and maintenance.
- **Can it be Ubuntu Server?** Yes. **Ubuntu Server 22.04 LTS** is a good default.
- **Do you need a GPU VM?** Usually no for build/testing; maybe yes only if you want smoother remote gameplay visuals.

---

## 2) Budget-fit VM recommendation

Your budget is **CAD $100/month** total, so use a low-cost general-purpose VM and control uptime.

### Recommended baseline (best fit)

- **VM size:** `Standard_B2s` (2 vCPU, 4 GB RAM)
- **OS:** Ubuntu Server 22.04 LTS
- **Disk:** 64 GB Standard SSD
- **Use case fit:** Build/install/test, light runtime, remote admin via SSH

### Why this baseline

- Keeps monthly cost under control
- Enough for compiling and running a lightweight app/game stack
- Easy to secure and maintain

### Cost guidance (rough, region-dependent)

Always verify in Azure Pricing Calculator, but rough monthly totals:

- **B2s + 64 GB SSD + modest bandwidth:** often around **CAD $55-$90/month**
- **D-series (more RAM/CPU):** may push close to or above **CAD $100/month**
- **GPU VMs (NV-series):** usually **well above** CAD $100/month if left running

---

## 3) Architecture choice

## Option A (recommended): Ubuntu Server + SSH only

Use this if the VM is mainly for install/build/testing and not interactive gaming.

- Lowest cost
- Strongest security posture
- Easiest to maintain

## Option B: Ubuntu Server + lightweight remote desktop

Use this only if you must see the game UI on the VM.

- Add XFCE + xRDP
- Open TCP 3389 only to your IP
- Higher resource usage and more attack surface

If you only need to play, consider running OpenClaw locally and using Azure only for build/automation.

---

## 4) Provisioning steps (Azure)

1. Create resource group (single region near you).
2. Create VM with:
   - Ubuntu Server 22.04 LTS
   - `Standard_B2s`
   - SSH key authentication (no password)
   - Standard public IP
   - 64 GB Standard SSD
3. In NSG:
   - Allow **22/tcp** from **your public IP only**
   - Deny broad inbound rules
4. Set VM auto-shutdown schedule (for cost control).

Example Azure CLI (adjust names/region):

```bash
az group create --name rg-openclaw --location canadacentral

az vm create \
  --resource-group rg-openclaw \
  --name vm-openclaw \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --authentication-type ssh \
  --ssh-key-values ~/.ssh/id_ed25519.pub \
  --os-disk-size-gb 64 \
  --public-ip-sku Standard
```

---

## 5) Initial hardening (do this before installing app)

SSH in:

```bash
ssh azureuser@<VM_PUBLIC_IP>
```

Update and harden:

```bash
sudo apt update && sudo apt -y upgrade
sudo apt install -y ufw fail2ban unattended-upgrades
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <YOUR_PUBLIC_IP> to any port 22 proto tcp
sudo ufw enable
```

SSH daemon safety:

```bash
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

---

## 6) Install OpenClaw (source build plan)

> Note: exact package list/binary name can vary by OpenClaw repo branch. Follow repo README if it differs.

Install build dependencies:

```bash
sudo apt install -y \
  git build-essential cmake ninja-build pkg-config \
  libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev \
  libopenal-dev zlib1g-dev
```

Clone and build:

```bash
git clone <OPENCLAW_REPO_URL>
cd <OPENCLAW_REPO_DIR>
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
```

Run binary (name/path depends on project output):

```bash
./build/<openclaw-binary>
```

If OpenClaw requires original game assets/data files, copy only legally owned files to the VM.

---

## 7) Optional: remote desktop (only if needed)

```bash
sudo apt install -y xfce4 xrdp
sudo adduser xrdp ssl-cert
sudo systemctl enable xrdp --now
```

Then allow RDP only from your IP:

```bash
sudo ufw allow from <YOUR_PUBLIC_IP> to any port 3389 proto tcp
```

Security note: RDP increases exposure. Keep it IP-restricted and disable when not needed.

---

## 8) Safe-use recommendations

## Security

- Use SSH keys only; disable password auth.
- Restrict inbound ports to your IP (22, and 3389 only if required).
- Keep OS patched (`unattended-upgrades` + periodic manual updates).
- Use non-root user with sudo.
- Keep secrets out of repo; use env vars or Azure Key Vault if needed.
- Enable Microsoft Defender for Cloud basic recommendations if available.

## Cost control

- Create an Azure Budget alert at **CAD $80** (warning) and **CAD $100** (hard alert).
- Enable auto-shutdown daily when idle.
- Stop/deallocate VM when not used.
- Avoid GPU SKUs unless temporarily required.

## Reliability

- Snapshot disk before major upgrades.
- Keep install steps scripted in a shell script for reproducibility.
- Document OpenClaw version/commit used.

## Legal/safety

- Use only legally obtained game assets/data.
- Do not redistribute proprietary game files.

---

## 9) Recommended final setup for your budget

For CAD $100/month, start with:

- Ubuntu Server 22.04 LTS
- `Standard_B2s`
- 64 GB Standard SSD
- SSH-only administration
- Auto-shutdown enabled
- Budget alerts configured

Upgrade only if you observe real CPU/RAM pressure during build/runtime.
