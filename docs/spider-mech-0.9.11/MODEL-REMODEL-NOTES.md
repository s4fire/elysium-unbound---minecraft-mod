# Texture-Preserving Remodel Notes

The original `texture/spider_mech.png` is preserved unchanged. The geometry was rebuilt around the existing atlas rather than replacing the texture.

## What changed

- Expanded the chassis into a broader, layered armored silhouette.
- Added a multi-layer front core and eye housing.
- Added deeper missile-rack housings and rack caps.
- Rebuilt all six legs with upper armor, joint blocks, lower struts, and wide feet.
- Added rear-engine, side-armor, and antenna detail bones.
- Kept every animation-targeted bone name unchanged so the existing GeckoLib animation file remains compatible.
- Remapped cubes to larger representative regions of the preserved 2048×2048 atlas so the texture detail is visible across the model instead of being concentrated in a few tiny UV rectangles.

## Important limitation

The original source mesh/UV project was not present; only the baked texture atlas and simplified geometry were available. This is therefore a texture-preserving reconstruction, not a recovery of the original mesh's exact UV map. The texture pixels are unchanged, but exact part-to-pixel correspondence with the source model cannot be guaranteed without the original model or UV export.
