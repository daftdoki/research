# macOS VMs on Apple Silicon for agents, without subscriptions — Notes

## Goal

Find software that runs **macOS guest** VMs on Apple hardware with no subscription
fee (free or one-time purchase), and judge how well each can be driven by AI agents
(CLI/API lifecycle, SSH/exec, screen + input for computer-use, cloning/snapshots).

## Starting point

- The repo already has `macos-hypervisors-m-series/` (April 2026). It focused on
  **Linux guests**, bridged networking and service mode. It is useful background for
  licensing of Tart, UTM, Parallels, VMware, Anka, but it did not look at macOS guests
  or agent control. This investigation builds on it rather than repeating it.
- Plan: three parallel research subagents (licensing/pricing; agent-drivability
  features; Apple platform constraints), then verify the load-bearing claims myself.

## Work log

### Platform constraints (subagent 3 report, sources listed)

- **2-VM cap.** macOS Tahoe 26 SLA §2B(iii): "up to two (2) additional copies or instances ... within virtual operating system environments on each Apple-branded computer" for (a) software development, (b) testing during development, (c) macOS Server, (d) personal non-commercial use. It forbids "service bureau, time-sharing, terminal sharing, relay service". §3 allows leasing a whole Mac for CI ("Permitted Developer Services") with a minimum 24 h lease and advance notice to Apple. Source: https://www.apple.com/legal/sla/docs/macOSTahoe.pdf
- The kernel enforces the cap. A 3rd running macOS guest fails with VZErrorDomain code 6, VirtualMachineLimitExceeded. Counter: `hv_apple_isa_vm_quota`. Linux guests have no cap (DTS, developer forums thread 845455). The only override is SIP-off plus a dev kernel boot-arg (khronokernel 2023), which is unsupported and outside the EULA. There is also a reported bug where the slot isn't freed after a VM stops; a reboot fixes it (forums 809815).
- **Hardware and versions.** macOS guests need Apple silicon. Keep host >= guest; new-guest-on-old-host is flaky (forums 830118, 819456).
- **Save/restore (macOS 14).** State files are hardware-encrypted per Mac and user, so they can't be moved between Macs (WWDC23 10007).
- **Apple Account in VM (macOS 15+ host and guest, fresh install).** Not available: App Store / Apple Media Services, Find My, iCloud Backup, Wallet (support.apple.com/120468). So App Store apps can't be installed in a VM.
- No nested virtualization for macOS guests (Linux only, M3+). No VZ clipboard API for macOS guests.
- **Networking.** NAT by default. Bridged needs the restricted com.apple.vm.networking entitlement. macOS 26 added vmnet custom networks.
- **Unattended setup.** Through macOS 26, Setup Assistant is clicked through with keystroke scripts (Cirrus Packer `vanilla-tahoe.pkr.hcl` boot_command). **macOS 27 adds `VZMacGuestProvisioningOptions`** (user, password, auto-login, enablesRemoteLogin) for first boot. It needs a 27 host and a 27 guest (WWDC26 session 224, eclecticlight 2026-06-12). Tools must adopt it.
- **Disk.** APFS clonefile gives near-instant copy-on-write clones. macOS 27 DiskImageKit adds overlay images on a shared base.
- **Dead end:** ADE/MDM auto-enrollment of VZ VMs. There's no public serial-number control, so it can't be done.

### Licensing (subagent 1 report + my own verification)

- **Surprise: Tart now lives at `openai/tart`.** Cirrus Labs announced on 2026-04-07 that it is joining OpenAI. The announcement says it stopped charging license fees (cirruslabs.org). I verified the move myself: `gh api repos/cirruslabs/tart` resolves to `openai/tart`. LICENSE is FSL-1.1-ALv2, "Copyright 2022-2026 OpenAI". The Permitted Purpose is anything except a Competing Use (a commercial product that substitutes for Tart). An irrevocable Apache-2.0 grant takes effect on each version's 2nd anniversary (LICENSE lines 87-93). Latest release is 2.42.0 (2026-11-17). The older repo report (`macos-hypervisors-m-series`, April) said "Fair Source → OSS in 2026", which matches.
- **Lume (trycua/cua):** MIT, verified via `gh api repos/trycua/cua`. lume 0.9.0, 2026-11-24.
- **UTM:** Apache-2.0. Free on GitHub or $9.99 on the Mac App Store, same app. v5.0.9 (Nov 2026).
- **VirtualBuddy:** BSD-2, 2.2.1 (2026-10). **macosvm:** GPL. **vfkit:** Apache-2.0 (`--bootloader macos`). **Code-Hex/vz:** MIT Go library.
- **Viable/Vimy (eclecticlight):** closed-source freeware. **Orka Desktop:** free, but no release since 2025-10. **Anka Develop:** free, one VM, laptops only. Anka Build/Flow and MacStadium Orka are subscriptions, so they're excluded.
- **Parallels Desktop:** only Standard is sold one-time (press: $219.99). Standard caps VMs at 4 vCPU / 8 GB. The CLI is listed under Pro/Business only, and those are subscription-only, so Parallels is weak for agent automation without a subscription.
- **VMware Fusion:** free, but macOS guests are Intel-host only (25H2 notes), so it's out.
- Small paid one-time App Store apps (VirtualProg $22.99, VMTek $29.99 IAP, etc.) are unverified. All are GUI wrappers of VZ with nothing for agents. Not pursued.

### Agent-drivability (subagent 2 report + spot checks)

- **Lume:** offline unattended install (`lume create NAME --ipsw ... --unattended tahoe`). It writes the user, SSH and autologin into the Data volume and doesn't click through Setup Assistant. Has a `lume serve` HTTP API on :7777 (`/lume/vms`) and an MCP server (lifecycle + `exec` over SSH). A VNC server runs on every VM. **Spot-checked:** `libs/lume/README.md` shows `--unattended tahoe`; `docs/.../http-api.mdx` is titled "HTTP API and MCP tools" and uses localhost:7777; the source tree has `Unattended/`, `VNC/`, `Server/`, `Clipboard/`, `Telemetry/` dirs.
  - Telemetry is **on by default** (PostHog). Turn it off with `lume config telemetry disable` (README).
  - Screenshot/click/type: use the `cua` SDK with the `cua-spacesd` in-guest daemon (image `ghcr.io/trycua/macos:26`), or `cua mcp --sandbox NAME`. cua-spacesd is FSL-1.1-MIT. cua's older `cua-computer` / `cua-computer-server` / `cua-agent` were deprecated 2026-10-18, so older blog posts and tutorials are stale.
  - The Sequoia unattended preset can stall (issue #2155). The Tahoe preset is verified.
- **Tart:** the most mature CLI. clone is APFS CoW. `tart exec` via tart-guest-agent works without SSH (verified Exec.swift abstract "Execute a command in a running VM"). `--vnc` / `--vnc-experimental`. OCI images `ghcr.io/cirruslabs/macos-{golden-gate,tahoe,sequoia,sonoma}-{vanilla,base,xcode}` with admin/admin. Packer templates exist for golden-gate (macOS 27) through monterey (verified listing). Orchard REST/OpenAPI has `/vms/{name}/exec`, port-forward, events. No first-party MCP and no screenshot command; use a generic VNC MCP (hrrrsn/mcp-vnc) or `tart exec vm screencapture`.
- **UTM:** `utmctl` lifecycle + AppleScript. Input injection and exec are QEMU-backend only, so they don't work for macOS guests. On macOS 27 host+guest, `utmctl start --provision-*` creates the user and turns on SSH.
- **VirtualBuddy:** `vbctl` is off by default and can't create, clone or delete. Good for a human, weak for agents.
- **Parallels Standard (one-time):** has no CLI; `prlctl` needs Pro (subscription). Out.
- **Anka Develop (free):** the best GUI primitives (`anka view --screenshot --click`), but 1 VM and laptops only. Its paid tiers are subscription.
- **macosvm, vfkit, Code-Hex/vz:** building blocks if you want to write your own. Setup Assistant is manual.
- Generic VNC MCP servers: hrrrsn/mcp-vnc (npm, 62★). regulad/vnc-mcp lacks ARD auth, so it won't work with Tart's `--vnc` (Screen Sharing) mode. Not tested by me.

### Dead ends / not verified

- Parallels dollar prices are from press only. Whether `prlctl exec` works on macOS-on-AS guests is unknown; moot anyway, since it needs Pro.
- I did not run anything. The repo's research rules say to stay portable, and the 2-VM cap and hardware make hands-on tests non-reproducible from Linux/cloud anyway.
