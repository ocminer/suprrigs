# SuprRigs

Fleet dashboard and control point for your [Suprminer](https://github.com/ocminer/suprminer), [keryx-miner-supr](https://github.com/ocminer/keryx-miner-supr) and [ProxiChorizo](https://github.com/ocminer/ProxiChorizo) rigs: one small daemon on one rig of your farm shows all rigs, cards, hashrates, power and temperatures in a web interface, and can start and stop them.

This repository holds the **binary releases**. No release has been published yet; downloads will appear under [Releases](https://github.com/ocminer/suprrigs/releases).

## Rented and remote machines

Rigs in your own network find SuprRigs by themselves. A machine somewhere else, for example a Docker rental on vast.ai
or clore.ai, cannot hear your network, so you tell its miner where your SuprRigs is. It then shows up on your dashboard
like any other rig. Three steps:

### 1. Open one port on your router

Forward **one TCP port** from your Internet router to the machine that runs SuprRigs:

| On the router | Value |
|---|---|
| Protocol | TCP |
| External port | `8421` (or any free port you like) |
| Internal address | the machine that runs SuprRigs |
| Internal port | `8421` |

That is the port the miners report to. **Do not forward the web port 8420**: the dashboard stays inside your network.

You also need the address the outside world reaches you at: your public IP address, or better a dynamic DNS name
(many routers offer one), because the IP address of a home line changes.

### 2. Start the miner with your address

Give the miner the address and port from step 1. With a plain miner that is the option `--suprrigs-host`:

```sh
--suprrigs-host my-home.example.net:8421
```

With our Docker images you set it as an environment variable in the rental's template:

| Miner | Docker image | Setting |
|---|---|---|
| Suprminer | `ocminersupr/suprminer-base` | `EXTRA_ARGS=--suprrigs-host my-home.example.net:8421` |
| keryx-miner-supr | `ocminersupr/keryx-miner-supr` | `KERYX_EXTRA_ARGS=--suprrigs-host my-home.example.net:8421` |
| ProxiChorizo (from 2.1.7) | `ocminersupr/proxichorizo` | `SUPRRIGS_HOST=my-home.example.net:8421` |

Everything else (coin, wallet, worker name) stays as you have it. Example with Docker on any machine:

```sh
docker run -d --gpus all \
  -e COIN=QUANTUS -e USERNAME=YOUR_WALLET_ADDRESS -e WORKER=rental1 \
  -e EXTRA_ARGS="--suprrigs-host my-home.example.net:8421" \
  ocminersupr/suprminer-base:latest
```

### 3. Accept the rig on your dashboard

A rig that connects from outside your network is not shown at once. It appears at the top of the **Rigs** page as
"a rig from outside your network wants to join", with its name, address and **rig identity**. Compare the identity
with the line `rig identity xxxx-xxxx-xxxx-xxxx` in the miner's output (the container log of your rental) and press
**Accept**. From then on it is a rig like the others. **Decline** sends a stranger away.

### Good to know

- **What an open port lets others do:** ask to join, nothing else. Nobody sees your dashboard or your rigs through it,
  and a rig you did not accept is not listed among your rigs, not counted and not stored.
- **The link is encrypted.** A miner you paired for control takes commands only from your SuprRigs, which it knows by its key.
- **Your wallet address is never sent** to SuprRigs.
- **Read-only unless you say otherwise.** To start and stop a rented machine from the dashboard, add
  `--allow-master-control` to the same setting (ProxiChorizo image: `MASTER_CONTROL=1`) and enter the pairing code from the miner's output on the dashboard.
- **A new rental is a new rig.** A container keeps its identity in `/root/.config/suprminer/suprrigs`. When a rental
  ends and you start another one, it has a new identity: accept it again and remove the old entry with **Forget** on
  its rig page. On your own Docker hosts, mount a volume at `/root/.config/suprminer` and the rig stays the same.
- **No port forwarding possible** (mobile line, carrier NAT)? Put SuprRigs and the remote machine into the same VPN
  (WireGuard, Tailscale) and use the VPN address as `--suprrigs-host`. Rigs from VPN and private addresses need no accept.
- **Containers on a machine in your own network** also need `--suprrigs-host` (a container does not hear the network);
  use the SuprRigs machine's local address there.

- Pools: https://www.suprnova.cc
- Support, talk and questions: https://discord.gg/29RHZwvVPN

SuprRigs and Suprminer are powered by and (c) suprnova.cc 2014-2026.
