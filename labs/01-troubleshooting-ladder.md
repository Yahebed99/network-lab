# Lab 1: Network Troubleshooting Ladder

**Goal:** Diagnose a "no internet" problem step by step, from closest to farthest.
**Exam topics:** troubleshooting methodology, command-line tools, DHCP, DNS (Network+ domain 5)

## The ladder
| Step | Command | What it tests | If it fails, the problem is... |
|---|---|---|---|
| 1 | `ipconfig` | Does the computer have an IP? | No IP or 169.254.x.x = DHCP not answering |
| 2 | `ping 127.0.0.1` | Is the computer's own networking working? | Inside the computer |
| 3 | `ping <default gateway>` | Can I reach my router? | Cable, Wi-Fi, or switch (Layers 1-2) |
| 4 | `ping 8.8.8.8` | Can I reach the internet by IP? | Router or internet provider |
| 5 | `ping google.com` | Can I reach the internet by name? | DNS |
| 6 | `tracert -d 8.8.8.8` | Which routers does my traffic pass through? | Last hop that answers = where traffic stops |

## What I learned
- The **first step that fails** shows where the problem is; every step that passed is ruled out.
- `127.0.0.1` is the **loopback** address and never leaves the computer.
- **Hop 1** in tracert is always the default gateway (router), not my own computer.
- `ping google.com` returned an **IPv6** address, so my network supports IPv6.
- At every router hop, the **destination MAC changes** while the **destination IP stays the same**.

## Real troubleshooting I did
- Pinged a Proxmox-hosted VM and got **"Destination host unreachable"**: no device answered at that IP because the VM was offline. Once it was back online, ping succeeded.
