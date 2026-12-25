---
name: artemis-android-control
description: >
  Operating a real Android phone or emulator from natural language with
  Google's ARTEMIS (Apache-2.0): tapping, typing, swiping, opening apps,
  reading the screen, pulling Logcat, screenshotting, and running
  repeatable mobile test flows. Use whenever the work lives on an
  Android app or device — "test the app on my phone", "reproduce this
  bug on the emulator", "install the APK and walk through onboarding",
  "check what crashes after login", "pull logcat", "tap through this
  flow", "Android UI automation", "mobile QA", "appium alternative", or
  anything needing action on a device rather than the desktop. Not for
  iOS, not for desktop apps, and not for web pages a browser tool
  already reaches.
metadata:
  opencode/autoinvoke: true
---

# Driving Android with ARTEMIS

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

ARTEMIS (`google/artemis`, Apache-2.0) is Google's open-source Android
automation agent. It watches the live screen, picks the next action,
and carries it out over ADB. You can reach it three ways: a web
console, a CLI, and an MCP server that lets a coding agent operate the
device directly.

**This skill takes ARTEMIS installed and a device attached as given.**
When either is missing, do the setup first — never pretend to control a
phone that is not there.

## Check these before promising anything

```bash
adb devices          # a device must show as "device", not "unauthorized" or nothing
python --version     # 3.12+
uv --version         # ARTEMIS requires it
ffmpeg -version      # needed for recording
```

- **Nothing listed** → stop and ask the user to plug the phone in, turn
  on Developer options → USB debugging, and accept the RSA prompt on
  the handset. An emulator (`emulator -avd <name>`) works just as well.
- **`unauthorized`** → the on-phone prompt was never accepted; accept
  it, or `adb kill-server` and replug.
- **No API key** → ARTEMIS needs a multimodal model key, which the
  setup wizard requests once. Never invent one, and never hardcode a
  key into a file that gets committed.

## Installing

Windows (PowerShell):

```powershell
git clone https://github.com/google/artemis.git
cd artemis
.\start.bat
```

macOS / Linux:

```bash
git clone https://github.com/google/artemis.git && cd artemis
./start.sh
```

That one-click script installs ADB, scrcpy, FFmpeg and the `uv`
dependencies, then opens `http://localhost:8000` with a device wizard,
live mirroring and a prompt sandbox. It also offers to mount the MCP
server and the testing rules into whatever IDEs it detects.

Skipping the web UI entirely:

```bash
uv run artemis run "Open Settings, find Battery, tell me the current level" --profile flash
```

## Choosing a profile

| Profile | Speed | Fits |
|---|---|---|
| `--profile flash` | ~3–5 s/step, cheap | Known, deterministic paths: open a screen, read a value, tap through a fixed flow |
| `--profile pro` | ~15–40 s/step, plans and verifies each move | Exploratory testing, bug reproduction, flows of 20+ steps, anything where a wrong tap is costly |

Begin with `flash`. Move up to `pro` when the flow branches, the UI is
custom-drawn (Canvas, Compose, Flutter), or the user wants a report
rather than a single action.

## Wiring up MCP so the agent drives

```bash
uv run artemis mcp --install all      # auto-configures detected IDEs + global rules
uv run artemis mcp --install claude   # rules to ~/.claude/rules/artemis.md
uv run artemis mcp --generate-config codex   # print the snippet instead
```

**OpenCode** (`~/.config/opencode/opencode.json`) is not in the
auto-detect list, so add it manually; `command` has to point at the
project's venv Python:

```json
{
  "mcp": {
    "artemis": {
      "type": "local",
      "command": ["D:\\artemis\\.venv\\Scripts\\python.exe", "-m", "mcp_server"],
      "cwd": "D:\\artemis",
      "environment": { "PYTHONUNBUFFERED": "1", "PYTHONPATH": "D:\\artemis" },
      "enabled": true
    }
  }
}
```

Restart the session, then ask along the lines of: *"use artemis to open
the app and check for a crash dialog after login"*. Tools carry the
`artemis_` prefix (`mobile_run_task`, `mobile_get_device_state`,
`mobile_manage_task`, `mobile_inspect_trace`, `mobile_diagnose`).

## Rules while operating a phone

1. **Look, then tap.** Read the current screen first; never fire a
   coordinate tap at a screen you have not observed this step.
2. **Confirm destructive moves.** Sending a message, deleting data,
   uninstalling, buying, granting permissions — describe it and ask
   before doing it.
3. **No real credentials.** Type only a test account the user supplies,
   and keep its password out of committed files and log lines.
4. **Evidence, not claims.** Reports carry the screenshot path and the
   relevant Logcat lines. "It worked" with no capture is not a result.
5. **Cap the loops.** The same action three times running means the
   flow is stuck: stop, capture the screen, report the blocker instead
   of burning steps.
6. **Name the device.** With several attached, pass `--serial` (or the
   MCP `device_serial`) explicitly rather than hoping the right one is
   picked.
7. **Restore the phone afterwards.** Remove test builds and clear app
   data only when asked, and say in the report either way.

## Commands you will reach for

```bash
uv run artemis ui                 # web console (mirroring, queue, replays)
uv run artemis status             # server state
uv run artemis restart            # after config changes
uv run artemis stop
uv run artemis doctor             # ADB / scrcpy / FFmpeg / device checks
uv run artemis helper status      # on-device accessibility helper
uv run artemis helper uninstall    # remove it from the phone
```

## When things go wrong

| Symptom | Fix |
|---|---|
| `adb devices` empty | Try another cable/port, set USB mode to File Transfer, enable USB debugging, accept the prompt |
| `unauthorized` | `adb kill-server`, replug, accept the prompt on the phone |
| Console at `:8000` will not load | `uv run artemis status`, then `uv run artemis restart`; check nothing else holds the port |
| Every action fails at step one | `uv run artemis doctor` — usually scrcpy or FFmpeg missing from `PATH` |
| Model errors / 401 | API key missing or wrong in `.env`; rerun `uv run artemis init` |
| Custom UI (Flutter/Canvas) not found | Switch to `--profile pro`; visual locating is the fallback when the accessibility tree is empty |
| First task pauses ~3 s | The on-device helper is installing; `uv run artemis helper install` pre-installs it |

## Never

- Install ARTEMIS on a phone you do not own or lack permission to
  automate.
- Point it at a production account holding real money, messages or
  personal data.
- Call a mobile test passed without a screenshot and a Logcat check.
