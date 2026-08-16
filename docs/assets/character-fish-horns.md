# Character Asset Spec: Horned Fish (Player Character?)

## Status
Concept only — no image generated yet, no sprite files exist in the repo. This
doc captures the prompt/spec so it can be handed to an image generation tool
or an artist later, and so implementation notes can be added once art exists.

## Intended use
Player (or NPC) character sprite for a 2D side-scrolling platformer.

## Generation prompt
```
Character design for a 2D platformer video game, cute cartoon fish character
with two curved horns on top of its head, side-scrolling game sprite, vibrant
colors, big expressive eyes, small fins acting as arms, playful and friendly
appearance, clean vector art style, flat shading with soft outlines, standing
pose on a grassy platform, colorful cartoon background with clouds and hills,
game asset style, high detail, centered composition, white or transparent
background for easy sprite extraction
```

## Design notes
- **Silhouette**: fish body + two curved horns is the read-at-a-distance
  identifier — keep horns visible even at small sprite scale.
- **Expression**: big eyes, friendly/playful — should support idle,
  walk/swim-cycle, and jump poses without changing the character's identity.
- **Arms**: small fins standing in for arms — plan for limited articulation
  (2-3 frame swing) rather than full limb rigging.
- **Style**: flat-shaded vector art, soft outlines, vibrant palette — matches
  well with SVG or sprite-sheet PNG export.
- **Background**: transparent/white background requested specifically so the
  character can be cleanly extracted as a sprite (background art — grass
  platform, clouds, hills — is reference/mood only, not part of the sprite).

## Open questions for later
- Sprite format: single static image vs. animated spritesheet (idle/walk/jump)?
- Resolution/canvas size and pixel density (this scaffold has no asset
  pipeline yet — see `CLAUDE.md`, no routing/state/API layer exists either).
- Where generated art will live once produced (e.g. `src/assets/characters/`)
  and how it's imported into components.

## How to move this forward
1. Run the prompt above through an image generation tool (not available in
   this session) to produce a first-pass image.
2. Drop the result into `src/assets/characters/` (create the folder) once a
   file exists.
3. Update this doc with the final asset filename and any sprite-sheet
   dimensions/frame data once real art lands.
