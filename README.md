# Agent GFx — Releases

Public binary downloads for **Agent GFx** (the source lives in a private repo).

A tiny tray app that watches your GPU and tunes it live for more frames and less
heat. It covers **NVIDIA, AMD and Intel** on Windows, with a vendor-agnostic
fallback that still runs on any other card. An optional local AI model is the
brain; without it, the app still tunes using a built-in controller.

## Get it

Download the latest **`AgentGFx-<ver>-win64.zip`** from the [Releases](../../releases) page,
unzip, and double-click **`AgentGFx.exe`**. (Windows may warn "unknown publisher" —
choose "More info" → "Run anyway".)

## Self-updating

The app checks this repo on launch and updates itself. The update source is
`gh:chagen200/agent-gfx-releases`.

- Requires Windows 10/11 64-bit. Full tuning on NVIDIA (NVML); AMD (ADL) and
  Intel (IGCL) backends are included, with a vendor-agnostic fallback for any GPU.
