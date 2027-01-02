# Scope probe arm

A 3D-printable articulated arm that holds an oscilloscope probe, or two multimeter probes. **One tensioned wire runs through the centre of every ball joint.** Pulled tight, the wire presses each ball into its conical seat and the friction locks the whole arm at once; slacken the wire and every joint moves freely. There are no screws, bearings or springs in the joints: only printed parts, one wire, and a printed screw at the base that tensions it.

This is the **wire pen repo** (working title: wire pen probe stand). Like [freecad-jumper-wire-pen](https://github.com/ionutms/freecad-jumper-wire-pen) it is **one FreeCAD macro that makes every printed part**, designed for FDM printing. The pose panel uses the rotation gizmo of [freecad-wire-harness](https://github.com/ionutms/freecad-wire-harness).

![The start pose: the second arm folded back over the first, the probe standing up beside the base](images/start_pose.png)

> **Size:** the macro, the STEP files and the pictures are the **16 mm version** (16 mm balls, `PRESET = 16`), with a full-size clamp for a probe body of 12 mm ([you can change it](#the-probe)). `PRESET = 0` builds the earlier full-size arm (26 mm balls). See [Size](#size-16-mm-and-full-size).

> **Status:** first test prints made, not yet a working arm. Three things broke and were redesigned or are still open: the slider at the ferrule (redesigned), the clamp screw, which was printed standing up (redesigned to print lying flat), and the ferrules on the wire (still open, see [Known limits](#known-limits)). The newest parts, the table clamp and the multimeter head among them, are checked in FreeCAD only. In FreeCAD 1.1 on Windows every part is a valid single solid, the neutral pose and the start pose have no overlaps, and the wire path is clear of the material. The holding margins are calculated, not measured, and in the worst case they are **below 1** (see [Holding margins](#holding-margins-read-this-before-printing)).

The arm is not fixed: you can [compose your own](#composing-the-arm) from the same parts in the panel, with any number of links and with or without booms. [Both ends](#the-two-ends-of-the-arm) can be swapped too: the arm can start on a [table clamp](#the-table-clamp) or without a base, and it can end in a [head for two multimeter probes](#the-multimeter-head) or in a second tensioner instead of the probe holder.

## The parts

The standard arm with two booms (joint names in brackets):

```
base cup -> M0 -> DC -> M1 -> BOOM 1 -> M2 -> DC2 -> M3 -> BOOM 2 -> M4 -> DC3 -> M5 -> probe holder
  [J0a]    [J0b] [J1a] [J1b]   [T1]    [J2a] [J2b] [J3a] [J3b]  [T2]  [J4a] [J4b] [J5a] [J5b]
```

14 joints. A **J** joint is named after its link: `J3a` is the first ball of M3 (towards the base), `J3b` the second one (towards the probe). It is a ball in a cone seat (tilt up to 25 degrees in any direction, plus spin). A **T** joint is the twist of a boom about its rod, where the near end piece plugs into the far one. Stretched out (the picture below), the probe holder is about 315 mm from the mast (490 mm at full size); folded (the picture above) the arm stands next to the base.

![The arm stretched out (neutral pose)](images/stretched_iso.png)

| # | Part | Printed or bought | How many | Each | What it does |
| --- | --- | --- | --- | --- | --- |
| 1 | Stand base | printed | 1 | 25.7 g | Flat square deck, 80 mm wide and 12.3 mm high, open underneath: the pocket (about 40 cm3) takes the ballast. It holds the stand cup (the first ball seat) and guides the wire round two fixed corners in an open groove, with no bearings. The groove is 2.4 mm wide, so a 2 mm wire lies half sunk in it. |
| 2 | Stand end | printed | 1 | 7.9 g | The tensioner at the base, 76.8 mm tall. It stands on the deck, with two ears in two slots, and carries the slider and the screw. The slider starts at the top, on the screw, with 20 mm of free trough below it for pulling the wire end out and crimping the ferrule (`STAND_EXTRA`); the screw pulls it 13.6 mm (`TRAVEL_MULT`). |
| 3 | Slider | printed | 1 | 2.6 g | Holds the wire-end ferrule at the end of the wire and runs in the stand end, with 0.25 mm of play per side. 28.3 mm long. The ferrule's plastic collar sits in a pocket on a 3 mm floor, with a fillet under it. The front end is rounded to a 45-degree cone. A keyhole opening in one side lets you slide the slider onto the ferrule after crimping. The metal tube of the ferrule runs up the thread bore. Square slots through all four sides save material (`FER_SEAT`, `SLIDER_EXTRA`, `SLIDER_POCKETS`). |
| 4 | Tension screw | printed | 1 | 1.5 g | Printed thread (5.7 mm, 30.4 mm long with the knob) with a knob. Turning it pulls the slider and tensions the wire (151 N); 6.9 mm of thread is on the slider at the start. A 2.3 mm bore right through it, out in the middle of the knob (`FER_SCREW_BORE`, `FER_SCREW_THROUGH`), slides over the metal tube of the ferrule as you tighten. |
| 5 | M link | printed | 6 | 5.2 g | Ball - rod - ball, 36 mm between the ball centres by default (23 .. 73 mm), with stop rings that limit the tilt. 2 mm wall. |
| 6 | DC connector | printed | 3 | 2.5 g | Two cups back to back, 30 mm between the ball centres. |
| 7 | Far end piece | printed | 2 | 5.2 g | The far elbow of a boom: a cup block and a bend for the wire, hollow, with open windows. Its socket takes the rod of the near end piece, and the boom twists there. |
| 8 | Near end piece | printed | 2 | 5.9 g | The near elbow of a boom, with the boom rod built on, so a boom is two printed parts (`ROD_ON_EP`). A boom is 21.5 mm from cup centre to cup centre. |
| 9 | Probe holder | printed | 1 | 11.0 g | The last cup, with a pocket for the wire ferrule and a full-size C-clamp for the body of the probe (12 mm, see [The probe](#the-probe)). A slot splits the arm into two springy legs, so the clamp closes with about a third of the screw force (`PH_SLOT`). The corners at the tabs are filled (`PH_FILL`) and the upper corner of the ring is cut off (`PH_CUT`). The thread of the clamp screw has a small gap at the top, where it hangs over while it prints (`PH_GAP_T`). |
| 10 | Clamp screw | printed | 1 | 1.2 g | Printed screw (6 mm thread, 25 mm long) with two flat sides and a flat handle (18 x 6 mm), 4.2 mm thick. It closes the clamp by hand. It prints lying down, so the pull runs along the plastic lines and not across the layers (`PH_SCREW_FLAT`). |
| 11 | Table clamp | printed | 1, instead of the stand base | 37.2 g | A C-clamp for the edge of a table, 15 to 40 mm thick, with the first ball seat and the place for the stand end on top. See [The table clamp](#the-table-clamp). |
| 12 | Table clamp screw | printed | 1, with the table clamp | 9.1 g | 14 mm thread with two flat sides and a flat handle (28 x 10 mm), 49.3 mm long and 9.9 mm thick. It prints lying down, like the clamp screw (`CLP_SCREW_FLAT`). |
| 13 | Multimeter head | printed | 1, instead of parts 9 and 10 | 10.7 g | The last cup and a fork for the two arms. A window through the front and the back gives access to the end of the wire. See [The multimeter head](#the-multimeter-head). |
| 14 | Multimeter arm, right | printed | 1, with the head | 8.9 g | A gear at the hinge and the clamp of the probe holder, for a probe body of 11 mm. |
| 15 | Multimeter arm, left | printed | 1, with the head | 8.9 g | The same for the other side. Its teeth fit into the gaps of the right arm, so the two arms are not mirror images. |
| 16 | Multimeter screw | printed | 4, with the head | 1.1 g | Printed screw (6 mm thread, 22 mm long) with two flat sides and a flat handle (15 x 6 mm): two are the hinges, two close the clamps. |
| 17 | Wire | bought | about 560 mm | | 2 mm wire or Dyneema string (the macro allows up to 2.09 mm). It runs through every part. |
| 18 | Ferrule | bought | 2 | | At the slider: an insulated wire-end ferrule with a 4 x 4 mm plastic collar, a 1.5 mm metal tube and 14 mm overall (`FER_COLLAR_D`, `FER_COLLAR_L`, `FER_TUBE_D`, `FER_LEN`). In the probe holder: a 3.3 x 3.1 mm crimp ferrule. In the multimeter head: a second insulated wire-end ferrule. |
| 19 | Ballast | bought | | | For the pocket under the base (see [Known limits](#known-limits)). Not needed with the table clamp. |

The quantities are for the standard arm on the stand base. Total printed weight with the default settings: **110.8 g** (411.0 g at full size, not rebuilt with the newer parts) (PETG, 100 % fill). The numbers 1 to 16 are the same in the pictures of the [Printing](#printing) section.

![Top view of the stretched arm](images/stretched_top.png)

## Install and run

1. Install [FreeCAD](https://www.freecad.org/) (1.1 and 26.3 were used).
2. Copy `ProbeStand_OneBoom_Combined.FCMacro` into your FreeCAD macro folder (**Macro > Macros...** shows it; every FreeCAD version has its own).
3. Copy `wire_harness.py` from [freecad-wire-harness](https://github.com/ionutms/freecad-wire-harness) into the same folder. It draws the rotation gizmo. Without it the panel still opens, but the pose can then only be set from the Python console (`CTRL.set_value`).
4. **Macro > Macros...**, pick `ProbeStand_OneBoom_Combined`, **Execute**.

The first run takes one to two minutes. The slow parts (the threaded parts, the base, the holder) are cached in the temporary folder `ProbeStandCache`, keyed by the text of the macro, so later runs take a few seconds. The macro builds the model, prints a report (volumes, masses, wire length, holding margins) in the Report view, and opens the **Probe stand** panel.

Running the macro again builds a new document and replaces the panel; the old model document stays open.

## The panel

<img src="images/panel.png" alt="The Probe stand panel with the slider of the probe, and an arm on the table clamp" width="356">

The **Probe stand** panel docks next to the 3D view. It is not modal: it stays open while you work.

| Control | What it does |
| --- | --- |
| Joint list | One entry per joint (see the table below). The panel opens with **J1b**, the elbow of the standard arm, selected. |
| `<` and `>` | Select the previous or the next joint. |
| Gizmo step | The angle of one arrow-key step, and the snap of a ring drag: 0.1, 0.5, 1, 5, 15 or 45 degrees. |
| Gizmo size | Size of the gizmo in the 3D view, 50 to 300 %. |
| Reset joint | Back to neutral for the selected joint. |
| Reset all | Back to the neutral (stretched) pose. The standard arm starts in `START_POSE`, the folded pose in the first picture, any other arm stretched out; it stays hidden while the macro builds it and is shown once, in that pose. |
| Between the tips | Only with the multimeter head: opens and closes its two arms in the 3D view, as a number or with the slider. It is the real distance between the two tips. |
| Slide | Moves the probe along its clamp in the 3D view: the distance from the clamp to the tip. The probe itself does not change. It stops at the ends of the straight part of the body, or before something would be hit. |
| Slide together | Only with the multimeter head, on at the start: both probes slide together. Turn it off to get **Slide red** and **Slide black**, for two test points at different heights. The line below shows which tip is higher, in the present pose of the arm. |
| Compose the arm | Choose the pieces of the arm and build it (see [Composing the arm](#composing-the-arm)). |
| Export STEP | Asks for a folder and writes one STEP file per printed part into it, turned the way it is printed (see [STEP files](#step-files)). The files do not depend on the pose. |

**Posing.** Pick a joint in the list or click a part in the 3D view, then drag a ring of the gizmo. The gizmo sits on the selected joint: the red and green rings tilt the joint about its two ring axes, the blue ring spins it about the cup axis, and a **T** joint has one ring that twists the boom about its rod. Hold **Shift** for fine steps, press the **arrow keys** for one step of the gizmo step size, press **Esc** to cancel a drag. The status bar and the Report view show the pose of the selected joint, for example `J2b: tilt 12.0 deg toward 90 deg, spin 0.0 deg` (the tilt, the direction it tilts toward, and the spin).

**Collisions.** Every move is checked against the other parts. A turn that would create a new overlap stops at the last clear angle and the status bar says why (`J2b not changed: ...`). Overlaps that already exist in a pose are listed with their volume.

The joints of the standard arm (another arm has its own list, by the same rule):

| Joint | Where it is |
| --- | --- |
| J0a, J0b | M0: first ball in the cup of the base (or of the tensioner, see [The two ends of the arm](#the-two-ends-of-the-arm)), second ball in the connector DC |
| J1a, J1b | M1: first ball in the connector DC, second ball in the near cup of boom 1 |
| T1 | boom 1 twist about its rod |
| J2a, J2b | M2: first ball in the far cup of boom 1, second ball in the connector DC2 |
| J3a, J3b | M3: first ball in the connector DC2, second ball in the near cup of boom 2 |
| T2 | boom 2 twist about its rod |
| J4a, J4b | M4: first ball in the far cup of boom 2, second ball in the connector DC3 |
| J5a, J5b | M5: first ball in the connector DC3, second ball in the cup of the probe holder (or of the multimeter head, or of the second tensioner) |
| S1 | Only with the multimeter head: the distance between the tips. Both arms turn together |

## Composing the arm

The arm is a row of M links. Between two links there is either a DC connector, which goes straight on, or a boom, which is an elbow. The section **Compose the arm** of the panel lists every piece from the base to the probe, with a drawing of the arm above it.

![Three composed arms](images/compose_examples.png)

1. Select a piece in the list, or click it in the drawing. It gets an orange outline there.
2. Change the arm:

| Control | What it does |
| --- | --- |
| + Link | Adds an M link, with a DC connector, after the selected piece. |
| + Boom | Adds a boom, and the M link that follows it, after the selected piece. This works between any two links. |
| Remove | Takes the selected piece out. A link and its connector or boom always go together. |
| Selected | For a connector or a boom: makes it a connector, or a boom, and sets where the arm goes on after the boom: up, front (away from the base, towards -y), down, back, or a diagonal. |
| M length | Length of all M links between the ball centres, in mm of the finished model (23 .. 73 mm; 36 .. 120 mm at full size). |
| Arm start | **base + tensioner** (the default), **tensioner, no base** or **table clamp + tensioner** (see [below](#the-two-ends-of-the-arm)). |
| Arm end | **probe holder** (the default), **multimeter probes** or **second tensioner** (see [below](#the-two-ends-of-the-arm)). |
| Probe body, Guard, Nose, Probe length, Tip to guard | The size of your scope probe (see [The probe](#the-probe)). Shown only when the arm ends in the probe holder. |
| Body, Thickest, Cable end, Guard, Needle, Tip to guard, Probe length, Straight body | The size of your multimeter probes (see [The multimeter head](#the-multimeter-head)). Shown only when the arm ends in the multimeter head. |
| Undo | Back to the arm in the 3D view. |
| Build | Builds the arm (about half a minute to two minutes) and replaces the model in the 3D view. The pose is kept only if just the M length, the arm start, the arm end or the probe changed and the pose is still free of collisions. |

The text under the drawing shows how many parts to print, how far out and how high the probe is, and the length of the wire. The holding margin of the weakest joint appears after **Build**. Pieces that would hit the base, the tensioner, the table or another piece turn red. This quick test is for the stretched arm only; the exact collision test runs on the built model.

An arm can have up to 20 links and 6 booms. All these arms were built in FreeCAD, with valid parts and no overlaps when stretched out (16 mm version):

| Arm, from the base | Printed parts | Wire | Weakest joint |
| --- | --- | --- | --- |
| 2 links, boom up, 1 link | 12 | 328 mm | 0.88 |
| 4 links, no boom | 13 | 360 mm | 0.74 |
| 2 links, boom up, 2 links | 14 | 394 mm | 0.65 |
| standard arm: 2 links, boom front, 2 links, boom front, 2 links | 19 | 561 mm | 0.29 |
| 1 link, boom up, 2 links, boom front, 1 link, boom front, 2 links | 20 | 595 mm | 0.13 |

Each boom costs about half of the wire tension, a link only makes the arm longer: **for an arm that holds well, use links and few booms** (see [Holding margins](#holding-margins-read-this-before-printing)). A single link without a boom does not work on the base: the probe hits it.

A composed arm lasts until you run the macro again. To keep it, set `LINKS`, `DIRS`, `ARM_START` and `ARM_END` at the top of the macro.

### The two ends of the arm

![The same four links with every arm start and arm end: stand base, table clamp or no base; probe holder, multimeter head or second tensioner](images/arm_ends.png)

**Arm start** (`ARM_START`) is what carries the first ball of M0:

- **base + tensioner** (`"base"`, the default): the stand base, with the tensioner beside M0.
- **table clamp + tensioner** (`"clamp"`): a printed clamp on the edge of a table instead of the base, with the tensioner beside M0 as on the base (see [The table clamp](#the-table-clamp)). The wire turns two corners in it too, so the joints hold as well as on the base.
- **tensioner, no base** (`"tensioner"`): the stand end is turned over and its own cup takes the ball. The wire runs straight from the slider into M0. On the base it turns two corners first, and friction takes about half of its tension there (69 N of 151 N are left).

**Arm end** (`ARM_END`) is what sits on the last ball:

- **probe holder** (`"holder"`, the default).
- **multimeter probes** (`"multimeter"`): a head with two arms that open and close together, one for each probe of a multimeter (see [The multimeter head](#the-multimeter-head)).
- **second tensioner** (`"tensioner"`): the stand end, the slider and the tension screw once more, in the place of the probe holder and its clamp screw. The wire can then be pulled from both ends, so the joints near this end hold much better.

The files in `models/` fit every combination. Print the stand base, or the table clamp with its screw, or neither; for multimeter probes print the head, its two arms and four of its screws instead of the probe holder and its clamp screw; for a second tensioner print the stand end, the slider and the tension screw twice. The multimeter head and the second tensioner take a second insulated wire-end ferrule instead of the small crimp ferrule.

| Arm start | Arm end | Standard arm: printed parts | Standard arm: wire | Standard arm: weakest joint | 4 links, no boom: weakest joint |
| --- | --- | --- | --- | --- | --- |
| base + tensioner | probe holder | 19, 110.8 g | 561 mm | J2a 0.29 | J0a 0.74 |
| base + tensioner | second tensioner | 20, 110.6 g | 575 mm | J0a 0.41 | J0a 1.46 |
| table clamp + tensioner | probe holder | 20, 131.5 g | 559 mm | J2a 0.29 | J0a 0.74 |
| table clamp + tensioner | second tensioner | 21, 131.3 g | 572 mm | J0a 0.41 | J0a 1.46 |
| tensioner, no base | probe holder | 18, 85.2 g | 514 mm | J2a 0.63 | J0a 1.63 |
| tensioner, no base | second tensioner | 19, 85.0 g | 528 mm | J2a 0.57 | J0a 1.46 |

With a second tensioner the numbers are for both screws pulled equally tight and for the test weight at the end wall of the second tensioner, which is farther out than the probe.

**Without the base the arm has no foot.** Hold it by the square body of the stand end (13.8 x 16 mm), and leave the knob free to turn and the open side free for the ferrule. The macro has no holder for it yet. The composer and the collision test do not know what you mount it on, so nothing turns red at a table.

### The probe

![The probe in its clamp, with the five sizes](images/probe_dimensions.png)

The macro shows a common passive scope probe in the holder, without its hook, ground lead and cable. It is not printed; the collision test uses it. Measure your probe and set its size in the panel, or at the top of the macro:

| Panel | Setting | Default | Range | What it changes |
| --- | --- | --- | --- | --- |
| Probe body | `PROBE_D0` | 12 mm | 8 to 16 mm | The probe **and the printed probe holder**: the hole of the clamp is 0.2 mm wider than the body, its opening 0.81 times the body (`PH_GAP`). |
| Guard | `PROBE_GUARD` | 20 mm | body + 2 to 30 mm | Only the probe that is shown and tested for collisions. |
| Nose | `PROBE_NOSE` | 5.3 mm | 3 to 12 mm | Only the probe. |
| Probe length | `PROBE_LEN` | 157 mm | tip to guard + 64.5, up to 220 mm | Only the probe: from the tip to the end of the cable boot. |
| Tip to guard | `PROBE_FRONT` | 38.5 mm | 20 to 80 mm | Only the probe: to the back of the finger guard. |

**Sliding the probe:** the clamp can sit anywhere on the straight part of the body, 45 to 83.5 mm from the tip with the default probe. Move it with **Slide** in the panel. `PROBE_OUT` is the place it has when the model is built (45 mm). On the real holder, loosen the clamp screw, slide the probe and tighten the screw again. No printed part changes.

`models/probe_holder.step` is made for a body of 12 mm. For another probe, set the body, press **Build** and use **Export STEP**; the other parts stay the same.

### The multimeter head

![The multimeter head on an arm, and the head with its two arms](images/multimeter_head.png)

Set **Arm end** to **multimeter probes** (`ARM_END = "multimeter"`). The head holds both probes of a multimeter like a pair of compasses: each arm ends in a gear at the hinge, so **both arms always move together** and the tips stay centred under the arm.

![The tips 2, 30 and 90 mm apart](images/multimeter_spread.png)

- **Distance between the tips:** about 1 to 95 mm with the probe of the table below. Then the cable ends come too close to the last link. Set it with **Between the tips** in the panel, or with the ring of joint **S1**.
- **The clamps** are the same as on the probe holder: a ring with two springy legs. Take the clamp screw out (about 4 turns, then pull), push the probe in from the side, put the screw back and tighten it. Do not try to slide the probe in lengthwise: the finger guard is too wide.
- **Sliding the probes:** with a loose clamp screw a probe slides along the straight part of its body, 42 to 63 mm from the clamp to the tip with the default probe. In the panel, **Slide** moves both probes. Turn **Slide together** off to move each one alone, for test points at different heights. **Between the tips** still moves both arms and shows the real distance, and the panel tells you which tip is higher. Further out, the tips also open wider.
- **The hinges** are two of the same screws. Tighten them to lock the distance.
- **The wire end:** pull it out through the window in the front or in the back, crimp the insulated wire-end ferrule on it and push it back in. The collar sits under the cup, and the wire holds it there. The arms can stay in place.
- **Use a short arm.** The head weighs about 32 g, and two probes with the hanging part of their cables perhaps 50 g more (the test weight `MM_WEIGHT`, a guess). Use one boom at most, and tie the cables to the arm:

| Arm, on the stand base | Printed parts | Wire | Weakest joint |
| --- | --- | --- | --- |
| 3 links, no boom | 16 | 305 mm | J0a 0.80 |
| 4 links, no boom | 18 | 371 mm | J0a 0.58 |
| 4 links, no boom, tensioner without base | 17 | 324 mm | J0a 1.27 |
| 2 links, boom front, 2 links | 19 | 405 mm | J2a 0.50 |

![A multimeter probe with its eight sizes](images/multimeter_dimensions.png)

The probes are not printed; the collision test uses them. Measure yours and set the sizes in the panel, or at the top of the macro:

<img src="images/panel_multimeter.png" alt="The panel with the multimeter head: Between the tips, the sliders of the two probes, and the sizes of the probe" width="356">

| Panel | Setting | Default | Range | What it changes |
| --- | --- | --- | --- | --- |
| Body | `MM_D` | 11 mm | 8 to 16 mm | The probes **and the printed arms and screws**. Measure it just behind the finger guard, where the clamp sits. The hole is 0.2 mm wider. |
| Thickest | `MM_THICK` | 13 mm | body to 20 mm | The thickest place of the body, above the clamp. Only the probes. |
| Cable end | `MM_END` | 9 mm | 3 mm to thickest | Only the probes. This end limits how wide the arms can open. |
| Guard | `MM_GUARD` | 21 mm | body + 1 to 30 mm | Only the probes. |
| Needle | `MM_NEEDLE` | 17 mm | 3 to 40 mm | Only the probes. |
| Tip to guard | `MM_FRONT` | 41 mm | needle + 9 to 75 mm | Only the probes: to the back of the guard. The clamp sits behind it. |
| Probe length | `MM_LEN` | 138 mm | tip to guard + straight body + 14, up to 220 mm | Only the probes: to the end of the body. |
| Straight body | `MM_STRAIGHT` | 40 mm | 20 to 100 mm | Only the probes: from the guard to where the body gets thicker. It sets how far the probes can slide. |

`MM_OUT` is the place of the clamps when the model is built: 45 mm from the clamp to the tip.

The defaults are estimates for a common probe, not measured ones. The four `models/multimeter_*.step` files are made for a body of 11 mm. For another probe, set the body, press **Build** and use **Export STEP**. The head stays the same.

### The table clamp

![The arm on the table clamp, the clamp from the front and from the side](images/table_clamp.png)

Set **Arm start** to **table clamp + tensioner** (`ARM_START = "clamp"`). The clamp replaces the stand base and its ballast: the arm stands at the edge of the table, and the tensioner stands just outside the edge.

| What the table needs | Size |
| --- | --- |
| Thickness | 15 to 40 mm (`TABLE_MIN`, `TABLE_MAX`) |
| Flat space on top, from the edge | 40 mm |
| Flat space below, from the edge | 31 mm |
| Free height below the table, for the screw and its handle | about 50 mm |

- For a table thinner than 15 mm, put a piece of wood between the screw and the table. A thin piece under the tip of the screw also protects a soft table.
- The wire comes down out of the first cup, runs along the underside of the upper jaw and turns up into the tensioner. The channel is open from below, and a round groove in the inner face of the back leads down from the hole of the tensioner, so the wire is easy to reach. **Thread the wire before you put the clamp on the table.**
- The arcs in the sides and the three square holes in the back save material. The clamp is the same on both sides, so either side can lie on the bed.
- The collision test knows the table: a move that would push the arm into it is stopped. The macro draws only a piece of the table (`TABLE_T` thick), but it tests against the whole top.
- The size of the table and of the clamp screw does not change with `PRESET`.

For one table only, lower `TABLE_MAX`: the clamp and its screw get shorter, stiffer and lighter (up to 30 mm: 34.4 + 7.7 g instead of 37.2 + 9.1 g).

## Settings

All settings are plain variables at the top of the macro.

| Setting | Default | Meaning |
| --- | --- | --- |
| `PRESET` | 16 | 16 = the 16 mm version; 0 = the full-size design (26 mm balls). See [Size](#size-16-mm-and-full-size). |
| `BALL_D` | 26 (16 with `PRESET = 16`) | Ball diameter of the finished model; everything scales with it, except the wire hole (`WIRE_HOLE`) and the probe clamp (`PROBE_FINISHED`). |
| `STAND_EXTRA` | 20 | Free trough below the slider at the start (mm): room to pull the wire end out and crimp the ferrule. The wire is that much longer. |
| `SLIDER_EXTRA` | 10 | The slider (its thread) and the tension screw are this many mm longer: 6.9 mm of thread on the slider at the start instead of 3.7. |
| `TRAVEL_MULT` | 2 | Travel of the slider, times the original (6.8 mm at 16 mm): 13.6 mm. The stand end grows by all three (76.8 mm tall). |
| `TE_CONE_ROOF` | True | The end of the trough next to the cup is a 45-degree cone (a funnel to the wire hole) instead of a vault with a flat top: nothing to bridge. |
| `FER_SEAT` | True | Slider for an insulated wire-end ferrule. The collar sits in a pocket with `FER_PLAY` of play on a `FER_FLOOR` (3 mm) floor with a `FER_FILLET` (0.6 mm) fillet. The keyhole side opening faces the `TIP_SLOT` side, the front end is a 45-degree cone, and the screw has a `FER_SCREW_BORE` (2.3 mm) bore for the metal tube, right through it with `FER_SCREW_THROUGH`. The body has `SLIDER_PLAY` (0.25 mm) of play per side. False = the old seat for a small crimp ferrule on a thin ledge, which broke. |
| `FER_COLLAR_D`, `FER_COLLAR_L`, `FER_TUBE_D`, `FER_LEN` | 4, 4, 1.5, 14 | Size of your ferrule in finished mm: collar diameter and length, tube diameter, overall length. |
| `SLIDER_POCKETS` | True | Square slots (turned 45 degrees: no overhang) through all four sides of the slider and its threaded bore; the slots of two opposite sides sit between those of the other two. |
| `STAND_D` | 0 | Build the stand (base, stand end, slider, tension screw) as for balls of this diameter, so that it stays printable on a small arm; the cup of the base is still cut for the arm's ball. 0 = `BALL_D`. Not used when a tensioner sits on a ball of the arm. |
| `PROBE_D0`, `PROBE_GUARD`, `PROBE_NOSE`, `PROBE_LEN`, `PROBE_FRONT`, `PROBE_OUT` | 12, 20, 5.3, 157, 38.5, 45 | The probe, in finished mm (see [The probe](#the-probe)). Only `PROBE_D0` changes a printed part. |
| `PROBE_FINISHED` | True | The probe clamp keeps its real size at any `BALL_D`. |
| `ROD_ON_EP` | True | The boom rod is part of the near end piece: two parts per boom. False = a separate rod and two equal end pieces. A long rod (`BOOM_L` more than 40) is always separate. |
| `ROD_TIP_SLIM` | 0.25 | The round tip of the boom rod is this much thinner in diameter (finished mm): 0.25 mm of play per side in the socket. 0 gives the tighter fit of the first version (0.12 mm). |
| `PH_SLOT`, `PH_SLOT_X`, `PH_SLOT_R` | 3.5, 5.2, 2.5 | Slot along the arm of the probe holder: its width (0 = none), the distance of its end from the wire axis, and the rounding where it opens into the clamp. |
| `PH_FILL`, `PH_CUT` | True, 9 | Fill the corners between the ring and the tabs; length of the sloped cut on the upper corner of the ring (0 = none). |
| `PH_SCREW_FLAT`, `PH_HANDLE_W`, `PH_HANDLE_L` | True, 18, 6 | Clamp screw with two flat sides, printed lying down, and the size of its handle. False = the old screw with a round knob, printed standing. |
| `LINKS` | (2, 2, 2) | The arm: number of M links in each section, from the base on. A DC connector sits between two links of a section, a boom between two sections. `(4,)` is an arm of four links without a boom. |
| `DIRS` | (90, 90) | One direction per boom, in degrees about the rod axis: where the arm goes on after it (0 = up, 90 = front, towards -y, 180 = down, 270 = back). Always one entry less than `LINKS`. |
| `ARM_START` | "base" | What carries the first ball: "base", "clamp" (the [table clamp](#the-table-clamp)) or "tensioner" (no base). See [The two ends of the arm](#the-two-ends-of-the-arm). |
| `ARM_END` | "holder" | What sits on the last ball: "holder" (the probe holder), "multimeter" (the [multimeter head](#the-multimeter-head)) or "tensioner" (a second tensioner). |
| `MM_D`, `MM_THICK`, `MM_END`, `MM_GUARD`, `MM_NEEDLE`, `MM_FRONT`, `MM_LEN`, `MM_STRAIGHT`, `MM_OUT` | 11, 13, 9, 21, 17, 41, 138, 40, 45 | The multimeter probes, in finished mm (see [The multimeter head](#the-multimeter-head)). Only `MM_D` changes printed parts. |
| `MM_TIPS`, `MM_WEIGHT` | 30, 50 | Multimeter head: distance between the tips in the neutral pose (mm), and the test weight for the holding margins (g). |
| `PH_GAP_T`, `MM_GAP_T` | 40, 40 | Gap at the top of the threads in the probe holder and in the multimeter head and its arms, in degrees: what sags there while it prints does not touch the screw. 0 = none. |
| `TABLE_MIN`, `TABLE_MAX` | 15, 40 | Table clamp: the thinnest and the thickest table it fits (mm). |
| `TABLE_T` | 25 | Thickness of the table that is shown with the clamp (mm). It does not change the clamp. |
| `CLP_JAW` | 10 | Thickness of the lower jaw, which is the length of its thread (finished mm). |
| `CLP_SCREW_FLAT`, `CLP_HANDLE_W`, `CLP_HANDLE_H` | True, 28, 10 | Table clamp screw with two flat sides, printed lying down, and the size of its handle (finished mm). False = a round screw with a knob, printed standing. |
| `CLP_WAIST`, `CLP_JAW_ARC`, `CLP_ARCS`, `CLP_ARC_D` | 7.3, 6.5, 2, 6 | Table clamp: depth of the arcs in the sides of the upper jaw and of the lower jaw, number and depth of the arcs in the back. 0 = none. These and the next two are in design mm: times 0.615 for the 16 mm version. |
| `CLP_RH`, `CLP_GROOVE` | 7.3, 9.75 | Table clamp: half the diagonal of the holes in the back (0 = none), and the radius of the groove for the wire. |
| `M_LEN` | 36 mm (55 at full size) | Ball-centre distance of the M links (M length in the panel). |
| `WIRE_THICK`, `WIRE_T` | 2.5, 400 | Wire diameter (mm) and tension (N, full size). The macro limits the wire to what the ball allows (2.09 mm at 16 mm) and scales the tension (151 N). |
| `START_POSE` | T1 68.125 (60 on the table clamp), T2 180 | Pose at start; `{}` = all joints neutral. A pose that collides is dropped. |
| `OPEN_PANEL`, `RUN_CHECKS` | True, True | Open the panel; print the report and the holding margins. |
| `COLORS` | grey, teal, yellow | Colours of the parts in the 3D view and in the drawing of the panel, one `#rrggbb` value per kind of part. The STEP files have no colours. |

## Printing

![The sixteen printed parts in print orientation](images/print_orientation.png)

The pictures are not to scale. The numbers are the part numbers of the table above. The M link and the DC connector stand on their axis (a ball or a rim on the bed), both end pieces stand on the rim of their cup, the clamp screw and the table clamp screw lie on one of their flat sides, the table clamp lies on its side, the multimeter head stands on its fork with the cup up, its arms stand on the lower face of their clamp, its screws lie on a flat side, and the base prints upside down with the deck on the bed.

Print the parts in this number at the default settings: 1 stand base, 1 stand end, 1 slider, 1 tension screw, 6 M links, 3 DC connectors, 2 far end pieces, 2 near end pieces, 1 probe holder, 1 clamp screw. With the table clamp, print 1 table clamp and 1 table clamp screw instead of the stand base. With the multimeter head, print 1 head, 1 right arm, 1 left arm and 4 multimeter screws instead of the probe holder and the clamp screw. For another arm the panel shows the numbers, and the console prints them when you press **Export STEP**.

The macro is shaped for printing (45-degree cones and fillets, teardrop holes, hexagonal windows with a 45-degree roof), but **not every part is free of overhangs**. This table was measured on the full-size STEP files in the print orientation of the picture (the 16 mm parts have the same shapes; the areas are about 0.38 times these): the area of the faces that face down and are more than 46 degrees from vertical, without the face on the bed. "Flat" means part of that area is flat roofs, which print as short bridges.

| # | Part | Stands on | Overhang (mm2) |
| --- | --- | --- | --- |
| 1 | Stand base | the deck (upside down) | 39 (20 flat) |
| 2 | Stand end | its end wall, cup up | 45-degree roofs only: the trough now ends in a 45-degree cone next to the cup (`TE_CONE_ROOF`; the old flat 213 mm2 are gone) |
| 3 | Slider | its rear face (thread mouth down, round end up) | about 13 at 16 mm (8 flat: the roof of the collar pocket, a 4.4 mm bridge) |
| 4 | Tension screw | its knob, thread up | 0 |
| 5 | M link | one ball | 308 (the lower ball, a sphere) |
| 6 | DC connector | a cup rim | 6 (flat) |
| 7 | Far end piece | the rim of its cup | about 1 at 16 mm (0 flat): pointed windows, socket and wire hole, and a 45-degree wedge under the elbow |
| 8 | Near end piece | the rim of its cup | about 5 at 16 mm (2 flat): a 0.45 mm lip under the rod tip |
| 9 | Probe holder | its bed face, cup up | about 25 at 16 mm (8 flat); the slot and the cut add none, the gap in the thread adds about 10 |
| 10 | Clamp screw | one of its flat sides | about 5 at 16 mm (0 flat) |
| 11 | Table clamp | its side | about 975 at 16 mm (153 flat): the arcs, which print as low arches, and the upper half of the round holes, the cup and the thread |
| 12 | Table clamp screw | one of its flat sides | about 19 at 16 mm (2 flat) |
| 13 | Multimeter head | its fork, cup up | about 76 at 16 mm (49 flat: the top of the window, a 4.4 mm bridge) |
| 14, 15 | Multimeter arms | the lower face of the clamp | about 54 and 61 at 16 mm (6 flat): the upper edge of the screw holes and the lowest teeth |
| 16 | Multimeter screw | one of its flat sides | about 5 at 16 mm (0 flat) |

The M link balls and the stand end are the parts that may need support or a good bridging profile. The two end pieces are made to print without supports: switch them off there, because leftovers in the socket would stop the boom from turning. The M link touches the bed with a single point, so use a brim or supports under its lower ball.

- The slider and the tension screw take the full wire tension (151 N; 400 N at full size). Print them with many walls and full infill. If the tension screw breaks, print it lying down with 100 % infill.
- Print the clamp screw with at least 5 walls, so that the plastic lines run along the thread. A brim helps: only a narrow strip of the thread touches the bed.
- The table clamp is made to print without supports: the arches are low, and what hangs over in the cup and in the thread is 0.4 mm deeper, so that the ball and the screw do not touch it. Use 6 walls and 20 % infill (about 28 g and 2 h 10 min in a slicer; with 4 walls 23 g and 1 h 50 min).
- PETG, 0.2 mm layers and 4 walls were assumed for all masses and strength estimates.
- Overhangs were measured on the models, not tested on a printer.

To get files for other settings, change them in the macro, run it and press **Export STEP**.

## STEP files

The `models/` folder has a STEP file for each printed part, made at the default sizes (the 16 mm version, the probe holder for a probe body of 12 mm, the multimeter arms for a body of 11 mm, the table clamp for tables of 15 to 40 mm) and turned the way the part is printed (see the picture in the Printing section). The parts are the same for every composed arm with the default M length; only the number to print changes. The files do not include the wire, the ferrules or the stand-in probe, which are not printed.

| File | Part | How many to print | Size when printed (mm) |
| --- | --- | --- | --- |
| `models/stand_base.step` | 1 Stand base | 1 | 80.0 x 85.5 x 12.3 |
| `models/stand_end.step` | 2 Stand end | 1 | 19.2 x 22.3 x 76.8 |
| `models/slider.step` | 3 Slider | 1 | 10.6 x 11.8 x 28.3 |
| `models/tension_screw.step` | 4 Tension screw | 1 | 13.3 x 13.3 x 30.4 |
| `models/m_link.step` | 5 M link | 6 | 18.2 x 18.2 x 49.4 |
| `models/dc_connector.step` | 6 DC connector | 3 | 19.2 x 19.2 x 24.6 |
| `models/end_piece.step` | 7 Far end piece | 2 | 19.4 x 19.2 x 29.5 |
| `models/end_piece_rod.step` | 8 Near end piece | 2 | 25.2 x 19.2 x 29.5 |
| `models/probe_holder.step` | 9 Probe holder | 1 | 54.2 x 21.7 x 24.2 |
| `models/clamp_screw.step` | 10 Clamp screw | 1 | 18 x 31 x 4.2 |
| `models/table_clamp.step` | 11 Table clamp | 1, instead of the stand base | 52.3 x 65.1 x 28.0 |
| `models/table_clamp_screw.step` | 12 Table clamp screw | 1, with the table clamp | 28.0 x 49.3 x 9.9 |
| `models/multimeter_head.step` | 13 Multimeter head | 1, instead of parts 9 and 10 | 34.0 x 19.2 x 49.9 |
| `models/multimeter_arm_right.step` | 14 Multimeter arm, right | 1, with the head | 53.8 x 20.9 x 19.7 |
| `models/multimeter_arm_left.step` | 15 Multimeter arm, left | 1, with the head | 53.7 x 20.9 x 19.2 |
| `models/multimeter_screw.step` | 16 Multimeter screw | 4, with the head | 15.0 x 28.0 x 4.3 |

Many slicers (PrusaSlicer, for example) open STEP files directly; for other slicers, convert the file to STL. These files only fit the default sizes. For other sizes, run the macro and press **Export STEP**.

To make the files without the panel, run this in the FreeCAD Python console; it builds the model without the panel and writes the folder:

```python
import os
mac = os.path.join(App.getUserMacroDir(True), "ProbeStand_OneBoom_Combined.FCMacro")
src = open(mac, encoding="utf-8").read().replace("OPEN_PANEL = True", "OPEN_PANEL = False").replace("RUN_CHECKS = True", "RUN_CHECKS = False")
ns = {"__name__": "__main__", "__file__": mac}
exec(compile(src, mac, "exec"), ns)
ns["export_step"](r"C:\path\to\models")
```

This writes the parts of the arm that is set at the top of the macro. For the two files of the table clamp, add `"PS_OVERRIDE": {"ARM_START": "clamp"}` to `ns`, and for the four files of the multimeter head `"PS_OVERRIDE": {"ARM_END": "multimeter"}`.

## Shopping list

- About 560 mm of 2 mm wire or Dyneema string (at most 2.09 mm), for the standard arm. The macro cuts the wire at 561 mm (549 mm of path plus 12 mm for the crimps); the wire can be a little longer for the knob.
- One insulated wire-end ferrule for the slider: 4 mm collar, 4 mm long, 1.5 mm tube, 14 mm overall (set your own size with `FER_COLLAR_D`, `FER_COLLAR_L`, `FER_TUBE_D`, `FER_LEN`).
- One crimp ferrule for the probe holder, about 3.3 mm outside diameter and 3.1 mm long. The multimeter head takes a second insulated wire-end ferrule instead.
- Ballast for the pocket under the base (not with the table clamp): steel shot set in epoxy, steel discs or lead sheet. See [Known limits](#known-limits) for how much.
- An oscilloscope probe with a 12 mm body, or another one from 8 to 16 mm (see [The probe](#the-probe)). Measure it before you print the probe holder. For the multimeter head: two multimeter probes with a body of 8 to 16 mm.
- Optional: PTFE tape in the channel of the wire guide in the base or in the table clamp, to lower the friction.

## Fitting the ferrule and tensioning

The slider is made for an insulated wire-end ferrule: a plastic collar with a metal tube. The collar sits in a pocket on the slider's 3 mm floor. The metal tube runs up the thread bore and into a bore in the tip of the tension screw.

1. Thread the wire through the arm and up through the hole of the stand end, so that its end comes out in the free trough below the slider.
2. Turn the knob back until the slider is at its loosest, or take the slider off the screw.
3. Pull the wire end out of the trough, then crimp the ferrule on it: the plastic collar towards the arm, the metal tube at the wire end.
4. Slide the slider onto the ferrule from the side, through the keyhole opening: the wire goes into the narrow slot in the floor, the collar into the pocket, the tube into the rectangular slot above it (as wide as the pocket).
5. Drop the slider into the trough with the opening towards the open side, and turn it onto the screw.
6. Turn the knob clockwise (seen from the knob) until the joints lock. The screw slides over the metal tube as it pulls the slider up.

On the table clamp the steps are the same; thread the wire through the clamp before it goes on the table. Without the base they are the same too: the wire goes from M0 straight through the cup of the stand end into the trough. A second tensioner is fitted in the same way at the other end of the wire. On the multimeter head, fit the other end first: pull the wire out through the window, crimp the ferrule with the collar towards the arm, and push it up under the cup.

Set `FER_COLLAR_D`, `FER_COLLAR_L`, `FER_TUBE_D` and `FER_LEN` to the size of your ferrules if they differ from 4, 4, 1.5 and 14 mm.

## Holding margins (read this before printing)

For every joint the macro compares the holding torque of the wire friction with the load torque: a probe (37.9 g at 16 mm, the 100 g full-size test weight scaled like the forces), 1 N pushes down and sideways at the probe tip, and the weight of everything beyond the joint. It takes 4000 random poses with every ball tilted up to its limit and keeps the worst. A margin below 1 means that in the worst of those poses the joint may slip. With the default two-boom arm:

| Joint | J0a | J0b | J1a | J1b | J2a | J2b | J3a | J3b | J4a | J4b | J5a | J5b |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Margin, 16 mm | 0.44 | 0.47 | 0.51 | 0.54 | 0.29 | 0.33 | 0.38 | 0.46 | 0.29 | 0.40 | 0.56 | 1.03 |
| Margin, 16 mm, second tensioner | 0.41 | 0.44 | 0.47 | 0.50 | 0.57 | 0.65 | 0.74 | 0.87 | 2.56 | 3.26 | 4.20 | 6.28 |
| Margin, 16 mm, no base | 0.96 | 1.03 | 1.11 | 1.19 | 0.63 | 0.73 | 0.83 | 1.01 | 0.65 | 0.87 | 1.22 | 2.25 |
| Margin, 16 mm, no base, second tensioner | 0.89 | 0.96 | 1.03 | 1.10 | 0.57 | 0.65 | 0.74 | 0.87 | 2.56 | 3.26 | 4.20 | 6.28 |
| Margin, full size | 0.48 | 0.52 | 0.57 | 0.64 | 0.34 | 0.40 | 0.48 | 0.60 | 0.45 | 0.65 | 0.98 | 1.60 |

On the table clamp the margins are the same as on the base. The macro prints this table (with the torques) in the FreeCAD Report view every time it runs.

With one boom and the same links (2, boom up, 2) the worst joint, J2a, has 0.65 instead of 0.29. Each boom costs about half of the wire tension (0.456: the wire rubs in the two bends of the end pieces), and the load arm of the probe grows from 267 mm to 492 mm (full size). What helps: less friction in the bends (a PTFE tube or a lubricated wire: `MU_W` 0.10 gives 0.73 per boom instead of 0.456), TPU seats, a lighter probe, shorter M links, or a folded pose. The wire friction is an assumption (`MU_W` = 0.25), so real numbers need a print test.

## Size (16 mm and full size)

The macro builds the **16 mm version** by default (`PRESET = 16`). `PRESET = 0` builds the earlier full-size design; **Build** in the panel keeps the size.

| | 16 mm (`PRESET = 16`, default) | Full size (`PRESET = 0`) |
| --- | --- | --- |
| Ball | 16 mm | 26 mm |
| Wire | 2.09 mm, 151 N | 2.5 mm, 400 N |
| M links | 36 mm between the ball centres, 2 mm wall | 55 mm, 2 mm wall |
| Probe clamp | full size, 12 mm probe | 12 mm probe |
| Printed | 110.8 g | 411.0 g (before the newer parts) |
| Worst holding margin | J2a 0.29 (37.9 g at the tip) | J2a 0.34 (100 g at the tip) |

The 16 mm version is the full-size design scaled to 0.615, with walls of at least 2 mm where the scaled design got thin: the M link (8.3 mm outside, 4.3 mm hole), the lip at the mouth of the rod socket in the far end piece (rod flange 11.1 mm), the end piece cavity (2.15 mm) and the rod stub. The probe clamp and its screw keep their full size (`PROBE_FINISHED`). In FreeCAD 1.1 every part is a valid single solid and the neutral and start poses have no overlaps. **Not** checked: the wire path at full tilt, the newest parts in a real print.

The holding grip falls roughly with the cube of the ball size, so the 16 mm arm holds a little less well than the full-size one (see [Holding margins](#holding-margins-read-this-before-printing)). TPU seats, shorter links or a folded pose help.

## Known limits

- Only partly test-printed, and not tested with a real probe.
- **The wire ends are not solved yet.** In the test the ferrules broke under the wire tension. Wire-end ferrules are made to hold strands in a terminal, not to take a pull of 151 N. Better candidates are a stopper knot against a washer (string) or a crimped metal stop sleeve (steel wire). Rubber under the knob, to give the wire some elasticity, is being tried.
- The arm without the base and the arm with a second tensioner are checked in FreeCAD only, not printed. Without the base you need a holder of your own.
- The table clamp is checked in FreeCAD and in a simulation only, not printed. With its screw pulling 300 N (very tight for a printed screw turned by hand), the simulation gives a pull of 28 MPa and a pressure of 40 MPa in PETG with 6 walls and 20 % infill, and 33 and 48 MPa with 4 walls. PETG takes about 45 to 50 MPa, so 4 walls leave little reserve. Print one and test it before you trust it with a probe over your circuit. Plastic also gives way slowly: tighten the screw again after a while.
- The multimeter head is checked in FreeCAD and in a simulation only, not printed. Pushing a probe into a clamp opens it by 2.1 mm with about 10 N; the simulation gives 14 MPa there, and 12 MPa for the probe holder (PETG takes about 45 to 50 MPa). The weight of the probes with their cables is a guess.
- Not every part prints without support (see the overhang table in the Printing section).
- Ballast: the 0.4 kg named in the macro was worked out for the full-size arm with one boom (100 g at 267 mm); for the full-size stretched two-boom arm a rough estimate is 1.5 to 2 kg. The 16 mm arm reaches about 315 mm and needs less; it was not worked out. Use the table clamp instead of the base, clamp the base to the table, or fill the pocket with steel shot in epoxy or steel discs. The folded start pose needs much less.
- In the start pose on the stand base the lower elbow of the folded arm is 6.3 mm below the underside of the base, beside it. This is only how the model is shown; on a table the arm has to be folded less. On the table clamp the start pose stays 2.9 mm above the table.
- The numbers for the slotted probe holder (13.4 N before and 4.1 N now to close the clamp by 1 mm; 0.013 mm sideways for 1 N on the probe) come from a simulation with a typical stiffness of PETG, not from a test.
- At 16 mm the straight wire path of the standard arm was checked from the base to the probe holder and is clear of the material everywhere. The full-size version was not rechecked.
- The 16 mm version is built and checked in FreeCAD only (see [Size](#size-16-mm-and-full-size)).
- The new slider (`FER_SEAT`) is checked in FreeCAD only. Its floor is 3 mm instead of 0.9 mm, so for the same pull the bending stress there should be about ten times lower; that is a hand estimate, not a test. Print one and pull-test it before relying on it. The keyhole opening faces the open side of the trough (`TIP_SLOT = 1`): only the wire tension and the wire hole of the stand end keep the ferrule centred.
- The probe holder still has the pocket for the small 3.3 x 3.1 mm crimp ferrule. An insulated wire-end ferrule does not fit there (it does in the multimeter head).
- The red marks of the composer are a quick test of the stretched arm. After folding a new arm, check the pose with the gizmo: it stops at a collision.
- The collision test uses FreeCAD boolean operations and is slow in some blocked poses. The parts of one boom are never tested against each other: they only turn about their common axis, and the boolean operation between them froze FreeCAD at some twist angles. For the two-part boom, a separate check at twelve twist angles found no overlap.

## Files

| File | What it is |
| --- | --- |
| `ProbeStand_OneBoom_Combined.FCMacro` | The macro: parameters, every part, the wire path, the pose panel with the composer, the collision test, the holding margins and the STEP and STL export. The header of the file explains the design decisions (its older notes use earlier setting and joint names). |
| `models/` | STEP files of all sixteen printed parts at the default sizes (16 mm version). |
| `images/` | The pictures used in this README. |
| `LICENSE` | The MIT license. |

## License

MIT, see `LICENSE`.
