# Constants

Base movement related constants.

## Table
(Under no influence of any special effects.)
|Values                   |Base Values      |Grounded       |Airborne       |Blocking       |Airborne & Blocking  |Flying           |
|-------------------------|-----------------|---------------|---------------|---------------|---------------------|-----------------|
|Crouching Acceleration   |0.294            |0.0294         |0.00588        |0.0036015      |0.0007203            |*incompatible*   |
|Walking Acceleration     |0.98             |0.098          |0.0196         |0.012005       |0.002401             |0.049            |
|Sprinting Acceleration   |1.274            |0.1274         |0.02548        |0.0156065      |0.0031213            |0.098            |
|Horizontal Drag          |-                |0.546          |0.91           |0.546          |0.91                 |0.91 *or* 0.34125|

## Base values
+ Crouching acceleration: `0.294`
+ Walking acceleration: `0.98`
+ Sprinting acceleration: `1.274`
+ Sprint jump acceleration towards facing: `0.2`
+ Default ground slipperiness: `0.6`
+ Horizontal velocity conserved to accending tick: `0.91`
+ Jumping vertical acceleration: `0.42`
+ Vertical drag: `0.98`
+ Gravity acceleration: `0.08`

## Values on different states

#### Grounded
`0.1x` acceleration.
+ Horizontal drag: `0.546`
+ Crouching acceleration: `0.0294`
+ Walking acceleration: `0.098`
+ Sprinting acceleration: `0.1274`

#### Airborne
`0.02x` acceleration.
+ Horizontal drag: `0.91`
+ Crouching accerelation: `0.00588`
+ Walking acceleration: `0.0196`
+ Sprinting acceleration: `0.02548`

#### Flying
Flying ignores most movement-effecting block mechanics, reaching top speed of `0.544b/t` while walk-flying and `1.088b/t` with sprint activated.
+ Horizontal drag while accelerating: `0.91`
+ Horizontal drag while not accelerating: `~0.34125`.
+ Crouching accerelation: -
+ Walking acceleration: `0.049`
+ Sprinting acceleration: `0.098`

#### Blocking
This includes eating or drinking, charging weapons, using goat horn or spyglass. Shield blocking excluded, it requires crouching to activate and effects nothing beside that.

`0.35^2 = 0.1225x` acceleration, added the `0.1x` of being grounded. Also includes the further `0.02x` airborne case displayed after the `/`.

+ Crouching accerelation: `0.0036015 / 0.0007203`
+ Walking acceleration: `0.012005 / 0.002401`
+ Sprinting acceleration: `0.0156065 / 0.0031213`