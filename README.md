# Eternal19 — private game-server platform and its security audit

**Showcase repository.** The source code is private; this page describes what the platform
is, how it's built and hosted, and how I audited it. Code is available to employers on
request: christian.burke.work@gmail.com.

Eternal19 is a free, invite-only community server for a sports game whose official online
services were shut down. Players install a desktop launcher, sign in with Discord, and play
online modes against each other on servers I host on a Linux VPS. The game executable is never
modified on disk.

The game-server core started from an open-source community project, used under the PolyForm
Noncommercial License. I extended that core and built the rest of the platform: the launcher,
the sign-in hub and website, hosting and deployment, operator tools, and the security audit.
The project has had 64 commits between October 25 and November 8, 2026.

---

## Architecture

```text
 Player's PC                                   Linux VPS (Ubuntu 24.04)
┌──────────────────────────────┐             ┌──────────────────────────────────────┐
│ Launcher (Electron + React)  │──HTTPS────► │ Caddy reverse proxy (TLS)            │
│  - Discord sign-in           │             │   ├─ Hub: accounts, Discord OAuth,   │
│  - signed self-update        │             │   │   game tickets, friends, website │
│  - starts the game + module  │             │   └─ (internal routes not exposed)   │
│                              │             │                                      │
│ Game + native module (C++)   │──HTTPS────► │ Services: login, progression, store  │
│  - redirects network traffic │──WSS/UDP──► │ World: lobby server + UDP relay with │
│    to the private servers    │             │   a lockstep pacer on its own thread │
│  - in-game overlay           │             │ systemd unit per service             │
└──────────────────────────────┘             └──────────────────────────────────────┘
```

## What I built

- **Desktop launcher** (Electron, React, TypeScript):
  - Discord sign-in, a friends list, controller detection and server status.
  - Log collection from the player's machine.
  - A dev mode that runs any number of isolated local game instances for testing.
- **Signed auto-update:** the launcher and native binaries update from the VPS against a
  signed manifest, so a tampered download is rejected.
- **Hub service:** Discord OAuth sign-in, game tickets that tie a game session to the signed-in
  account (a ticket for someone else's game account is refused), a friends system, and the
  public website (events, leaderboards, player pages, downloads, changelog).
- **Server work on the extended core** (Node.js):
  - Moved the UDP relay and lockstep pacer onto their own thread.
  - Recovery when a player's game is force-closed mid-match: the player is handed to the AI
    instead of the match ending.
  - Simulated players for scheduled events.
  - Anti-cheat reporting.
  - Data-driven gameplay tuning.
- **Native module** (C++): an in-game overlay and new hooks built on the core's in-memory
  network redirect.
- **Hosting and operations:**
  - One systemd unit per service behind Caddy on the VPS.
  - Deploy scripts.
  - A VPS control panel for service status, restarts and events.
  - Separate operator tools for the local and production servers, so one can't affect the
    other.

## Security audit

After the platform went live to testers, I ran a full **read-only** audit of the stack: the
launcher, VPS host, network edge, website, and the three server processes. Nothing was
changed during the audit, and no exploit or fuzzing was run against the live system.

| Area | Method |
|---|---|
| Launcher | Full source review of the Electron main process, preload bridge, update pipeline and launch path, plus live verification of the update chain |
| VPS host | Read-only SSH inventory: listeners, firewall rules, effective `sshd` config, users and sudo, systemd units, file modes, auth logs, pending updates |
| Network edge | External port and TLS probes from outside, certificate inspection, HTTP route and access-gate probes, two benign UDP datagrams to the relay ports |
| Website | Source review plus live header and route probes |
| Server processes | Source review of every route handler, relay path and parser, with each high-severity claim re-confirmed in the code |

**Result:** 29 findings: 8 high, 1 medium-high, 11 medium, 7 low and 2 informational. None
gave an outsider remote code execution on the VPS. The findings covered six areas:

| Area | Examples |
|---|---|
| Network edge | Authentication and limits on the real-time game connections |
| Availability | Request size and resource limits on public endpoints |
| Identity and authorization | How a session is bound to a player account |
| Host | SSH exposure, file permissions, patching |
| Keys and integrity | Key storage, code signing, update integrity |
| Website | Security headers |

Each finding records the file and line or the host evidence, a severity, and a fix, and the
report ends with a remediation order. Specific findings stay private while fixes roll out,
because the platform is live.

**Hardening applied since the audit:**

- SSH is key-only, with a fail2ban jail.
- Internal service routes are no longer reachable through the public proxy.
- The application tree and player data have tightened file permissions.

## Skills this shows

- Linux server administration: systemd, Caddy, firewall rules, SSH hardening, fail2ban.
- A structured security audit of a system I operate, with severity ratings and a remediation
  plan.
- Windows internals: process creation, DLL loading and in-memory hooking.
- Reverse engineering with Ghidra.
- Full-stack TypeScript (Electron, React, Node.js), OAuth, and signed software updates.
