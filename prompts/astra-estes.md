# Astra prompt: Estes Park 3D experience

Attach all 10 photos from pictures-710 (exterior, view, great room x3, kitchen x2, bedrooms x3) with this prompt.

## Prompt 1: build

You are building an interactive 3D property experience for a listing, like an Airbnb "Explore the 3D experience" player.

INPUT
- The attached photos of a mountain home in Estes Park, Colorado (wood-clad single-story ranch, Longs Peak and snow-capped ridge visible behind it, pine trees, gravel drive).
- Facts from the owner: 4 bedrooms; the kitchen is to the left of the stairs; the stairs are split, going down to a basement and up to the main rooms; great room has a vaulted ceiling with floating wood beams, navy kitchen island with white top, rust accent wall, double doors and a slider to the deck; bedrooms have teal accent walls.

OUTPUT
One self-contained scene.html (Three.js from cdnjs, no build step, no external APIs) that I can host as a static file and open in an iframe. Keep it under 8 MB total.

SCENE
- A 3D model of the house and lot seen from a raised three-quarter view, orbitable by drag, pinch and wheel, with sensible limits so the camera never goes under the ground.
- Match materials and colors to the photos: wood siding, stone base, shingle roof, gravel drive, pines, the mountain ridge on the horizon.
- Floating pill-shaped labels (white translucent chips with a small dot) pinned to: Front entry, Deck, Great room, Kitchen, Stairs, Bedrooms, Mountain view. Tapping a label flies the camera there and opens a small card showing the matching source photo.
- A cutaway toggle that lifts the roof so the layout shows.
- Three lighting presets in a small top-right toggle: Day, Golden hour, Night. Night shows warm window glow.
- Works on mobile, 60 fps target, close button top-left.

TRUTH RULES (important: real-estate agents will publish this)
- Model only what is visible in the photos or stated above. Do not add furniture, vehicles, hot tubs, string lights or decor that are not in the photos.
- Anything not visible (basement, back of the house, room sizes, bedrooms 3 and 4) must be drawn as plain neutral massing and listed in a visible "Estimated, not in photos" note.
- Add the footer line: "Illustrative model built from listing photos. Not a survey. Dimensions approximate."

Before writing code, give me a list of every element you plan to model and which photo it comes from. Wait for my OK.

## Prompt 2: audit (run after the first build)

Compare the scene from each label's camera against its source photo. For each label list what is wrong (color, proportion, missing or invented items). Fix the top 5 problems, then list what you could not fix.
