

# Words
Words to implement and notes about them:

* ```#H``` = High level instruction, affects Gcode interpretation
* ```#M``` = Results in motion of X, Y, Z
* ```#T``` = Results in Tool behaviour change

> WARNING: Momentum may cause overshoot and must be compensated for.

> Can likely be handled at the interpreter level when generating motor instructions.

> Changing direction after a short GCode at high speed could be difficult to predict

## ;
Comment, everything after character is ignored till end of line

## G0 ```[X] [Y] [Z]``` ```#M```
Move as fast as possible

## G1 ```[X] [Y] [Z] [F]``` ```#M```
Move at feed rate

## G2 ```[X] [Y] [Z] [I] [J] [K] [F]``` ```#M```
Move at feed rate in clockwise arc
I/J/L = The point in X/Y/Z space from the current X/Y/Z position to maintain a constant distance from

## G3 ```[X] [Y] [Z] [I] [J] [K] [F]``` ```#M```
Move at feed rate in counter-clockwise arc
I/J/L = The point in X/Y/Z space from the current X/Y/Z position to maintain a constant distance from

## G4 ```[P]``` ```#M```
Dwell (pause) for P# milliseconds

## G20 ```#H```
Change units to inches

## G21 ```#H```
Change units to millimeters

## G28 ```#M```
Home
> The head should be homed up before homing the other two axes

## G53 ```[X] [Y] [Z] [F]``` ```#M```
Move at feed rate to absolute coordinates

## G90 ```#H```
Set units to absolute positioning

## G91 ```#H```
Set units to relative positioning

## M0 [S] ```#T #M #H```
Stop

Completes previous moves then stops, shutting down all motors and tools.

No further GCode is processed

## M1 [S] ```#T #M```
Sleep

Completes previous moves then stops, shutting down all motors and tools.

Continues to the next instruction (if available)

## M2 [S] ```#H```
End Program

No further GCode is processed

> The machine may not be in a safe configuration if the tool is still enabled

## M3 [S] ```#T```
Turn on spindle clockwise (right hand rule) and set to S# rpms

## M4 [S] ```#T```
Turn on spindle counter-clockwise (right hand rule) and set to S# rpms

## M5 ```#T```
Turn off spindle

## N# ```#H```
The # is the line number
It is a warning for N# to be presented with a line number different from its actual line number.

# GRBL Commands to be triaged:

  - Tool Length Offset Modes: G43.1, G49
  - Cutter Compensation Modes: G40
  - Coordinate System Modes: G54, G55, G56, G57, G58, G59
  - Control Modes: G61
  - Valid Non-Command Words: F, L, P, R, S, T

# GRBL Commands not implemented:

* G10L2, G10L20 (Set Work Coordinate Offsets)
* Plane Select Modes: G17, G18, G19
* G30 (move to predefined location)
* G28.1, G30.1: Set Pre-Defined Position
* G38.2, G38.3, G38.4, G38.5 Probe workpiece
* G80 Cancel canned motion cycle
* G92 (Coordinate Offset), G92.1 (Clear Coordinate System Offsets)
* Feed Rate Modes: G93, G94 (Set F to be in 1minute / F#, aka a G command should complete in that much time)
* Arc IJK Distance Modes: G91.1
* Coolant Control: M7*, M8, M9
* Program Flow: M30 (exchange pallet shuttles and end the program. Pressing cycle start will start the program at the beginning of the file)