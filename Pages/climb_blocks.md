# Climb Blocks

Bedrock Edition has three climbing systems: **Ladders & Vines**, **Scaffolding**, and **Powder Snow** when wearing Leather Boots. All three reset fall distance, preventing fall damage.

### Ladders & Vines
Applies identically to ladders, vines, weeping vines, twisting vines, and cave vines. Open trapdoors placed above ladders are **not** climbable in Bedrock Edition.

**Effect box:**\
A `1×1×1` block region. Entities receive the effect when their coordinates are in this region.

**Properties:**
- **Climbing up:** Triggered by holding Jump or pushing horizontally into a wall (auto-climb), setting vertical speed to `+0.2`.
- **Sliding down:** Downward speed caps at `-0.2` instead of `-0.15` as in Java Edition. Holding Sneak caps downward speed at `0`.

Unlike in Java Edition, ladders and vines do not affect horizontal movement.

### Scaffolding
Scaffolding's behavior differs from normal climb blocks.

**Effect box:**\
A `1×1×1` block region. Entities receive the effect when their base (`0.3` margin around player's position) intersects this region.

**Properties:**
- **Climbing up:** Holding Jump while intersecting scaffolding sets vertical speed to `+0.15`.
- **Descending:** Holding Sneak while standing on scaffolding with more scaffolding underneath lets the player pass through the top face **at a constant vertical speed of `-0.15`**. With no scaffolding underneath: if there is a solid block below, Sneak only applies `-0.15` on the first tick to drop through the top face, after which the player falls normally under gravity and air drag; if there is air directly below, holding Sneak keeps the player standing on top instead of dropping through.

### Powder Snow
Wearing **Leather Boots** lets the player climb inside powder snow. This combines scaffolding's vertical movement, ladder auto-climb, and powder snow's speed multiplier.

**Effect box:**\
A `1×1×1` block region. Entities receive Jump and Sneak climb effects when their base (`0.3` margin around player's position) intersects this region, and wall auto-climb when their coordinates are in this region. Additionally, a `0.998×0.998×0.998` slowdown box multiplies horizontal motion by `90%` and vertical motion by `150%` (details in [here](/Pages/cobweb_slowing_blocks.md#powdered-snow)).

**Properties:**
Because the `0.998×0.998×0.998` slowdown box is smaller than the `1×1×1` climb region, climbing has two cases — base speed outside the slowdown box, and `1.5×` vertical speed once inside it:
- **Climbing up with Jump:** Sets vertical speed to `+0.15` outside the slowdown box, or `+0.225` inside it.
- **Climbing up against a wall:** Pushing horizontally into a solid wall sets vertical speed to `+0.2` outside the slowdown box, or `+0.3` inside it. Holding Jump at the same time takes priority and applies the slower Jump climb speed instead.
- **Descending with Sneak:** Sets vertical speed to `-0.15` outside the slowdown box, or `-0.225` once inside it when more powder snow is underneath. On a single powder snow block with no powder snow below it, Sneak only applies `-0.15` on the top tick to drop through, after which the player sinks under gravity and drag alone (`-0.1176` inside the slowdown box).
- **Landing:** With Leather Boots, the player lands on top of the block when falling `2.5` blocks or less, while falling more than `2.5` blocks lowers the top collision height to `0.9` and sinks the player into the snow.
