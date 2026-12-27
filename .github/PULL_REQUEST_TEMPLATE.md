## Plugin Summary

- **Game:** 
- **Storefront Variant(s):** Steam / Epic / GOG / Xbox
- **Plugin ID:** 
- **Directory:** `plugins/<game_id>/<plugin_slug>/`
- **License:** MIT (manifests/recipes) / CC-BY-4.0 (original SFW art assets)

## Safety & 6-Gate Pre-Flight Checklist

- [ ] Strictly single-player game (zero active kernel anti-cheat / no anti-cheat bypasses)
- [ ] Declarative only — zero `.exe`, `.dll`, `.asi`, scripts, or raw `.wem`/`.bnk`/`.wav`/`.mp3`/`.mp4` files
- [ ] Original SFW art assets only (zero unmodified copyrighted game textures)
- [ ] 100% save-file safe (no NPC deletions, quest script edits, or save schema mutations)
- [ ] Uses canonical `"immodest"` terminology (e.g., `modesty.immodest_clothing`)
- [ ] `manifest.checksums.json` generated and verified against all bundled files
- [ ] `audit.review_status = "human_verified"` claimed ONLY if 100% of gray-zone items were human reviewed
