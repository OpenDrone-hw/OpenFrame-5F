# OpenFrame-5F

OpenDrone's 5" carbon fibre frame for freestyle flying. [See the 3" frame](https://github.com/OpenDrone-hw/OpenFrame-3F).

| Assembled | Exploded |
|:---:|:---:|
| <img src="images/assembly.png" width="100%" alt="OpenFrame-5F assembled, frame and hardware only, render" /> | <img src="images/exploded.png" width="100%" alt="OpenFrame-5F exploded view, render" /> |

[![Status](https://img.shields.io/endpoint?url=https://opendrone.be/api/status/OpenFrame-5F.json)](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#the-life-of-a-project)

[CNC parts](releases/rev2.2/step/), [TPU prints](print/rev2.3/), [A1 mini plate](print/rev2.3/OpenFrame-5F-rev2.3-TPU-A1mini.3mf)

The aluminium camera side plates are anodised gold (Pantone 7549 C).
Incutec prints the TPU parts in black and PCB green.

## At a glance

| | |
|---|---|
| Wheelbase | 226 mm |
| Props | 5" |
| Top / middle / bottom plate | 2.5 / 3.0 / 3.0 mm carbon |
| Arms, cross | 6 mm carbon |
| Carbon | T700 / epoxy, 3K twill outer layers, matte both faces (rev2.2 machining specification) |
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

Use the [rev2.2 Part Studio](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/v/33165a4daaf0e16179ef0d00/e/706f33d195388d882b65aa32) for machined parts and the [rev2.3 Part Studio](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/v/40d43d872664ec8f0583cf28/e/706f33d195388d882b65aa32) for TPU parts. The [print folder](print/rev2.3/) also includes the two VTX mounts from the [3" version](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/v/9c48d04c366c9337691e7d5e/e/706f33d195388d882b65aa32).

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
  SET --> PAD["Anti-slip pad"]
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

**Anti-slip pad**

Use a 93.1 x 15.5 x 3.0 mm strip of black silicone, 30 to 40 Shore A, with 3M adhesive backing (rev C). The [rev2.2 pad](releases/rev2.2/step/anti-slip-pad.step) measures 93.1 x 15.5 x 1.5 mm.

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
middle plate by the carbon supplier, flush with the top face. The M4-0 hole (Ø5.4) and seat (Ø8.1 x 1.55) are confirmed with the supplier on the samples before production.

## Printing the TPU parts

The [A1 mini plate](print/rev2.3/OpenFrame-5F-rev2.3-TPU-A1mini.3mf) holds 9 parts for one frame, including the double VTX mount.
Print in TPU 95A. The [individual STLs](print/rev2.3/) include a single VTX mount as an alternative.
Both sizes share the VTX files, and the VTX and camera mounts fit both frames.
If you have the earlier rev1 carbon plates, check the mounting points before printing replacements.

## Hardware bag

One bag per frame: every screw and nut kind of the frame plus 2 spares
(39 screws in 5 kinds). Every screw is black-oxide alloy steel, class 12.9.
The bumper holes get an M3x6 without the bumper and an M3x8 with it; both ship.

| IPN | Item | Nylon patch | In the frame | In the bag | Where |
|---|---|---|---|---|---|
| `FAS-M4X12-BH-NP` | ISO 7380-1 M4x12 | yes | 4 | 6 | arms |
| `FAS-M3X12-BH-NP` | ISO 7380-1 M3x12 | yes | 1 | 3 | centre through the cross |
| `FAS-M3X6-BH-NP` | ISO 7380-1 M3x6 | yes | 18 | 20 | camera side plates, standoff ends, AirTag/antenna mount |
| `FAS-M3X8-BH-NP` | ISO 7380-1 M3x8 | yes | 2 | 4 | bumper option |
| `FAS-M3X22-SHCS` | ISO 4762 M3x22 | no | 4 | 6 | stack |
| `FAS-NUT-M3-NYL` | ISO 10511 thin nylon lock nut M3 |  | 4 | 6 | stack |
| `FRM-SO-5-20` | standoff M3 F-F 20 mm OD 5, aluminium |  | 4 | 4 |  |

Motor screws (16 x M3x8) and the M5 prop nuts ship with the motors and props and are not frame hardware. The stack grommets ship with the boards, not in this bag.

Hardware per set as counted in the Onshape assembly ([`bom.csv`](bom.csv), kind `hardware`):

| Item | Standard | Size | Qty |
|---|---|---|---|
| Socket button head screw M4x0.7 x 12 | ISO 7380-1 | M4x12 | 4 |
| Socket button head screw M3x0.5 x 12 | ISO 7380-1 | M3x12 | 1 |
| Socket button head screw M3x0.5 x 6 | ISO 7380-1 | M3x6 | 18 |
| Socket button head screw M3x0.5 x 8 | ISO 7380-1 | M3x8 | 18 |
| Hex socket head cap screw M3x0.50 x 20 | ISO 4762 | M3x20 | 4 |
| Prevailing torque nut thin M3x0.50 | ISO 10511 | M3 | 4 |
| m3 pressnut | self-clinching nut M3-0, 304 stainless | M3 | 7 |
| m4 pressnut | self-clinching nut M4-0, 304 stainless | M4 | 4 |
| Grommet M3 |  | M3 | 8 |

The kit differs from the model: M3x22 on the stack (the model has M3x20), 2 M3x8 for the bumper (the model's 18 include the 16 motor screws, which ship with the motors) and no grommets (they ship with the boards).

## Checks on rev2.2

The October [fit checks](CHANGELOG.md#rev22) refer to the rev2.2 model.

| Check | Result |
|---|---|
| Screws into nuts | arm M4x12 and centre M3x12 pass bottom plate 3.0 + arm or cross 6.0 + middle plate 3.0 = 12.0 mm: the tips end at the top face of the middle plate, flush with the M4-0 / M3-0 nut heads (head 0.05 mm proud to 0.20 mm below the top face); the ESC is 2.4 mm above the arm screws (from the 2026-10-24 model) |
| Side plate screws | 3.0 to 3.5 mm of thread |
| Stack | M3x22 with a thin nylon lock nut (the model has M3x20) |
| Duplicates | none (the bumper M3x6 / M3x8 pair is the deliberate option) |
| Model | one `Bumper` instance has no source part; `Cam-Mount-R` was placed in the assembly after the version (its STEP is in the release) |

## Key dimensions

These dimensions follow the rev2.2 machining specification. The [Onshape drawing](releases/rev2.2/drawings/Drawing-1.pdf) shows earlier hole tolerances and camera plate drill depths. Sheet 2 labels both camera side plates as left.
Use the [left](releases/rev2.2/step/Standoff-L.step) and [right](releases/rev2.2/step/Standoff-R.step) STEP files. The M3 tap drill depths are 3.51 and 4.5 mm at the top and 5.0 mm at the bottom.

| | |
|---|---|
| M3 bolt holes | Ø3.00 to 3.10 (+0.10/0): as tight as possible for a standard bolt, never below the bolt diameter. The Onshape drawing says H8 (3.000-3.010) |
| M4 bolt holes, bottom plate and arms | Ø4.00 to 4.10 (+0.10/0), same rule. The Onshape drawing says H8 (4.000-4.010) |
| Nut holes, middle plate | M3-0: Ø4.22 +0.08/0, seat Ø6.7 +0.10/0 x 1.55 +0.05/0 deep, head flush. M4-0: Ø5.4, seat Ø8.1 x 1.55, head flush (nominal) |
| Side plate tap drill | Ø2.5 (M3) |
| Stack screw head slots, bottom plate | four 5.8 mm wide through-slots between the 30.5 x 30.5 and 20 x 20 stack positions; the slots ending at y = -28.5 and -23.25 sit 0.5 mm off the stack hole centres (-28.0, -22.75) |

Chamfers 0.5 mm 45°, outer fillets R1.0 mm, inner fillets R1.05 mm unless the
drawing says otherwise. The cross-to-arm fit is a press fit with no visible play:
the mating edges are machined to the CAD (gap 0.025 mm arm to cross, 0.05 mm arm to arm)
and the production fit is agreed on the samples (spec 4.2). The Onshape drawing
gives 0.000-0.100 mm.

## Licence

Hardware licensed under [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt),
see [LICENSE](LICENSE). Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).
