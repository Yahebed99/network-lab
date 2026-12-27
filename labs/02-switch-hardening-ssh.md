# Lab 2: Switch Hardening and Secure Remote Access (SSH)

**Device:** Extreme Networks X440-G2-12p-10GE4 (ExtremeXOS)
**Tools:** USB-to-RJ45 console cable, PuTTY, Cat5e patch cable, Windows Command Prompt
**Network+ (N10-009) topics:** device hardening, out-of-band vs. in-band management, SSH vs. Telnet, HTTP vs. HTTPS, static vs. DHCP addressing, CIDR notation, ICMP/ping

> Private details (passwords, public IP, serial numbers, firmware version) are left out on purpose. The management IP is shown as `<MGMT-IP>`.

---

## Goal

Take a used enterprise switch from default settings to a hardened state that can be managed securely over the network with SSH.

## Network layout

```
Laptop --(USB console cable)----------------> Switch CONSOLE port   (out-of-band, serial, no IP)
Laptop --(home network)--> Netgear switch --(Cat5e)--> Switch MGMT port   (in-band, SSH on TCP 22)
```

The **MGMT port** is a dedicated management port. It belongs to the **Mgmt VLAN** and its own virtual router (**VR-Mgmt**), separate from the 12 data ports. It handles traffic to the switch itself, not traffic for other devices.

---

## Part 1: Console access (out-of-band management)

PuTTY settings: **Serial**, COM port of the console cable, **9600** baud, 8 data bits, no parity, 1 stop bit, **flow control: None**.

Ran the first-boot setup wizard: disabled Telnet, left SNMPv1/v2c off, and saved the configuration.

**Why console first:** it works even when the switch has no IP address or the network is broken. It's the safety net for every later step.

## Part 2: Security audit

```
show management
```

| Service | Port | Before | Risk |
|---|---|---|---|
| Telnet | TCP 23 | Disabled | Plain text logins |
| SSH | TCP 22 | Disabled (key invalid) | No secure remote access |
| Web (HTTP) | TCP 80 | **Enabled** | Plain text web logins |
| SNMP | UDP 161 | Disabled | — |

Two gaps found: SSH was off, and unencrypted web management was on.

## Part 3: Set a strong admin password

```
configure account admin
```

- Prompts for the current password (blank by default), then the new one twice.
- **Lesson learned:** `?` can't be used in a password on this switch, because `?` is the CLI help key.
- **Tested before saving:** logged out and back in with the new password while it was only in the **running config**. If it had failed, a reboot would have loaded the old **saved config**.

```
save configuration
```

## Part 4: Turn off unencrypted web access

```
disable web http
```

Stops the switch from listening on TCP port 80. Fewer services listening means a smaller **attack surface**.

## Part 5: Generate the SSH key and enable SSH

```
configure ssh2 key
enable ssh2
```

- `configure ssh2 key` creates the switch's host key, which SSH needs to encrypt sessions. (Answer `y` to the warning; it took under a minute.)
- `enable ssh2` turns on the SSH service on TCP port 22.

## Part 6: Give the management port a static IP

```
disable dhcp vlan Mgmt
configure vlan Mgmt ipaddress <MGMT-IP>/24
```

- **Problem:** the first attempt failed with `Error: DHCP/BOOTP is enabled on the VLAN`. The Mgmt VLAN was set to get an address automatically.
- **Fix:** turned off the DHCP client on the Mgmt VLAN, then set the address.
- **Why static:** a switch's management address shouldn't change. ExtremeXOS also doesn't keep a DHCP-assigned address through a power cycle.
- Before choosing the address, pinged it from the laptop to make sure no other device was using it.

## Part 7: Verify

From the switch (the Mgmt port uses its own virtual router, so the VR must be named):

```
ping vr VR-Mgmt <gateway-IP>
```

From the laptop:

```
ping <MGMT-IP>
```

Both replied. Then confirmed the services:

```
show management
```

| Service | Before | After |
|---|---|---|
| Telnet (23) | Disabled | Disabled |
| SSH (22) | Disabled (key invalid) | **Enabled (key valid)** |
| Web HTTP (80) | Enabled | **Disabled** |

## Part 8: Connect with SSH

PuTTY → **SSH** → host `<MGMT-IP>`, port 22 → accepted the host key on first connect → logged in as admin.

```
save configuration
```

The `*` before the prompt disappeared, confirming the running config and saved config match.

---

## Troubleshooting notes

| Symptom | Cause | Fix |
|---|---|---|
| `Invalid '?' character in password` | `?` is the help key | Chose a password without `?` |
| `Invalid input detected at '^' marker` | Typo (`managment`, `ipadress`) | The `^` points to the mistake; retype |
| `DHCP/BOOTP is enabled on the VLAN` | Mgmt VLAN set to DHCP client | `disable dhcp vlan Mgmt` |
| `Configuration session timed out!` | CLI idle timeout (20 min) | Log back in; this is a security feature |

## Key takeaways

- **`*` before the prompt** = unsaved changes. `save configuration` clears it.
- **Running config** = what the switch uses now. **Saved config** = what loads at boot. Test changes before saving.
- **SSH (22)** encrypts the session. **Telnet (23)** and **HTTP (80)** send logins in plain text, so disable them.
- **Out-of-band** (console) works without the network; **in-band** (SSH) needs a working network and IP.
- **Defense in depth:** strong password + only secure services + dedicated management port.

## Next

- Protect the management address with a DHCP reservation or exclusion on the router
- VLANs and a trunk to the second switch
- SNMPv3 and Syslog monitoring
