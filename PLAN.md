# OpenClaw (AI assistant) on Azure VM - Practical Plan

This plan is based on OpenClaw's current docs and recommended flows (installer,
`openclaw onboard`, Linux gateway, SSH tunnel/Tailscale, and security audit).

Budget target: **CAD $100/month**

---

## 1) Direct answers to your questions

- **Can OpenClaw run on Azure VM?** Yes.
- **Do I need to remote to it?** Yes, at least via **SSH** for setup/ops.
- **Can it be Ubuntu Server?** Yes, and this is recommended.
- **Do I need a desktop GUI on the VM?** No. For normal operation, use SSH + browser
  on your local machine via tunnel or Tailscale.

---

## 2) Recommended VM type for your budget

Use a small general-purpose Linux VM. OpenClaw gateway is lightweight compared to GPU workloads.

### Recommended baseline

- **Size:** `Standard_B2s` (2 vCPU, 4 GB RAM)
- **OS:** Ubuntu Server 22.04 LTS (or 24.04 LTS)
- **Disk:** 64 GB Standard SSD
- **Runtime:** Node (recommended by OpenClaw docs; Bun not recommended for gateway)

### Budget fit (rough CAD/month, region-dependent)

- `B1ms` (1 vCPU, 2 GB): ~CAD 30-55 total, can be tight
- `B2s` (2 vCPU, 4 GB): ~CAD 55-90 total, best balance
- `D2s_v5` class: often near/over CAD 100 after disk/network

Use Azure Pricing Calculator before purchase. Keep some headroom for bandwidth and snapshots.

---

## 3) Deployment model to use

## Model A (recommended): Ubuntu Server + native OpenClaw install

Why:

- Matches OpenClaw quickstart docs
- Simplest path (`install.sh` + onboarding wizard)
- Lowest maintenance overhead

## Model B (optional): Docker on Ubuntu Server

Why:

- Better isolation and reproducibility
- Matches OpenClaw Hetzner/GCP VPS docs

Tradeoff:

- More moving parts (Docker compose, image rebuilds, volume ownership)

For your first deployment on Azure and CAD 100 budget, **Model A first**.

---

## 4) Azure provisioning steps

1. Create resource group in a nearby region (for Canada, usually `canadacentral`).
2. Create VM (`B2s`, Ubuntu Server, 64 GB SSD, SSH key auth).
3. NSG inbound rules:
   - Allow `22/tcp` from **your public IP only**
   - Deny everything else inbound
4. Enable Azure budget alerts:
   - Warning: CAD 80
   - Hard alert: CAD 100
5. Optional: auto-shutdown schedule if not 24/7.

Example CLI:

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

## 5) Harden the VM first

SSH in:

```bash
ssh azureuser@<VM_PUBLIC_IP>
```

Base hardening:

```bash
sudo apt update && sudo apt -y upgrade
sudo apt install -y ufw fail2ban unattended-upgrades ca-certificates curl git

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <YOUR_PUBLIC_IP> to any port 22 proto tcp
sudo ufw enable
```

SSH hardening:

```bash
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

---

## 6) Install OpenClaw on the VM (native, recommended)

OpenClaw docs recommend installer script + onboarding wizard.

Install:

```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --no-onboard
```

Run onboarding wizard:

```bash
openclaw onboard --install-daemon
```

Recommended onboarding choices:

- Mode: `local`
- Gateway bind: `loopback`
- Gateway auth: `token` (keep enabled even on loopback)
- Port: `18789`
- Tailscale: `off` initially (you can add later)

For scripted setup (optional):

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice apiKey \
  --anthropic-api-key "$ANTHROPIC_API_KEY" \
  --gateway-port 18789 \
  --gateway-bind loopback \
  --install-daemon \
  --daemon-runtime node
```

Make Linux service survive logout:

```bash
sudo loginctl enable-linger "$USER"
```

---

## 7) How to use it remotely (no GUI needed on VM)

You do not need RDP/XFCE for normal use.

From your laptop:

```bash
ssh -N -L 18789:127.0.0.1:18789 azureuser@<VM_PUBLIC_IP>
```

Then open locally:

- `http://127.0.0.1:18789/`

If prompted:

- Get token on VM: `openclaw config get gateway.auth.token`
- Paste token into Control UI

If pairing is required:

```bash
openclaw devices list
openclaw devices approve <requestId>
```

---

## 8) Safe-use baseline for OpenClaw

Apply these from day 1:

1. Keep gateway private:
   - `gateway.bind: "loopback"`
   - Use SSH tunnel or Tailscale Serve (not public direct bind)
2. Keep gateway auth on:
   - `gateway.auth.mode: "token"` (or password)
3. Lock down who can message the bot:
   - DM policy `pairing` or strict allowlists
   - Never run broad-open DM/group settings unless intentional
4. In groups, require mention:
   - `groups: { "*": { requireMention: true } }`
5. Start conservative with automations:
   - Set heartbeat to off first: `agents.defaults.heartbeat.every: "0m"`
6. Run security checks regularly:
   - `openclaw security audit --deep`
   - `openclaw security audit --fix`
7. Reduce tool blast radius:
   - Enable sandboxing for non-main/all sessions as needed
   - Deny risky tools for shared/public inboxes (`exec`, `browser`, etc.)
8. Protect local state on disk:
   - `~/.openclaw` should be private (`700` dir, `600` sensitive files)
9. Treat plugins as trusted code only:
   - install from trusted sources, pin versions where possible

Safe starter config example:

```json5
{
  gateway: {
    mode: "local",
    bind: "loopback",
    port: 18789,
    auth: { mode: "token", token: "replace-with-long-random-token" },
  },
  channels: {
    whatsapp: {
      dmPolicy: "pairing",
      groups: { "*": { requireMention: true } },
    },
  },
  agents: {
    defaults: {
      heartbeat: { every: "0m" },
    },
  },
}
```

---

## 9) Operations checklist (weekly/monthly)

Weekly:

```bash
openclaw gateway status
openclaw health
openclaw status --deep
openclaw security audit --deep
```

Monthly updates:

```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --no-onboard
openclaw doctor
openclaw gateway restart
openclaw health
```

Back up:

- `~/.openclaw/openclaw.json`
- `~/.openclaw/credentials/`
- `~/.openclaw/agents/`
- `~/.openclaw/workspace/`

---

## 10) Final recommendation

For your **CAD 100/month** cap:

- Deploy **Ubuntu Server + B2s + 64 GB SSD**
- Use **SSH only** (no remote desktop)
- Run OpenClaw with **loopback + token auth**
- Access dashboard through **SSH tunnel** from your laptop
- Run `openclaw security audit --deep` on a schedule

This is the best cost/safety balance for a personal always-on OpenClaw gateway on Azure.
