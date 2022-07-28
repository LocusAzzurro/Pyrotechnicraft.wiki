# Firework Orb

* **TAG_String** `Shape` (shape of the explosion, can be `sphere`, `ring`, `burst`, `2d` or `3d`)
* **TAG_Compound** `ShapeData`
    * (Specific tags depending on the shape)
* **TAG_Float** `Force`
* **TAG_Int** `Sparks` (number of sparks, unused for shape type `2d` or `3d`)
* **TAG_Double** `Damage` (amount of damage dealt when this orb is exploded)
* **TAG_Boolean** `Trail` (optional, adds vanilla-like trail effect)
* **TAG_Boolean** `Sparkle` (optional, adds vanilla-like sparkle effect)
* **TAG_List** `Colors`
    * (list of colors expressed as **TAG_Int**)
* **TAG_List** `FadeColors` (optional)
    * (list of colors expressed as **TAG_Int**)
* **TAG_Int** `DisplayColor` (the color of the orb item texture, when omitted defaults to the first color value in `Colors`)

## `ShapeData` Tags
float Jitter
float RotationJitter
boolean Uniform
boolean AbsoluteRotation
float[] Rotations
float Rotation
List Coordinates

# Explosion Pattern
List Coordinates
int cost

# Firework Missile
double Speed
int FlightTime
boolean Homing
int FuseDelay
int BaseColor
int PatternColor
int SparkColor
int HomingDelay

List<Compound> PayloadList [
{boolean IsCustom, Compound Payload},
{boolean IsCustom, Compound Payload},
...
]