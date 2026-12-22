# Stepping

Stepping lets an entity automatically move up low obstacles without jumping. Overall, Bedrock Edition's stepping logic closely mirrors Java Edition `1.8.9`, with a lower player step height and a different way of handling ceilings.

### Step Height
A player's default maximum step height is **`0.5625`**, compared to `0.6` in Java Edition.

- Full-width blocks up to `0.5625` — such as slabs (`0.5`) and stonecutters (`0.5625`) — can be walked up seamlessly without losing horizontal speed.
- Anything taller, such as 5 snow layers (`0.625`), acts as a normal wall and stops sprint.

### Stepping Algorithm
Each tick, normal movement resolves collisions in **`Y → X → Z`** order. If movement is clipped on `X` or `Z`, the game attempts a step-up whenever **both** of the following hold:
- Maximum step height $h_{\text{step}}$ is greater than `0`.
- At least one state condition is met: the player started the tick **on ground**, **landed on that tick** with downward motion clipped, or is **creative flying**.

**Resolution order**:

1. Temporarily ignore every nearby block collision box whose **bottom** is at or above the player's original head height.
2. Against the remaining boxes, run a single `Y↑ → X → Z` trial: lift up to $h_{\text{step}}$, move horizontally by the original $(v_x, v_z)$, then move `Y↓` back down by the actual height gained.
3. Re-check the candidate final bounding box against **all** nearby collision boxes (including the overhead boxes ignored in step 1). If it overlaps any box, reject the step.
4. Accept the step only if the squared horizontal distance moved is strictly greater than the normal blocked move.

### Parkour Mechanics
Despite the algorithmic differences, most Java Edition stepping mechanics — such as **Blip**, **Wall Blip**, **Stair Boost**, and **Grinding** — still exist in Bedrock Edition. However, because Bedrock ignores overhead blocks during the trial and only re-checks the final position against all nearby blocks, whether a step succeeds under a low ceiling depends heavily on **horizontal speed** — how far the player can move clear of the ignored ceiling in a single tick. This produces two notable edge cases compared to Java `1.8.9`:

**1. Stepping Through an "Impassable" Gap**

<p align="center">
  <img src="/Images/stepping_inverted_stair.webp"
       alt="stepping_inverted_stair"
       width="60%" />
</p>

The setup is shown in the image above. The vertical gap between the stonecutter and the stair's lower leg is only `1.4375` blocks, shorter than even a sneaking player's hitbox, so a player cannot get onto the stonecutter even by sneaking.

In **Java**, the player cannot walk through this gap. In **Bedrock**, however, the stair is ignored during the trial: if the player has enough horizontal speed, they clear the lower leg in one tick and land beneath the upper half with no overlap, stepping cleanly onto the stonecutter. If the player moves too slowly, the final box still overlaps the lower leg and step 3 rejects the step.

**2. Corner Stepping Under an Overhead Block**

<p align="center">
  <img src="/Images/stepping_carpet_block.webp"
       alt="stepping_carpet_block"
       width="60%" />
</p>

Consider moving diagonally into a corner formed by a carpet and a stonecutter, with a solid block placed `2` blocks above the floor directly over the stonecutter.

In **Java**, the player can step directly onto the carpet. In **Bedrock**, the overhead block is removed before the trial, so the player lifts the full `0.5625` and moves unobstructed onto the stonecutter. At normal speeds, the player cannot clear the overhead block; they stay at `+0.5625` during `Y↓`, overlap the restored overhead block in step 3, and fall back to the normal blocked move — getting stuck at the corner.

However, if the player's horizontal speed exceeds `0.6` blocks/tick along the exit axis, the ceiling-ignored trial carries the entire hitbox clear of the overhead block in a single tick and passes step 3. In fact, even if the carpet is replaced with a **second stonecutter with another solid block `2` blocks above the floor**, lifting over both `0.5625` stonecutters with $|v_x| > 0.6$ and $|v_z| > 0.6$ clears both ignored overhead blocks in one tick, effectively **clipping straight through the corner wall**.
