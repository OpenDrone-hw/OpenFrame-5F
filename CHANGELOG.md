# OpenFrame-5F changelog

Each revision is a named version in the Onshape document OpenDrone-V2,
workspace 5", exported once to `releases/<rev>/` (STEP per part, drawing PDF,
`manifest.json` with SHA-256 per file). Onshape is the source for geometry and
for every count below unless a row says otherwise.

```mermaid
flowchart LR
  R1["rev1<br/>2026-07-05<br/>first CNC samples"] --> R2["rev2<br/>2026-10-20<br/>handoff rev F and G"] --> R3["rev2.2<br/>2026-10-24<br/>final CNC and hardware"] --> R4["rev2.3<br/>2026-12-12<br/>TPU as printed"]
```

| Rev | Onshape version | Microversion | State of | Used for |
|---|---|---|---|---|
| rev1 | `OpenFrame-5F rev1` | `cf22b54cac77cb39826ba49c` | 2026-07-05 17:21 UTC | the first CNC sample frames, cut from these files |
| rev2 | `OpenFrame-5F rev2` | `37189c0adbdf9f2badcc886d` | 2026-10-20 | quoted for the first production frame batch, not ordered on 2026-10-24 (handoff packages rev F and rev G, the 5" parts are the same in both) |
| rev2.2 | `fixed and standardised` (branch `5in-fixes`) | `87dee3a021abd49e11b659d6` | 2026-10-24 10:54 UTC | final CNC carbon, CNC aluminium and bought hardware. [`releases/rev2.2/`](releases/rev2.2) |
| rev2.3 | `OpenFrame-5F rev2.3` (branch `reviewer units 5in`) | not recorded (browser export) | 2026-12-12 | TPU parts as printed for the reviewer kits. [`releases/rev2.3/`](releases/rev2.3) |

rev1 is the only revision produced so far. rev2.x is the next production: rev2 (handoff packages rev F and G) and rev2.2, the final CNC parts and hardware. There is no 5" rev2.1: the numbers follow the 3", so a frame set has one revision.

## rev2.2 kit hardware, 2026-12-15

The production hardware kit changes from the rev2.2 list below; the Onshape
model and `releases/rev2.2/` are unchanged and still show M3x20.
[`bom.csv`](bom.csv) and the README give the kit sizes.

| Change from rev2.2 | Detail |
|---|---|
| Stack | ISO 4762 M3x22 with the thin nylon lock nut (was M3x20), founder 2026-12-12: the FC and ESC sat too close at the USB port. Stan decided on 2026-12-14 to keep M3x22 although 22 mm is a non-standard length |
| Grommets | not in the frame hardware bag: they ship with the boards |
| Nylon patch | on every frame screw except the stack screws (thin nylon lock nuts), the camera pivots and the countersunk screws (Stan, 2026-12-15). Screws with TPU under the head are patched: the 2 antenna mount M3x6 and the bumper M3x8 gain a patch, so the bag has one M3x6 kind (18 + 2 spares) and 39 screws in 5 kinds (was 41 in 6) |

## rev2.3

The TPU parts as printed for the reviewer kits (founder, 2026-12-12). Onshape
version `OpenFrame-5F rev2.3` of the branch `reviewer units 5in`, exported through the
browser. Geometry compared with rev2.2 (STEP, 2026-12-12): every CNC carbon,
CNC aluminium and bought part is unchanged.

| Change from rev2.2 | Detail |
|---|---|
| Cam-Mount-L/R | lip along one edge and a second slot; volume 1.45 to 1.86 cm3 |
| Bumper | small change; volume 6.80 to 6.83 cm3 |
| bando boot | new TPU part |
| VTX-Mount, anti-slip pad | not in this version's frame Part Studio; the rev2.2 exports apply |

## rev2.2

The final state of every CNC carbon part, both CNC aluminium camera side
plates and the bought hardware (founder, 2026-10-24). The printed TPU parts
are preliminary: they fit the DJI O4 Pro only and will change for more video
systems. Shipped TPU colours are black and PCB green, as in the CAD. The aluminium
camera side plates are anodised Pantone 7549 C (gold).

Made by the founder as version `fixed and standardised` of the Onshape branch
`5in-fixes` (from rev2). Geometry compared with rev2 / handoff packages rev F
and G (STEP, 2026-10-24): cross and bottom plate unchanged.

| Change from rev2 | Detail |
|---|---|
| Top plate | holes added for future GPS mounts (GPS cut-out 14.4 x 7.0 mm in the rev2.2 specification) |
| Arm | motor centre bore Ø6.0 becomes Ø7.0 (founder) |
| Middle plate | the one Ø4.6 M3 insert hole becomes Ø4.5 like the other six. Superseded by the nut holes of the handoff package rev2.2 (below) |
| Camera side plates (Standoff-L/R) | M3 tap drill Ø2.6 becomes Ø2.5 (the spec value) |
| Arm screws | ISO 7380-1 M4x12: bottom plate 3.0 + arm 6.0 + middle plate 3.0 = 12.0 mm, so the tip ends at the top face of the middle plate (flush with the M4-0 nut head), 2.4 mm under the ESC. An M4x14 would end 0.37 mm under the ESC board. Checked on 2026-10-24 against the provisional 2.4 mm insert; the result does not depend on the insert length, only on the stack |
| Stack | ISO 4762 M3x20 with an ISO 10511 thin nylon lock nut on top (was a button head M3x22 into the inserts). Uncompressed, the M3x20 tip ends 0.9 mm below the top of the nut; the rubber grommets compress when the stack is tightened, so the length stays (founder) |
| M3x6 for most screws | standoff ends, camera side plates and AirTag mount: 3.0 to 3.5 mm of thread (founder, after building a 5" rev1). The doubled M3x6 + M3x8 in 6 holes are gone |
| Bumper | the two rear bottom side plate holes take an M3x6 without the bumper and an M3x8 with it; both are modelled and both ship |
| Imported screws | the `Volumenkörper1` STEP bodies replaced by Onshape standard content |
| Screw finish | every frame screw steel class 12.9, black. Nylon patch on the arm, centre, camera side plate and standoff screws; none on the stack screws or on screws with TPU under the head |
| Parts | `18mmx4mm` renamed `Standoff M3 F-F 20 OD5` (bought, 7075); `softmount m2` renamed `Grommet M3`; Part Studio `Insert M3 (provisional)` added (the nuts are settled since, below) |

Handoff package rev2.2 (sent to the suppliers 2026-10-25), settled after the checks above:

| Item | Value |
|---|---|
| Middle plate nuts | self-clinching, 304 stainless, pressed in by the carbon supplier from the top face. 7 x M3-0: hole Ø4.22, seat Ø6.7 x 1.55, head flush, nut ends 0.69 mm above the plate underside. 4 x M4-0: hole Ø5.4, seat Ø8.1 x 1.55, head flush, nut ends 0.48 mm above the underside (M4 values to be confirmed with the supplier on the samples) |
| Bolt holes Ø3 and Ø4 | +0.10/0 (Ø3.00 to 3.10, Ø4.00 to 4.10), as tight as possible for a standard bolt, never below the bolt diameter (was +0.03/0) |
| Cross and arms | press fit, no visible play; production fit agreed on the samples |

Open after rev2.2:

| Item | State |
|---|---|
| Model | one `Bumper` instance has no source part. `Cam-Mount-R` was placed in the assembly after the version; its STEP is in `releases/rev2.2/` |
| Counterbore for M3 button heads | Ø5.8 on the drawing, Ø6.0 proposed (an ISO 7380 M3 head is up to 5.7 mm) |
| Drawing in Onshape | title block reads "OpenDrone Frame 3""; gives H8 holes and the old cross/arm tolerance; the rev2.2 specification gives +0.10/0 and the press fit |
| Insert | settled: M3-0 and M4-0 self-clinching nuts, 304 stainless. The M4-0 values (hole Ø5.4, seat Ø8.1 x 1.55, head Ø7.87 x 1.5, shank 0.97) are still to be confirmed with the supplier. The Onshape Part Studio `Insert M3 (provisional)` is not yet replaced by the nuts |
| Anti-slip pad | the released pad export (`releases/rev2.2/step/anti-slip-pad.step`) predates the current pad, rev C (founder decision 2026-12-02, 3" length 2026-12-12): 15.5 x 93.1 x 3.0 mm, cut from black silicone sheet, 30 to 40 Shore A, 3M adhesive back, no logo; the 3" pad is 15.5 x 73.1 mm, the 5" pad 15.5 x 93.1 mm. Rev C replaces the compression-moulded rev B (2.0 mm, debossed logo). The export is 15.5 x 93.1 x 1.5 mm (rev A, Onshape part `RLED`). |

## rev2

| Change from rev1 | Detail |
|---|---|
| Carbon and aluminium parts | Every carbon and aluminium part changed geometry. The cross grows from 28.8 to 37.3 mm wide; the side plates (Standoff-L/R) from 23.5 to 25.5 mm. rev1 and rev2 parts do not mix in one frame. |
| Arm screws | M4: 4x M4x12 into 4 M4 inserts in the middle plate |
| Centre screw | 1x M3x12 through the cross |
| Threaded inserts, middle plate | 10x M3 become 7x M3 + 4x M4, flush |
| Other screws | M3x10, M3x20, M2.5x6 and M2x20 are gone; M3x6, M3x8 and M3x22 are new |
| Printed parts | anti-slip pad, Airtag/antenna mount and Cam-Mount-L added; boots are 2x Boot-L + 2x Boot-R |
| Hardware in CAD | rev1 had no screws in the assembly; rev2 has them |

Hardware per set, rev2, from the Onshape assembly. This is the rev2 list; [`bom.csv`](bom.csv) follows rev2.2.

| Item | Standard | Qty |
|---|---|---|
| Button head screw M3x6 | ISO 7380 | 18 |
| Button head screw M3x8 | ISO 7380 | 6 |
| Button head screw M3x12 | ISO 7380 | 1 |
| Button head screw M3x22 | ISO 7380 | 4 |
| Button head screw M4x12 | ISO 7380 | 4 |
| Threaded insert M3, middle plate | | 7 |
| Threaded insert M4, middle plate | | 4 |
| Soft-mount grommet | | 8 |
| Standoff, aluminium, 20 mm, OD 5 (part `18mmx4mm`) | | 4 |

Open in the model, rev2:

| Item | State |
|---|---|
| `Bumper` | instanced in the assembly without a source part |
| `Cam-Mount-R` | in the Part Studio, not in the assembly |
| Drawing | title block reads "OpenDrone Frame 3""; bolt holes given as H8 (3.000-3.010 mm, 4.000-4.010 mm) |
| Part names | `18mmx4mm` is 20 x 5 mm; `Standoff-L/R` are the aluminium camera side plates; `Base-Top` is the middle plate; the three `Volumenkörper1` bodies are ISO 7380 screws |

## rev1

The state the first CNC samples were cut from. The carbon and aluminium STEP
files in `releases/rev1/step/` have the same geometry as the files sent for
manufacture on 2026-07-05 (point-for-point comparison, 7 of 7 parts).

Screws were not in the CAD yet. The rev1 hardware list below is the design list
the frame was drawn around (2026-07-01), not an Onshape count. The press-nut
count is from the rev1 assembly.

| Item | Standard | Qty |
|---|---|---|
| Button head screw M3x10 | ISO 7380 | 10 |
| Button head screw M3x12 | ISO 7380 | 4 |
| Button head screw M3x20 | ISO 7380 | 4 |
| Button head screw M2.5x6 | ISO 7380 | 8 |
| Button head screw M2x20 | ISO 7380 | 4 |
| Countersunk screw M2x5 (air unit) | ISO 10642 | 4 |
| Press nut M3 | | 10 |
| Standoff M3, 20 mm, OD 4.6 | | 4 |
