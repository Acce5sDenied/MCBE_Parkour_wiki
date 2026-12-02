# 11 Strafe & Glitches regarding old joystick

> Draft page, needs new media. Updated graph: https://www.desmos.com/calculator/onvcrzkyt7

The touchscreen joystick was introduced in `1.19.30` and was patched in `1.21.21`.

## Implementation

**Step 1 :**\
Game takes joystick center position and touch position. Calculate signed difference between them. ($dx$ and $dy$)

**Step 2 :**\
$dx$ and $dy$ is later normalized to be in range [`-1, 1`]. With 1 being joystick's radius. Creating $x$, $y$ and untransformed vector $\mathbf{v}$ as follows:

> **Case** $$0.3 \leq \left\|\mathbf{v}\right\| \leq 1$$ **then** $$\mathbf{v} = (x,y)$$

> **Case** $$\left\|\mathbf{v}\right\| > 1$$ **then** $$\displaystyle \mathbf{v} = \left(\frac{x}{\left\|\mathbf{v}\right\|},\frac{y}{\left\|\mathbf{v}\right\|}\right)$$

> **Case** $$\left\|\mathbf{v}\right\| < 0.3$$ **then** $$\mathbf{v} = (0,0)$$ (player stops accelerating)

- Note: $\left\|\mathbf{v}\right\|$ is $\sqrt{x^2+y^2}$.

**Step 3 :**\
A transformation is applied to $\mathbf{v}$. (inherit $x$ and $y$ from $\mathbf{v}$ of previous calculation.)

$$\mathbf{v'} = 0.98 \times \left(x+\frac{0.3x\cdot(1-|x|)}{\sqrt{x^2+y^2}} , y+\frac{0.3y\cdot(1-|y|)}{\sqrt{x^2+y^2}}\right)$$

> **If** player is **holding sprint** **then** Y component of $\mathbf{v}$ is overridden to be $\text{sign}(y')$.

> **And if** $\left\|\mathbf{v'}\right\| > 1$ **then** $$\displaystyle \mathbf{v'}_{\text{final}} = \frac{\mathbf{v'}}{\left\|\mathbf{v'}\right\|}$$. (Cap it at magnitude 1.)

**Key details of this transformation:**
- Non-linear and angles are not preserved.
- For no-sprint, it bulges out around multiples of 45°.
- For sprint, it makes 2 cones and maximum sideways angle is 45°. It also makes a flat area at top and bottom. All because Y component (forwards & backwards) is forced to be either `1 or -1`.

placeholder

## Glitches

#### Glitch 1: Unintended angle inaccuracy

**X axis** is *intended input angle*. - Angle of your touch point relative to joystick center.\
**Y axis** is *inaccuracy in degrees*. - Signed difference between input angle and outputted angle.

placeholder

**Particular values:**

- *For no sprint*, at input angle `20.273°` hit the peak inaccuracy of `-3.175°`.
- *For sprint*, at input angle `15.206°` hit the maximum negative inaccuracy of `-2.556°` before peaking inaccuracy at the most sideways angle 90° of `45°`.
- All said is at magnitude 1, but at magnitude 0.3 with sprint on, angling your thumb at the most sideways angle, you hit the most inaccuracy of `60.409°` from intended angle.

#### Glitch 2: Speed boost

placeholder

- *For no sprint*, angle `0, 90, 180, 270` have magnitude of `0.98` (normal). And magnitude = 1 at angle 90n &pm; `15.83°`<sup>[1]</sup> (`13.06°`<sup>[2]</sup> input angle).
- *And for sprint*, angle `0, 180` have magnitude of `0.98` (normal). And magnitude = 1 at angle 180n &pm; `11.48°`<sup>[3]</sup> (`9.36°`<sup>[4]</sup> input angle).

At these angles or any angles between them have a $1/0.98 \approx 2.04$% acceleration boost, similar to Java's 45 strafe. You also can gain advantage through them the same way as Java's 45 strafe, push joystick at angle with the boost and move camera in the opposite direction to counteract the sideways movement from joystick.

When performing 45 strafe while sprint jumping, you cannot let camera stay at 45° on jump tick. Because the boost from jumping will throw you off sideways, losing speed. So you have to turn to 0° and stop holding strafe button on these specific ticks.

But on Bedrock when performing 11 strafe, you do not need to turn to 0°. Since the 11° angle is close to 0°, you can let the joystick stay at 11.48° and don't lose as much speed. And adjust your camera to `4.52°`<sup>[5]</sup> in the opposite direction to counteract the sideways movement.

This is `0.3117%`<sup>[6]</sup> better than just turning to 0° and joystick 0°.

> To effectively perform 11 strafe on flat ground, let your thumb stay at 9.36° on the joystick. On air, turn your camera to -11.48°. And on jump tick, turn your camera to -4.52°.

[1] $$\displaystyle = todo$$\
[2] $$\displaystyle = todo$$\
[3] $$\displaystyle = \arccos(0.98) \approx 11.478341$$\
[4] $$\displaystyle = todo$$\
[5] $$\displaystyle = todo$$\
[6] $$\displaystyle = todo$$

- **Note**: I'm using the convention that 0 degrees start from top-middle and goes on clockwise for ease of understanding.

## History & Discovery

[Reddit Post](https://www.reddit.com/r/CompetitiveMinecraft/comments/idyqeg/a_45_strafe_performed_on_116_with_an_xbox_one/) - Possibly the first public sight of something that resembles 11 Strafe. Performed on a controller, version 1.16. (2020)

[Youtube Video](https://youtu.be/_3-pYZpaimI) - Proof of 11 Strafe working on mobile. Following the new addition of joystick controls in `1.19.30`. (2023)

Following that, knowledge of this certain bug has circled in a somewhat closed community. At this peroid, you'll see some Bedrock onejump videos utillizing 11 Strafe. But no one really had a clue how it works. (2024)

*14th August 2024* `1.21.21` - 11 Strafe was silently patched. No records were found in fixes ([Minecraft wiki 1.21.21](https://minecraft.wiki/w/Bedrock_Edition_1.21.21)). Players collectively mentioned it no longer works in 1.21.21. However some players were still downgrading versions to onejump with this.

This whole section is sourced from a [Bilibili Article](https://b23.tv/yGraXUX). Posted by xiaozi0475. The article includes a full mechanism, analysis and a code snippet. The inner workings of 11 Strafe are finally understood. (2025)