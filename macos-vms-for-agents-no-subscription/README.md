# macOS Virtual Machines for AI Agents on Apple Silicon, Without Subscriptions

<!-- AI-GENERATED-NOTE -->
> [!NOTE]
> This is an AI-generated research report. All text and code in this report was created by an LLM (Large Language Model). For more information on how these reports are created, see the [main research repository](https://github.com/daftdoki/research).
<!-- /AI-GENERATED-NOTE -->

## Question / Goal

Which software can run **macOS guest** virtual machines on Apple hardware without a subscription fee? Free is best, a one-time payment is acceptable, and subscriptions are ruled out. The VMs also have to be ones that AI agents can create and drive. That means two things:

- **Lifecycle:** create, clone, start, stop and delete VMs from a CLI or an API.
- **In-guest control:** a shell, plus screen and mouse/keyboard access for "computer-use" style GUI work.

See the [Original Prompt](#original-prompt).

This builds on the earlier [`macos-hypervisors-m-series`](../macos-hypervisors-m-series/README.md) report, which covered **Linux** guests.

## Answer / Summary

**Use Lume (MIT, free) or Tart (FSL→Apache, free).** Both run on Apple's Virtualization.framework, cost nothing, and were built for automation. No paid tool is better for this job without a subscription.

| If you want… | Pick |
|---|---|
| The quickest path to agents driving a macOS desktop | **Lume + the cua SDK**: [trycua/cua](https://github.com/trycua/cua) |
| The most mature CLI and images, scripting with `tart exec`, scaling across several Macs | **Tart (+ Orchard)**: [openai/tart](https://github.com/openai/tart) |
| A GUI for a human, with some scripting | **UTM** (free, or $9.99 on the App Store as a donation) |

Why these two:

- **Lume** has the most agent features built in:
  - a fully **unattended** install from an IPSW, with no clicking through Setup Assistant;
  - a local **HTTP API** on port 7777;
  - a built-in **MCP server**;
  - a **VNC server on every VM**.
  
  Add the `cua` SDK and its in-guest daemon, and an agent also gets `screenshot()`, `click()` and `type()`.
- **Tart** has the most mature CLI. It has instant copy-on-write clones, ready-made OCI images with SSH already on, and `tart exec`, which runs commands in the guest with no SSH. Orchard adds a REST API for running VMs across several Macs. Tart has no first-party MCP or screenshot tool, so pair it with a generic VNC MCP server.

Licensing changed in 2026:

- **Tart is free for everyone.** Cirrus Labs joined OpenAI in April 2026 and dropped its paid org tier. The repository is now `openai/tart`, under the Functional Source License (FSL-1.1-ALv2). Any use is allowed except a competing commercial product, and each release becomes Apache-2.0 after two years.
- **Parallels is out.** Its only one-time edition, Standard, has no command-line interface. `prlctl` comes only with Pro and Business, which are subscription-only.
- **VMware Fusion is out.** It is free, but cannot run macOS guests on Apple Silicon.

**The hard ceiling is Apple's, not the software's.** The macOS licence allows **two macOS VMs running at once per Mac**, and the kernel enforces that limit for every tool. Permitted uses are development, testing and personal non-commercial use. To run more agent VMs at once, add more Macs.

For additional and more detailed information see the [research notes](notes.md).

## Methodology

This was desk research only. Nothing was installed, in keeping with the repo's portability rule; the 2-VM limit and the Apple-hardware requirement also mean a Linux or cloud host couldn't reproduce hands-on tests. Three parallel research passes covered:

1. **Licensing and pricing:** vendor pricing pages, plus LICENSE files and latest releases read through `gh api repos/OWNER/REPO/...`.
2. **Agent interfaces:** READMEs, docs folders and command source files of each tool.
3. **Apple platform constraints:** the macOS Tahoe 26 software licence agreement, Virtualization.framework docs, WWDC23/WWDC26 sessions, Apple developer forums and Eclectic Light.

I then re-checked the load-bearing claims directly:

```bash
gh api repos/cirruslabs/tart --jq .full_name           # -> openai/tart (repo moved)
gh api repos/openai/tart/contents/LICENSE ...          # FSL-1.1-ALv2, "Copyright 2022-2026 OpenAI",
                                                       #   Apache-2.0 grant on 2nd anniversary
gh api repos/trycua/cua --jq .license.spdx_id          # MIT
gh api repos/trycua/cua/contents/libs/lume/README.md   # `--unattended tahoe`, telemetry on by default
gh api repos/cirruslabs/macos-image-templates/contents/templates   # vanilla-golden-gate … vanilla-monterey
```

## Results

### Licence and cost (checked 2026-12-03)

| Tool | Licence | Cost | macOS guests on Apple Silicon | Latest release |
|---|---|---|---|---|
| **Lume / Lumier** (trycua/cua) | MIT | Free | ✓ | lume 0.9.0, 2026-11-24 |
| **Tart / Orchard / softnet** | FSL-1.1-ALv2 (becomes Apache-2.0 after 2 years) | Free (no more paid tiers) | ✓ | Tart 2.42.0, 2026-11-17 |
| **UTM** | Apache-2.0 | Free, or $9.99 on the Mac App Store | ✓ (Apple Virtualization backend) | 5.0.9, Nov 2026 |
| **VirtualBuddy** | BSD-2 | Free | ✓ | 2.2.1, Oct 2026 |
| **macosvm** | GPL | Free | ✓ | 0.2-3, Jun 2026 |
| **vfkit** / **Code-Hex/vz** | Apache-2.0 / MIT | Free (building blocks) | ✓ | 2026 |
| **Viable / Vimy** (Eclectic Light) | Closed freeware | Free | ✓ | Nov 2026 |
| **Orka Desktop** (MacStadium) | Proprietary freeware | Free | ✓ | 3.1.0, Oct 2025 (quiet) |
| **Anka Develop** | Proprietary | Free, 1 VM at a time, laptops only | ✓ | active |
| **Parallels Desktop Standard** | Proprietary | **One-time**, about $220 (press figure) | ✓, max 4 vCPU / 8 GB, **no CLI** | PD 26 |
| Parallels Pro/Business | Proprietary | ✗ subscription only | ✓ | — |
| Anka Build/Flow, MacStadium Orka | Proprietary | ✗ subscription | ✓ | — |
| VMware Fusion | Proprietary | Free | ✗ macOS guests on Intel Macs only | 25H2 |

### What an agent can do with each tool

| Tool | Create / lifecycle | Clones | Shell in guest | Screen and input | Ready images | MCP / agent SDK |
|---|---|---|---|---|---|---|
| **Lume** | CLI + HTTP API (`lume serve`, `:7777/lume/vms`); **unattended install from IPSW** | `clonefile`, instant | `lume ssh vm 'cmd'`, MCP `exec` | VNC server on every run; `--display none` for headless; screenshot, click and type through the cua SDK + `cua-spacesd` image | `ghcr.io/trycua/macos-tahoe-vanilla`, `ghcr.io/trycua/macos:26` | **Built-in MCP** (lifecycle + exec); `cua mcp` adds GUI tools |
| **Tart** | CLI (`clone/run/stop/suspend/delete/set/ip/pull/push/exec`); Orchard REST (OpenAPI) | APFS copy-on-write, instant | **`tart exec`** through the guest agent (no SSH); SSH admin/admin | `--vnc` (Screen Sharing) or `--vnc-experimental` (Apple's VZ VNC server); no screenshot command | `ghcr.io/cirruslabs/macos-{golden-gate,tahoe,sequoia,sonoma}-{vanilla,base,xcode}` | None first-party; use a VNC MCP such as `hrrrsn/mcp-vnc` |
| **UTM** | `utmctl` + AppleScript; `--provision-*` creates the first user on macOS 27 | clone | SSH only (`utmctl exec` needs the QEMU backend) | Input scripting is QEMU-only; none for macOS guests | none | none |
| **VirtualBuddy** | `vbctl` (opt-in): start, stop, save; **no create, clone or delete** | GUI duplicate | SSH | none | none | none |
| **Anka Develop** | `anka create/clone/run` | linked clones | `anka run` (no SSH) | `anka view --screenshot --click` | automated setup | none; **1 VM only** |
| **Parallels Standard** | GUI only (`prlctl` needs Pro) | — | SSH | — | — | — |
| **macosvm / vfkit** | CLI + JSON config; Setup Assistant done by hand | `cp -c` by hand | SSH | enable Screen Sharing in the guest | none | none |

### Apple platform constraints that apply to every tool

| Constraint | Detail | Source |
|---|---|---|
| **2 concurrent macOS VMs per Mac** | Licence §2B(iii): "up to two (2) additional copies or instances … within virtual operating system environments", for development, testing, macOS Server or personal non-commercial use. It bans "service bureau, time-sharing … relay service". The kernel enforces it: a third VM fails with `VZErrorDomain` code 6. Linux guests are uncapped. | [macOS Tahoe SLA](https://www.apple.com/legal/sla/docs/macOSTahoe.pdf), [Eclectic Light](https://eclecticlight.co/2022/08/04/virtualisation-on-apple-silicon-macs-8-how-apple-limits-vms/), [forum 845455](https://developer.apple.com/forums/thread/845455) |
| Renting Macs to others | Allowed only as a whole-Mac lease for CI: at least 24 hours, sole use, and Apple notified in advance (licence §3) | SLA |
| Host version ≥ guest version | A newer guest on an older host often fails to install | [forum 830118](https://developer.apple.com/forums/thread/830118) |
| No App Store in VMs | Apple Account sign-in works (macOS 15+), but Apple Media Services, Find My, iCloud Backup and Wallet are unavailable | [Apple support 120468](https://support.apple.com/en-gb/120468) |
| Setup Assistant | Through macOS 26, scripts click through it over VNC (Tart's Packer `boot_command`) or skip it (Lume `--unattended`). **macOS 27 adds `VZMacGuestProvisioningOptions`** (user, password, auto-login, SSH) when both host and guest run 27 | [WWDC26 224](https://developer.apple.com/videos/play/wwdc2026/224/), [Eclectic Light](https://eclecticlight.co/2026/06/12/macos-virtualisation-is-leaping-forward-in-golden-gate/) |
| Saved state is tied to one Mac | VM save files are hardware-encrypted, so they can't be moved between Macs | [WWDC23 10007](https://developer.apple.com/videos/play/wwdc2023/10007/) |
| Networking | NAT by default; bridged networking needs Apple's restricted `com.apple.vm.networking` entitlement (Tart has it) | [VZBridgedNetworkDeviceAttachment](https://developer.apple.com/documentation/virtualization/vzbridgednetworkdeviceattachment) |
| No nested virtualisation for macOS guests | Nested virtualisation is for Linux guests only (M3+, macOS 15+) | [forum 827663](https://developer.apple.com/forums/thread/827663) |

### Quick-start sketches (from the vendors' docs; not run here)

Lume + MCP for an agent (Claude Code, Codex, etc.):

```bash
/bin/bash -c "$(curl -fsSL https://cua.ai/lume/install.sh)"   # per the Lume quickstart; read it first
lume config telemetry disable              # telemetry is on by default
lume pull macos-tahoe-vanilla:latest       # or: lume create mac1 --ipsw latest --unattended tahoe
lume run macos-tahoe-vanilla:latest --display none   # headless, VNC still available
lume serve --mcp                           # stdio MCP server: list/create/clone/run/stop/exec
```

For screenshot, click and type, use the `cua` SDK with a `ghcr.io/trycua/macos:26` image, which includes `cua-spacesd`. The SDK is deliberately loop-free, so your agent harness drives it.

Tart with a generic VNC MCP:

```bash
brew install openai/tools/tart
tart clone ghcr.io/cirruslabs/macos-tahoe-base:latest agent1   # copy-on-write
tart run agent1 --no-graphics --vnc-experimental &              # prints a vnc:// URL
tart exec agent1 -- sw_vers                                    # shell without SSH
ssh admin@$(tart ip agent1)                                    # password: admin
# Point a VNC MCP server (e.g. hrrrsn/mcp-vnc) at the printed vnc:// URL for screenshots and clicks.
tart stop agent1 && tart delete agent1                         # throw it away
```

## Analysis

- **Lume or Tart comes down to "batteries included" versus "solid primitives".**
  - **Lume** suits a single Mac driven by an LLM agent. MCP, VNC and unattended install come built in, and cua's SDK covers GUI actions.
  - **Tart** suits a CI-style pipeline or several Macs. It has the more battle-tested CLI and images, guest exec with no SSH, Packer templates, and Orchard's REST API.
  - Both use the same APFS clone trick, so a disposable VM per agent task costs seconds and almost no disk space.
- **Things to check before adopting:**
  - **Lume** has telemetry on by default. Its project also moves fast: cua deprecated its `cua-computer` / `cua-agent` packages in October 2026, so tutorials from before then are stale. Its GUI daemon `cua-spacesd` uses FSL rather than MIT.
  - **Tart**'s FSL forbids only using it to build a competing commercial product. Its new owner is OpenAI, which is worth watching for future licence changes. Each release's Apache-2.0 fallback is irrevocable.
- **Concurrency, not software, is the real limit.** Two running macOS VMs per Mac is fixed by both licence and kernel. The only way around it means turning off SIP and booting a development kernel, which is unsupported and breaks the licence. Plan for at most two agents per Mac (one host Mac mini ≈ two agent desktops), or rotate many stopped VMs through two running slots. A reported bug sometimes keeps a slot occupied after a VM stops until the host reboots.
- **Licence purpose matters for agent work.** Running agents for your own development and testing, or personal use, fits the licence. Offering macOS-VM agent sessions to other people as a service ("service bureau / time-sharing") does not.
- **Setup Assistant is going away as a problem.** Before macOS 27, unattended setup meant fragile VNC keystroke scripts (Tart/Packer) or Lume's approach of writing files into the Data volume. With macOS 27 on both host and guest, Apple's provisioning API handles it natively, and UTM already exposes it through `utmctl start --provision-*`.
- **Unverified:** Parallels dollar prices (press figures only), whether VNC MCP servers work with each tool's VNC authentication, and whether UTM clones use copy-on-write. None of these changes the recommendation.

## Files

- `README.md`: this report.
- `notes.md`: working notes, per-tool findings, sources and dead ends.
- `_summary.md`: index summary written by the summarizer subagent.

## Original Prompt

> Research software to run macos virtual machines on apple hardware that do not have a subscription fee. One time payments are ok, free is great, subscription fees are right out. I would like to be able to create macos virtual machines that agents can drive.
