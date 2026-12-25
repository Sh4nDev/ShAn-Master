---
name: pc-control
description: Operate Windows applications on this PC the way a person would — DaVinci Resolve editing through its official Python API, CapCut through keyboard automation, and any GUI app through a screenshot-see-act-verify loop. USE when the user asks to open or drive DaVinci Resolve, CapCut, or any desktop app, wants video editing done on the PC, or says "PC se kar", "app kholo", "DaVinci me edit kar", "CapCut se banao", "screen par karo".
---

# Driving Windows Apps on This PC

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

You become the eyes and the hands. The working loop never changes: **screenshot → look → act → verify**, with a fresh screenshot after every single action. Clicking blind is forbidden.

## Seeing the screen

```powershell
powershell -File <skill>\scripts\screenshot.ps1 -Out "$env:TEMP\oc-screen.png"
```

Open that image with the `read` tool and study it — current UI state, open dialogs, visible buttons. One screenshot is one look; take another whenever the state may have changed.

## DaVinci Resolve — use the real API

Resolve ships an **official Python scripting API**. Prefer it over GUI manipulation every time: it is reliable, fast, and survives version changes. Useful learning references: `in03/snapper` and `jjsawdon/DaVinci-Resolve-Utilities`.

Setup:

- Resolve must be **installed and already running**. Launch it with `Start-Process "Resolve"`, or from the Start Menu as "DaVinci Resolve".
- Add the scripting modules to Python's path once per script:

```python
import sys, os
sys.path.append(os.path.expandvars(
    r"%PROGRAMDATA%\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting\Modules"))
import DaVinciResolveScript as dvr
resolve = dvr.scriptapp("Resolve")
pm = resolve.GetProjectManager()
proj = pm.GetCurrentProject()
mp  = proj.GetMediaPool()
```

- Everyday operations:
  - `mp.ImportMedia(["C:\\vid\\a.mp4", ...])` brings files in as media items.
  - `proj.CreateTimelineFromClips("Main", clips)` builds a timeline from clips.
  - `resolve.OpenPage("edit")` switches pages — also `"cut"` and `"deliver"`.
  - Rendering: `proj.SetRenderSettings({"TargetDir":..., "CustomName":..., "SelectAllFrames":True})`, then `jid = proj.AddRenderJob()`, `proj.StartRendering(jid)`, and poll `proj.IsRenderingInProgress()` for status.
- **Check every return value.** A `None` or failure means: take a screenshot and inspect the GUI state — wrong page? A dialog waiting for input?

## CapCut — keyboard automation only, experimental

CapCut exposes no official API, so shortcut automation is the only route:

- Activate the window and send keys through PowerShell COM: `$ws = New-Object -ComObject WScript.Shell; $ws.AppActivate("<window title>"); Start-Sleep -Milliseconds 300; $ws.SendKeys("^i")` — where Ctrl is `^`, Alt is `%`, and Shift is `+`.
- Afterwards, **always** screenshot and verify. Did the keystroke land? Did a dialog appear?
- Common shortcuts: import `^i`, split `b`, delete `del`, play/pause `space`, zoom `+/-`.
- Treat this as fragile. A UI update can move shortcuts without warning, so confirm the interface from a screenshot before sending any keys.

## Standing rules

1. **Ask first: API or GUI?** Where an API exists (DaVinci), use it. GUI automation (CapCut) is the last resort, never the default.
2. One action, one step, one verification. Never chain two steps without looking in between.
3. Hunt popups in every screenshot — update prompts, sign-in dialogs, toasts — and dismiss them first, because they block everything behind them.
4. Three verification failures in a row means stop, and hand over a screenshot with a plain explanation of what is wrong. (In overnight mode, keep going best-effort instead, per AGENTS.md smart-work rule 6.)
5. Before anything big and destructive — overwriting or deleting a project — take a file copy or snapshot first. Then proceed without fear; rule 6 applies.
6. Respect whatever else the user is doing on the machine. Focus only the window you are working in; do not minimize or maximize everything else.
