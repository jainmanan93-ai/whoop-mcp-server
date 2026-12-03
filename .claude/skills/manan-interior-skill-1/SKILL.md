---
name: manan-interior-skill-1
description: Interior design and home planning through the 3D New Era AI MCP server (newera) — draw or trace floor plans at real scale, furnish rooms, design kitchens, wardrobes and custom joinery, check ergonomics, accessibility and lighting, and produce plans, 3D photos and workshop cut lists. Use when the user wants to design, lay out, furnish, renovate or visualize a room or home, trace a scanned/photographed floor plan, or plan modular kitchen/wardrobe carpentry.
---

# Manan Interior Skill 1 — 3D New Era AI

Source: github.com/leandrodaf/3d-new-era-ai (MIT OR Apache-2.0), plugin v3.5.0.

## Prerequisite
Needs the `newera` MCP server connected:
- Hosted (nothing to install): `https://mcp.3dneweraai.com/mcp` (HTTP). First use asks the user to sign in at 3dneweraai.com; projects live in their account.
- Claude Code: `/plugin marketplace add leandrodaf/3d-new-era-ai` then `/plugin install 3d-new-era-ai@3d-new-era-ai`, or `claude mcp add --transport http newera https://mcp.3dneweraai.com/mcp`.
- claude.ai: add a custom connector with that URL.
If the `newera` tools are missing, tell the user how to connect it instead of improvising.

## Route the request
| User wants | Read |
|---|---|
| Draw, lay out, furnish or improve a room/home; doors, windows, lighting, accessibility review, renders | `references/design-a-home.md` |
| Kitchens, wardrobes, built-ins, cabinet runs, countertops, appliances, cut list for a carpenter | `references/kitchens-and-joinery.md` |
| Convert a scan/photo/PDF of an existing floor plan into walls at real scale | `references/trace-a-floor-plan.md` |

Typical full job: trace → design-a-home → kitchens-and-joinery → render_photo + cut_list export.

## Operating rules
- Units are centimeters; x grows right, y grows down.
- Read before writing (`home` with `detail=summary`), use ids the server returns, never guess ids.
- Checkpoint before big changes (`edit_history action=checkpoint`). Every change is one undo step.
- Always close with a review (`layout`, `ergonomics`, `lighting`) and apply findings that carry a `fix`.
- Show the user the result: `show_plan` / `render_photo` (start at quality `draft`).
- Outputs are design concepts; structural changes need a licensed engineer/architect.
