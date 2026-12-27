# Contributing Plugins to SafeFrame Hub

Thank you for helping grow SafeFrame's single-player game moderation catalog!

## Directory Layout

Every plugin lives strictly at:

```text
plugins/<game_id>/<plugin_slug>/
├── plugin.toml
├── manifest.checksums.json
├── recipes/
│   ├── audio_recipe.en-US.json
│   └── subtitles.en-US.json
└── assets/                  # Optional original SFW .png / .dds / .mesh files
```

## Quick Submission Workflow

1. **Author & Review in SafeFrame Studio:**
   - Review all gray-zone items if claiming `audit.review_status = "human_verified"` (100% required).
   - Export your local plugin folder (or `.sfpkg`).
2. **Generate Checksums & Verify Locally (Optional but Recommended):**
   Download `registry-cli-windows-x64.exe` from our latest `tooling/registry-cli-*` release, then run:
   ```powershell
   .\registry-cli-windows-x64.exe checksums plugins\<game_id>\<plugin_slug>
   .\registry-cli-windows-x64.exe verify-registry plugins --strict
   ```
3. **Open a Pull Request:**
   - Fork this repo and add your plugin folder under `plugins/<game_id>/<plugin_slug>/`.
   - Wait for all **6 automated CI gates** to pass.
   - A maintainer will review and merge; publishing to GitHub Releases + signed `index.json` + GitHub Pages runs automatically.

## Prohibited Content

- **Never** upload `.exe`, `.dll`, `.asi`, `.bat`, `.ps1`, `.zip`, `.sfpkg`, `.wem`, `.bnk`, `.wav`, `.mp3`, `.ogg`, `.mp4`, `.bik`, or `.bk2`.
- **Never** upload explicit/NSFW images or unmodified copyrighted game textures/audio.
- **Never** include anti-cheat bypasses or target games with active kernel anti-cheat.
- Use **"immodest"** (never banned slang) in labels, toggle IDs, and descriptions.
