# OpenFrame-5F

OpenFrame 5F is OpenDrone's 5" carbon fibre frame for freestyle flying. [See the OpenFrame 3F](https://github.com/OpenDrone-hw/OpenFrame-3F).

| Assembled | Exploded |
|:---:|:---:|
| <img src="images/assembly.png" width="100%" alt="OpenFrame-5F assembled, frame and hardware only, render" /> | <img src="images/exploded.png" width="100%" alt="OpenFrame-5F exploded view, render" /> |

[![Status](https://img.shields.io/endpoint?url=https://opendrone.be/api/status/OpenFrame-5F.json)](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#the-life-of-a-project)

[CNC parts](releases/rev2.2/step/), [TPU prints](print/rev2.3/), [A1 mini plate](print/rev2.3/OpenFrame-5F-rev2.3-TPU-A1mini.3mf)

The aluminium camera side plates are anodised gold (Pantone 7549 C).

## At a glance

| | |
|---|---|
| Wheelbase | 226 mm |
| Props | 5" |
| Top / middle / bottom plate | 2.5 / 3.0 / 3.0 mm carbon |
| Arms, cross | 6 mm carbon |
| Carbon | T700 / epoxy, 3K twill outer layers, matte both faces |
| Camera side plates | 7 mm CNC aluminium |
| Stack mount | 30.5 x 30.5 M3 (self-clinching nuts), 20 x 20 (Ø3.1 through; the rear holes are 2.47 mm from the arm, less than the head radius of an M3 socket head screw) |
| Motor mount | Four M3 holes on a 16 mm bolt circle (11.3 mm between adjacent holes) |
| Standoffs | 20 mm, M3 female-female, OD 5 |
| Weight | 170 g measured: carbon, aluminium and hardware, without the TPU parts |

## Revisions

| Rev | Date | Used for | Files |
|---|---|---|---|
| rev1 | 2026-07-05 | first CNC samples | [`releases/rev1`](releases/rev1) |
| rev2 | 2026-10-20 | handoff packages rev F and rev G | [`releases/rev2`](releases/rev2) |
| rev2.2 | 2026-10-24 | machined parts | [`releases/rev2.2`](releases/rev2.2) |
| rev2.3 | 2026-12-12 | TPU parts with the rev2.2 machined geometry | [`releases/rev2.3`](releases/rev2.3) |

Use the [rev2.2 Part Studio](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/v/33165a4daaf0e16179ef0d00/e/706f33d195388d882b65aa32) for machined parts and the [rev2.3 Part Studio](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/v/40d43d872664ec8f0583cf28/e/706f33d195388d882b65aa32) for TPU parts. The [print folder](print/rev2.3/) also includes the two VTX mounts from the [OpenFrame 3F](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/v/9c48d04c366c9337691e7d5e/e/706f33d195388d882b65aa32).

See the [changelog](CHANGELOG.md) for design changes. Each export folder includes a manifest with the source version and file checksums.

| | |
|---|---|
| Editable workspace | [OpenDrone-V2, 5"](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/w/c0ca752de47c1227bb727503) |
| Link file | [`cad/onshape.json`](cad/onshape.json): document, workspace, element and part ids |
| Bill of materials | [`bom.csv`](bom.csv): assembly counts and kit sizes |
| Standard | Incutec mechanical repository template |

## What is in a set

These tables follow the rev2.2 assembly. The [rev2.3 prints](#printing-the-tpu-parts) use TPU even where the model says PLA.

```mermaid
flowchart TB
  SET["OpenFrame-5F set"] --> CF["CNC carbon"]
  SET --> AL["CNC aluminium side plates"]
  SET --> TPU["TPU parts"]
  SET --> KIT["Hardware"]
  SET --> PAD["2 anti-slip pads"]
```

**CNC carbon**

| Part | Type | Qty | Thickness |
|---|---|---|---|
| Arm | arm | 4 | 6 mm |
| Base-Bot | plate | 1 | 3 mm |
| Base-Top | plate | 1 | 3 mm |
| Cross | cross | 1 | 6 mm |
| Top | plate | 1 | 2.5 mm |

**CNC aluminium**

| Part | Type | Qty | Thickness |
|---|---|---|---|
| Standoff-L | camera side plate | 1 | 7 mm |
| Standoff-R | camera side plate | 1 | 7 mm |

**Bought**

| Part | Type | Qty | Thickness |
|---|---|---|---|
| Standoff M3 F-F 20 OD5 | standoff | 4 |  |

**Anti-slip pads**

Two per frame, each a 93.1 x 15.5 x 3.0 mm strip of black silicone, 30 to 40 Shore A, with 3M adhesive backing (rev C). The [rev2.2 pad](releases/rev2.2/step/anti-slip-pad.step) measures 93.1 x 15.5 x 1.5 mm.

**3D printed TPU**

| Part | Type | Qty | Thickness |
|---|---|---|---|
| Airtag/Antenna mount | mount | 1 |  |
| Boot-L | arm boot | 2 |  |
| Boot-R | arm boot | 2 |  |
| Bumper | bumper | 1 |  |
| Cam-Mount-L | camera soft mount | 1 |  |
| Cam-Mount-R | camera soft mount | 1 |  |
| VTX-Mount | air unit mount | 1 |  |

Self-clinching nuts (304 stainless, 7 x M3-0 + 4 x M4-0) are pressed into the
middle plate by the carbon supplier, flush with the top face.

## Printing the TPU parts

The [A1 mini plate](print/rev2.3/OpenFrame-5F-rev2.3-TPU-A1mini.3mf) holds 9 parts for one frame, including the double VTX mount.
Print in TPU 95A. The [individual STLs](print/rev2.3/) include a single VTX mount as an alternative.
Both sizes share the VTX files. Use the camera mounts for your frame size.

The holes of the rev2.3 bumper are 1 mm too close together, also on the plate ([#31](https://github.com/OpenDrone-hw/OpenFrame-5F/issues/31)). Print the [rev2.2 bumper](print/rev2.2/Bumper.stl) and put an M3 washer under each screw: its holes are 4.8 mm.

If you have the earlier rev1 carbon plates, check the mounting points before printing replacements.

## Hardware bag

One bag per frame: every screw and nut kind of the frame plus 2 spares
(51 screws in 7 kinds). Every screw is black-oxide alloy steel, class 12.9.
The bumper holes get an M3x6 without the bumper and an M3x8 with it; both ship.

| IPN | Item | Nylon patch | In the frame | In the bag | Where |
|---|---|---|---|---|---|
| `FAS-M4X12-BH-NP` | ISO 7380-1 M4x12 | yes | 4 | 6 | arms |
| `FAS-M3X12-BH-NP` | ISO 7380-1 M3x12 | yes | 1 | 3 | centre through the cross |
| `FAS-M3X6-BH-NP` | ISO 7380-1 M3x6 | yes | 18 | 20 | camera side plates, standoff ends, AirTag/antenna mount |
| `FAS-M3X8-BH-NP` | ISO 7380-1 M3x8 | yes | 2 | 4 | bumper option |
| `FAS-M3X22-SHCS` | ISO 4762 M3x22 | no | 4 | 6 | stack |
| `FAS-M2X10-BH` | M2x10 button head | no | 4 | 6 | camera, 2 per side |
| `FAS-M2X5-CSK` | ISO 10642 M2x5 | no | 4 | 6 | air unit |
| `FAS-NUT-M3-NYL` | ISO 10511 thin nylon lock nut M3 |  | 4 | 6 | stack |
| `FRM-SO-5-20` | standoff M3 F-F 20 mm OD 5, aluminium |  | 4 | 4 |  |

Motor screws (16 x M3x8) and the M5 prop nuts ship with the motors and props and are not frame hardware. The stack grommets ship with the boards, not in this bag.

[`bom.csv`](bom.csv) counts the hardware in the Onshape assembly, plus the M2 screws, which are not in the model.
The kit differs from the model: M3x22 on the stack (the model has M3x20), 4 M2x10 for the camera and 4 M2x5 for the air unit (not in the model), 2 M3x8 for the bumper (the model's 18 include the 16 motor screws, which ship with the motors) and no grommets (they ship with the boards).

## Key dimensions

Make the parts from the [STEP files](releases/rev2.2/step/) and this table. Where the [Onshape drawing](releases/rev2.2/drawings/Drawing-1.pdf) differs, ignore the drawing: it shows earlier hole tolerances and camera plate drill depths, and sheet 2 labels both camera side plates as left.
Use the [left](releases/rev2.2/step/Standoff-L.step) and [right](releases/rev2.2/step/Standoff-R.step) STEP files. The M3 tap drill depths are 3.51 and 4.5 mm at the top and 5.0 mm at the bottom.

| | |
|---|---|
| Carbon thickness | 2.5 and 3.0 mm: ±0.10 mm, 6 mm: ±0.15 mm. Cut the arms and the cross of one frame from the same sheet, at most 0.05 mm apart |
| M3 bolt holes | Ø3.00 to 3.10 (+0.10/0): as tight as possible for a standard bolt, never below the bolt diameter. The STEP has the lower limit: aim for Ø3.05. The Onshape drawing says H8 (3.000-3.010) |
| M4 bolt holes, bottom plate and arms | Ø4.00 to 4.10 (+0.10/0), same rule: aim for Ø4.05. The Onshape drawing says H8 (4.000-4.010) |
| Nut holes, middle plate | M3-0: Ø4.22 +0.08/0, seat Ø6.7 +0.10/0 x 1.55 +0.05/0 deep, head flush. M4-0: Ø5.4, seat Ø8.1 x 1.55, head flush (nominal). Pressed in from the top face. No nut turns at 1.2 Nm (M3) or 2.25 Nm (M4) |
| Stack screw head slots, bottom plate | four 5.8 mm wide through-slots between the 30.5 x 30.5 and 20 x 20 stack positions; the slots ending at y = -28.5 and -23.25 sit 0.5 mm off the stack hole centres (-28.0, -22.75) |
| Hole positions | bolt holes ±0.05 mm to each other within a part, ±0.10 mm to the outline |
| Other holes and slots | +0.10/0 mm, position ±0.10 mm |
| Camera side plates | 6061-T651, type II anodised, 8 to 15 µm. Dimensions apply after anodising. Four M3-6H threads per plate, tap drill Ø2.5, cut before anodising |
| Anything else | ISO 2768-m |

Chamfers 0.5 mm 45°, outer fillets R1.0 mm, inner fillets R1.05 mm unless the
drawing says otherwise. The cross-to-arm fit is a snug sliding fit with no visible play:
the mating edges are machined to the CAD (gap 0.025 mm arm to cross, 0.05 mm arm to arm). The Onshape drawing
gives 0.000-0.100 mm.

## Licence

Hardware licensed under [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt),
see [LICENSE](LICENSE). Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).
