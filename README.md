# SafeFrame Hub (`safeframe-registry`)

Community-driven, permissively licensed moderation plugin registry for **SafeFrame** — a Windows-first, strictly single-player PC game content moderation platform.

- **Live Web Catalog (Coverage Cards):** https://japressley8.github.io/safeframe-registry/
- **Signed Catalog Feed (`index.json`):** https://japressley8.github.io/safeframe-registry/index.json
- **Detached Ed25519 Signature:** https://japressley8.github.io/safeframe-registry/index.json.sig
- **Public Signing Key:** [`registry-signing-key.pub`](registry-signing-key.pub)
- **Request or Upvote a Game Plugin:** [GitHub Issues (`game-request`)](https://github.com/japressley8/safeframe-registry/issues?q=is%3Aissue+is%3Aopen+label%3Agame-request)

## Licensing (Open to Everyone)

- **Manifests, Recipes, CI & Catalog (`plugin.toml`, `*.json`, workflows):** [MIT License](LICENSE)
- **Community SFW Art Assets (`.png`, `.dds`, `.mesh`):** [CC-BY-4.0](LICENSE-ASSETS) (unless overridden with another permissive license in `plugin.toml`)
- **No CLA required** for community game plugins here — share, inspect, and reuse freely!

## Non-Negotiable Safety Rules

1. **Strictly Single-Player Only:** Never submit plugins targeting games with active kernel anti-cheat (BattlEye, EAC, Vanguard, Ricochet).
2. **DMCA-Safe Local Recipe Patching Only:** Zero copyrighted game audio (`.wem`, `.bnk`, `.ogg`, `.wav`, `.mp3`), video (`.mp4`, `.bik`, `.bk2`), or unmodified game textures.
3. **Declarative Only:** Zero executables, DLLs, ASIs, or scripts (`.exe`, `.dll`, `.asi`, `.bat`, `.ps1`, `.zip`). External Layer 1 dependencies must be declared via HTTPS + lowercase SHA-256 `[[dependencies]]`.
4. **100% Save-File Safe:** Never delete NPC actors, alter quest scripts, or mutate save-game schemas.
5. **Canonical Terminology:** Always use **"immodest"** (e.g., `modesty.immodest_clothing`, "Immodest Clothing").

## Automated 6-Gate PR CI Pipeline

Every Pull Request runs pinned `registry-cli verify-registry plugins --strict`:

1. **Gate 1 — File Extension Allowlist & Size Caps** (`.toml`, `.json`, `.dds`, `.png`, `.mesh` only)
2. **Gate 2 — SHA-256 Checksum Integrity** (`manifest.checksums.json`)
3. **Gate 3 — Path Traversal & Relative Path Blocking**
4. **Gate 4 — v1.1 Schema, SemVer & Timestamp/Span Bounds**
5. **Gate 5 — 100% Gray-Zone Human Verification Audit**
6. **Gate 6 — SFW Vision Self-Check** (structural container check + optional Apache-2.0 SafeVision ONNX)

Once merged to `main`, GitHub Actions deterministically packages `.sfpkg` archives to GitHub Releases (`catalog-packages`), signs `index.json` with Ed25519 (`index.json.sig`), and deploys the static Coverage Card catalog to GitHub Pages. *(Optional Cloudflare R2 mirroring stays dormant unless `R2_*` secrets/variables are configured.)*
