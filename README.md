# ListingTo3D (Re3D)

Interactive 3D floor-plan pages built from listing photos, for real estate agents and rental hosts.

- `index.html` is the whole site: home, portfolio (live sample), how it works, pricing, accuracy, order form. Hash routes, Three.js from cdnjs.
- The order form uses Netlify Forms (`data-netlify`), so it works once deployed on Netlify.
- `.claude/agents/` holds four Claude Code agents: floorplan, builder, qa, outreach.
- Put photos you have the right to use in `photos/`.

Workflow per property: floorplan agent drafts a labeled plan, owner corrects it, builder makes the page, qa compares it to the photos, the agent approves, then publish.

Models are illustrative, not surveys. Dimensions approximate.
