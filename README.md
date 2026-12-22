<p align="center">
  <img width="220" alt="BLINK by ox0n" src="logo.png">
</p>

# BLINK — FiveM cheat & injection detector

BLINK scans the live FiveM process and the machine around it for known cheats —
executors, menus, externals, spoofers and injection tools — across **40 signature
families** (Eulen, RedEngine/Falcon, Susano, TZ/TZX, HamMafia, Keyser, Macho, Phaze,
SimpleM, HX Software, Venacy, realaim/Anxiety, Spotless, Phase.uno, Nightmare and
dozens more). It audits loaded modules, thread start addresses, private executable
memory, foreign handles, overlay windows, on-disk artefacts and forensic leftovers,
then scores every signal into one transparent verdict:
`CLEAN → SUSPICIOUS → LIKELY_CHEAT → CONFIRMED_IOC`, with quotable evidence
(path, hash, address, domain) on every finding.

> **Honest scope:** BLINK is an external, on-demand screenshare tool — not a kernel
> driver, not realtime monitoring, and not an auto-ban. A verdict is evidence for
> staff review, not proof on its own. It complements FiveM's own Adhesive protections
> and proper server-side event validation — it never replaces them. BLINK is
> read-only: it opens FiveM with QUERY + VM_READ access only and never writes,
> hooks or injects. Source code is not distributed — this repository is the
> official download page.

## Who it's for

- **FiveM server owners** who need a PC-check tool for reported players without
  buying a kernel anti-cheat licence
- **Staff & moderators** running screenshares — keep FiveM running, double-click,
  read the verdict, export the report for the appeal file
- **RP community anti-cheat teams** who want the machine-side evidence layer next to
  their server-side protections (event validation, honeypots, rate limits)

## Screenshots

| Dashboard & verdict | Findings page |
|:---:|:---:|
| ![BLINK dashboard with scanner status, severity stats and findings](docs/dashboard.png) | ![BLINK findings page with severity filters and search](docs/findings.png) |
| **Settings page** | **Signatures page** |
| ![BLINK settings page: scan controls and session info](docs/settings.png) | ![BLINK signature database page listing cheat families](docs/signatures.png) |

_Demo machine shown._

## Download & run

1. Download **`BLINK.exe`** from the [latest Release](https://github.com/account-IlIl/BLINK/releases)
   — one portable file, no install, no Python needed (Windows 10/11, 64-bit).
2. Double-click `BLINK.exe`. The purple terminal banner appears and the web UI
   opens in your browser at `http://127.0.0.1:8765/`.
   On first launch BLINK prompts you to run as **administrator** (in every
   interface) and explains why: handle enumeration, thread/module reads,
   Prefetch/BAM/Amcache history, Event Log driver records and Defender checks
   need elevation — without it those checks report as skipped, never silently
   passed. Saying yes relaunches Blink elevated in one click. You can also
   right-click → Run as administrator yourself; `BLINK_NO_ADMIN_PROMPT=1`
   silences the prompt where that is unwanted.
3. With FiveM running (joined to a server), press **Start Scan**.
4. Read the verdict, expand findings for evidence, and **Export** a JSON/HTML
   report for the appeal file. Everything BLINK writes (your signatures, feed
   DB, YARA rules, reports, history, crash/update logs) lives in a
   `Blink-Data\` folder right next to `BLINK.exe` — wherever you dropped it
   (Desktop, Downloads…), that one folder holds all of Blink's files.
   Reports stay on the computer running BLINK; nothing is uploaded.
   (Exports you save via the CLI `--json/--html` paths go exactly where you say.)
5. Stop everything with the red **Stop server** button in the UI (or Ctrl+C in the terminal).

## Updating

BLINK checks GitHub Releases for a newer version on startup (cached, ETag-revalidated —
never slows launch). When one is available, a purple banner in the web UI offers **Update now** —
the new exe downloads with progress, is verified against the release
`SHA256SUMS.txt`, then BLINK restarts itself to finish. **Later** dismisses it for
the session; **Skip this version** silences that exact version forever. Manual
check anytime: web UI → Settings → **Check now**, or `BLINK.exe --update`
(`--update-apply` installs from the terminal). Your own signatures
(`signatures.user.json`), reports and history live in the `Blink-Data\`
folder next to the exe and are never touched by an update. The automatic startup check always runs — it is
never disabled by default (cached + ETag-revalidated, so it costs one cheap
request at most) — and `--update` works from the terminal anytime.

**Signature feed (v1.3.0+):** cheat signatures churn faster than releases, so
the signature database ships as its own release asset (`signatures.json`).
Press **Update signatures** on the Signatures page (or run
`BLINK.exe --update-signatures`): the new DB downloads, is verified against
`SHA256SUMS.txt`, validated, and saved in the `Blink-Data\` folder next to
the exe as `signatures.feed.json` — it then replaces the embedded baseline (a stale feed
never downgrades a newer exe, and your own `signatures.user.json` always
merges on top). Launching Blink when it is already running simply opens the
running instance instead of erroring.

CLI also works from the same exe: `BLINK.exe --quick --json report.json`,
`BLINK.exe --pid <pid>`, `BLINK.exe --update-signatures`, `BLINK.exe --help`.
(The desktop GUI was removed in v1.2.0 — console + web UI only, by design.)
Tick **Redact usernames** (or pass `--redact`) to mask `C:\Users\<name>` in
exports, and use **Copy summary** for a one-click Discord-ready verdict line
for your staff channel.
Exit codes: `0` clean/suspicious · `1` likely cheat · `2` confirmed IOC.

Verify your download against the SHA-256 in the release notes before running.

## Cutting-edge features

- **40 cheat families, 21 exact-sample hashes** — executors (Eulen, RedEngine,
  Susano, Macho, Kola, Phaze…), externals (Wizard/Slate, SimpleM, LunarM, TZ/TZX,
  Lumia External…), PvP tools and bypass suites (HX Software, Venacy, Spotless,
  Phase.uno, Nightmare, Anxiety, realaim), DMA host stacks, input emulation
  (kmbox/MAKCU/Interception), HWID spoofers and trace cleaners
- **Manual-map detection** — private RX/RWX regions with no image backing, unbacked
  PE images, executor API strings resident in CitizenFX Lua modules, Lua
  native-abuse clusters (≥6 distinct godmode/noclip/spawn natives)
- **Thread-start auditing** — every thread's Win32 start address must land inside a
  loaded module; starts in private executable memory are critical
- **External-cheat hunting** — foreign VM_READ/VM_WRITE handles to FiveM, fullscreen
  click-through overlays, `WDA_EXCLUDEFROMCAPTURE` streamproof windows, spoofed
  window classes, Steam overlay Present-hook pattern
- **Authenticode verification (v1.3.0)** — loaded modules and off-system kernel
  drivers are batch-checked against their publisher signatures: validly signed
  unaccounted modules drop out, hash-mismatched files escalate, signed
  graphics mods downgrade (a valid signature never clears a user-path driver —
  signed BYOVD drivers exist)
- **Parent-chain + FiveM artefacts (v1.3.0)** — flags FiveM trees spawned by
  loaders/staging folders instead of Explorer/Steam/the launcher, clusters of
  fresh crash dumps, and `CitizenFX.ini` executable/IVPath tampering
- **Masquerade detection** — browser/system-named loaders (firefox.exe, chrome.exe,
  svhost.exe, notepad.exe, spotify.exe) running from user-writable paths, deduped per path
- **Forensic leftovers** — RedEngine `settings.cock/.cook`, `imgui.ini` in the game
  folder, Prefetch execution traces (with run counts), DNS-cache C2 hits, cheat
  driver services and BYOVD chain, loader registry keys, BAM/ShimCache/Amcache
  records, Event Log clears/driver installs/CI blocks, Defender exclusions,
  security posture (disabled forensic services, TESTSIGN, Secure Boot, DMA policy),
  and a PCI/USB/HID device census (stock DMA firmware IDs, FT601 bridges,
  dev-board HID, Interception filters). When FiveM is **closed**, a deep
  offline PC-check takes over: widened disk sweep, Recycle Bin deleted-file
  metadata, UserAssist/MuiCache/Recent execution history, autoruns, scheduled
  tasks, installed programs, hosts-file entries, loaded-driver paths, Timeline/
  CompatStore/JumpList history, persistence-tamper registry checks (IFEO,
  AppInit, Winlogon, LSA), COM-hijack candidates, and history-gap detection
  (sources that were wiped while others survive) — plus GTA Online and
  multi-game cheat brands. Cheating is cheating, whatever the game
- **Corroboration scoring** — transparent weights (critical 15 · high 7 · medium 3 ·
  low 1); `CONFIRMED_IOC` needs a critical artefact or 30+ points. A skipped check
  is printed as skipped — never a silent pass
- **Hardened local server** — loopback-only, per-boot token on every mutating
  action, Tailwind vendored locally so the UI works fully offline
- **Built-in Staff Guide (v1.3.1)** — an in-app page for FiveM staff: how to
  walk a suspected player through downloading, verifying, and running Blink,
  the screenshare workflow and verdict reading, soft-signal cautions, and a
  one-click copy-paste message to send the player
- **YARA rules (v1.4.0)** — import your own YARA rules
  on the Signatures page; they run over suspicious files and unbacked
  memory during scans. `--yara-test <file>` simulates a sample first
- **Companion correlation (v1.4.0)** — paste a companion
  `incidents-*.jsonl` into Settings and Blink marks incidents that fall
  inside the scan window, adding them to the copied summary
- **Pairs with [BLINK-Companion](https://github.com/account-IlIl/BLINK-Companion)**
  — the free FiveM server resource (honeypot events, anti-cheat
  resource-stop alerts, session logs) that covers the server side Blink
  can't see; Blink recommends it in the console banner, dashboard, and
  Staff Guide. The companion works standalone or on ESX/QBCore/Qbox. It is
  a work in progress — its results and functionality are not guaranteed
- **Designed terminal** — ANSI purple server banner with live mirrored scan log

## Simplicity

No install. No Python. No config files, accounts or cloud. One exe in a folder,
double-click, scan. Reports stay on the staff machine; nothing is uploaded, ever.

## Privacy & safety

- Scanning is entirely local: process reads, DNS-cache record *names*, Prefetch
  *filenames*, service/driver/registry-key existence, Event Log reads, device
  census, and bounded file walks (Downloads, Desktop, Temp, FiveM plugins/mods, GTA folder).
- BLINK does **not** read browser history, documents, chat/Discord content, or
  take screenshots, and uploads nothing.
- The web API binds loopback and requires a per-boot random token for every
  mutating action; no CORS headers are ever sent.
- Get the player's consent per your server rules before a screenshare scan, and
  delete retained reports when the case closes.
- BLINK findings are evidence for staff review. Reproduce legitimate scenarios
  (ReShade, Discord/Steam overlays, portable browsers, admin tools) before enforcing.
  Server-side validation of every event remains the only durable defence against
  Lua executors — BLINK catches the footprint they arrive with.

## Support

**Support Discord: [ox0n.cloud](https://ox0n.cloud)** — updates, signature drops,
and help with scans.

© 2026 ox0n. All rights reserved. Not affiliated with Cfx.re, FiveM, Rockstar
Games, or any cheat vendor named in the signature database.
