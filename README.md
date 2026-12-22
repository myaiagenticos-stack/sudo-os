# SUDO OS

> The agent has sudo. Everywhere.

Agent-native Linux based on Debian 13 (signed 6.12 LTS kernel), GNOME premium black-glass desktop, built so an AI agent can control the whole system through a capability broker, MCP server and local API — while a human can use it normally like any desktop OS.

## Status (honest)

- **Product progress: ~80/100**
- QEMU proof: ISO boots, 0 failed systemd units, API health 401 without token / 200 with owner token, premium ecosystem apps render with real data.
- **Dell live proof pending** — real-hardware USB boot test is the next gate. Not yet proven on physical hardware.
- Benchmark capability coverage: 20/40 cells (50%) — gaps published, not hidden.

## Download

Release **v0.1.0**: `sudo-os-0.1.0-amd64.iso` (1.1 GB)

SHA-256:
```
d1cb3599f6c17a745c0b48e1fa362c91d1fb71505bb0623d09106e53d13553eb  sudo-os-0.1.0-amd64.iso
```

Verify: `sha256sum sudo-os-0.1.0-amd64.iso`

## Write to USB (Linux)

⚠️ This erases the target USB drive. Double-check the device name with `lsblk` first.

```bash
lsblk                      # find your USB, e.g. /dev/sdX
sudo dd if=sudo-os-0.1.0-amd64.iso of=/dev/sdX bs=4M status=progress oflag=sync
sync
```

Or use balenaEtcher / GNOME Disks (Restore Disk Image) and select the ISO.

Then boot from USB (UEFI, Secure Boot supported via Debian signed shim). Try the live session first before installing.

## What's inside

- Capability broker + polkit helper (no sudoers), agentd, shell-bridge, inputd
- MCP server + local API `http://127.0.0.1:7077` (bearer token)
- Grim voice agent built in as a system part
- 10 premium black-glass ecosystem apps (Command Center, Files, Monitor, Dev Studio, Network, Software, Hardware, Security, Offensive, Setup)
- SUDO Remote (phone control on same network), lock screen wallpapers, 12 wallpapers, 5 layouts, SUDO icon theme
- Setup Center: select software/pentest tools, installs one-by-one after first boot + network

## License

MIT — credit required for reupload/modification. GPL components remain under their own licenses.

Built by MirzaCyberHub — Offensive Security Researcher | Linux Systems Engineer | AI Agent Architect
