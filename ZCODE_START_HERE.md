# Z Code (GLM) Master Prompt — Fish to Fight V0.1

Open `C:\Users\omiol\Projects\fish-to-fight` in **Z Code** (`C:\Users\omiol\AppData\Local\Programs\ZCode\ZCode.exe`), ensure your Z.ai GLM API key is signed in, and paste this prompt:

```text
You are building Fish to Fight V0.1 (Aston Studios) inside Godot 4.7.2 at C:\Users\omiol\Projects\fish-to-fight.

Single Source of Truth (do NOT use 10 separate sites):
- Website Dashboard: https://om1o.github.io/fish-to-fight-board/
- Model Manifest:    https://om1o.github.io/fish-to-fight-board/MODEL_MANIFEST.json (also local MODEL_MANIFEST.json)
- Connected MCPs:    godot (Godot 4.7.2), blender (Blender 4.5 :9876), tripo-mcp (local), tripo-studio (remote OAuth https://msapi.tripo3d.ai/mcp)

Rules:
1. Check MODEL_MANIFEST.json first. NEVER regenerate Tidekeeper (raw FBX exists) or any asset with status "in_godot".
2. Before spending Tripo Pro credits, list the exact batch of 3-5 "needs_generation_has_ref" assets and wait for my "go" approval. Keep all Tripo generations PRIVATE.
3. Clean raw downloads via Blender 4.5 into res://assets/models/<id>.glb (keep assets/models/raw/ untouched).
4. Expand our already-playable Moonwake Cove V0.1 vertical slice (scenes/main.tscn):
   - Core loop: 60% fishing / 30% combat / 10% story & lore.
   - Stylized anime cel-shaded coastal look (matte BaseColor, gloss from Godot shaders, Day warm shore ↔ Night cool blue + warm lantern pools).
   - Keep the signature 0-damage fishing-rod pull mechanic in shadow_enemy.gd.
5. After every milestone, run: powershell -ExecutionPolicy Bypass -File scripts/run_pipeline.ps1
6. Commit & push via Git LFS to https://github.com/om1o/fish-to-fight and update MODEL_MANIFEST.json via python scripts/build_manifest_and_site.py.
```
