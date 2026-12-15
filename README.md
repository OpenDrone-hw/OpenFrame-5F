# OpenFrame-5F

The 5" OpenFrame: a CNC carbon fibre freestyle FPV frame in the
incutec OpenDrone line. The 3" and 5" frames are separate repositories:
[OpenFrame-3F](https://github.com/OpenDrone-hw/OpenFrame-3F) and
[OpenFrame-5F](https://github.com/OpenDrone-hw/OpenFrame-5F).

| Assembled | Exploded |
|:---:|:---:|
| <img src="images/assembly.png" width="100%" alt="OpenFrame-5F assembled, frame and hardware only, render" /> | <img src="images/exploded.png" width="100%" alt="OpenFrame-5F exploded view, render" /> |

[![Status](https://img.shields.io/endpoint?url=https://opendrone.be/api/status/OpenFrame-5F.json)](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#the-life-of-a-project)

The CNC carbon parts, the CNC aluminium camera side plates and the bought
hardware are final in rev2.2. The printed TPU parts are
printed by Incutec in black and PCB green. The aluminium camera side plates
are anodised Pantone 7549 C (gold).

## At a glance

| | |
|---|---|
| Wheelbase | 226 mm |
| Props | 5" |
| Top / middle / bottom plate | 2.5 / 3.0 / 3.0 mm carbon |
| Arms, cross | 6 mm carbon |
| Camera side plates | 7 mm CNC aluminium |
| Stack mount | 30.5 x 30.5 M3 (self-clinching nuts) |
| Motor mount | 16 x 16, M3 |
| Standoffs | 20 mm, M3 female-female, OD 5 |
| Weight | 170 g measured: carbon, aluminium and hardware, without the TPU parts |

## Revisions

```mermaid
flowchart LR
  R0["rev1<br/>2026-07-05<br/>first CNC samples, the only produced revision"] --> R1
  R1["rev2<br/>2026-10-20<br/>handoff packages rev F and rev G"] --> R2
  R2["rev2.2<br/>2026-10-24<br/>final CNC parts and hardware"] --> R3
  R3["rev2.3<br/>2026-12-12<br/>TPU parts as printed for the reviewer kits"]
```

| Rev | Date | Used for | Files |
|---|---|---|---|
| rev1 | 2026-07-05 | first CNC samples, the only produced revision | [`releases/rev1`](releases/rev1) |
| rev2 | 2026-10-20 | handoff packages rev F and rev G | [`releases/rev2`](releases/rev2) |
| rev2.2 | 2026-10-24 | final CNC parts and hardware | [`releases/rev2.2`](releases/rev2.2) |
| rev2.3 | 2026-12-12 | TPU parts as printed for the reviewer kits; CNC and bought parts unchanged | [`releases/rev2.3`](releases/rev2.3) |

Every revision is a named version in the Onshape document OpenDrone-V2, exported
once to `releases/<rev>/` (STEP per part, drawing PDF, `manifest.json` with
SHA-256 per file) and never edited. rev2.2 is the Onshape version
`fixed and standardised` of the branch `5in-fixes`. Changes per revision:
[`CHANGELOG.md`](CHANGELOG.md).

| | |
|---|---|
| Source | [Onshape document OpenDrone-V2](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/w/c0ca752de47c1227bb727503) |
| Link file | [`cad/onshape.json`](cad/onshape.json): document, workspace, element and part ids |
| Bill of materials | [`bom.csv`](bom.csv): every part and every piece of hardware in a set, counted from the assembly |
| Standard | Incutec mechanical repository template |

## What is in a set

From [`bom.csv`](bom.csv) (rev2.2). Materials are as set in the Onshape
model and blank where the model sets none (printed parts are marked PLA in the
model and printed in TPU); the process column is not from the model.

```mermaid
flowchart TB
  SET["OpenFrame-5F set"] --> CF["CNC carbon"]
  SET --> AL["CNC aluminium side plates"]
  SET --> TPU["TPU parts"]
  SET --> KIT["Hardware bag"]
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

**Moulded**

| Part | Type | Qty | Thickness |
|---|---|---|---|
| anti-slip pad | pad | 1 |  |

The released pad export (`releases/rev2.2/step/anti-slip-pad.step`) predates the current pad, rev C (founder decision 2026-12-02, 3" length 2026-12-12): 15.5 x 93.1 x 3.0 mm, cut from black silicone sheet, 30 to 40 Shore A, 3M adhesive back, no logo; the 3" pad is 15.5 x 73.1 mm, the 5" pad 15.5 x 93.1 mm. Rev C replaces the compression-moulded rev B (2.0 mm, debossed logo). The export is 15.5 x 93.1 x 1.5 mm (rev A, Onshape part `RLED`).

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
middle plate by the carbon supplier, flush with the top face. The M4-0 values
are still to be confirmed with the supplier.

## Printing the TPU parts

STL per printed part in [`print/rev2.3/`](print/rev2.3/), from the rev2.3 model, plus a Bambu Studio plate for the A1 mini with the kit set. Print in TPU 95A. The VTX mounts are the 3-inch rev2.3 parts: the VTX and camera mounts fit both frames.

## Hardware bag

<img src="images/kit.png" width="860" alt="OpenFrame-5F hardware laid out, render: letters are frame and printed parts, numbers the hardware bag" />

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
| m4 pressnut | self-clinching nut M4-0, 304 stainless (values to be confirmed) | M4 | 4 |
| Grommet M3 |  | M3 | 8 |

The kit differs from the model: M3x22 on the stack (the model has M3x20), 2 M3x8 for the bumper (the model's 18 include the 16 motor screws, which ship with the motors) and no grommets (they ship with the boards).

## Checks on rev2.2

Run on the STEP export of rev2.2 on 2026-10-24: thread engagement and clearance
for every screw, and a geometry comparison of every CNC part with the previous
revision (see [`CHANGELOG.md`](CHANGELOG.md)).

| Check | Result |
|---|---|
| Screws into nuts | arm M4x12 and centre M3x12 pass bottom plate 3.0 + arm or cross 6.0 + middle plate 3.0 = 12.0 mm: the tips end at the top face of the middle plate, flush with the M4-0 / M3-0 nut heads (head 0.05 mm proud to 0.20 mm below the top face); the ESC is 2.4 mm above the arm screws (from the 2026-10-24 model) |
| Side plate screws | 3.0 to 3.5 mm of thread |
| Stack | M3x22 with a thin nylon lock nut (the model has M3x20) |
| Duplicates | none (the bumper M3x6 / M3x8 pair is the deliberate option) |
| Model | one `Bumper` instance has no source part; `Cam-Mount-R` was placed in the assembly after the version (its STEP is in the release) |

## Key dimensions

From the drawing in Onshape and the rev2.2 frame parts specification (handoff package rev2.2, sent to the suppliers 2026-10-25). Where they differ, the specification governs.

| | |
|---|---|
| M3 bolt holes | Ø3.00 to 3.10 (+0.10/0): as tight as possible for a standard bolt, never below the bolt diameter. The Onshape drawing says H8 (3.000-3.010) |
| M4 bolt holes, bottom plate and arms | Ø4.00 to 4.10 (+0.10/0), same rule. The Onshape drawing says H8 (4.000-4.010) |
| Nut holes, middle plate | M3-0: Ø4.22 +0.08/0, seat Ø6.7 +0.10/0 x 1.55 +0.05/0 deep, head flush. M4-0: Ø5.4, seat Ø8.1 x 1.55, head flush (M4 values to be confirmed with the supplier) |
| Side plate tap drill | Ø2.5 (M3) |
| Bolt-head counterbore | Ø5.8 (M3 ISO 7380; Ø6.0 proposed) |

Chamfers 0.5 mm 45°, outer fillets R1.0 mm, inner fillets R1.05 mm unless the
drawing says otherwise. The cross-to-arm fit is a press fit with no visible play:
the mating edges are machined to the CAD (gap 0.025 mm arm to cross, 0.05 mm arm to arm)
and the production fit is agreed on the samples (spec 4.2). The Onshape drawing
gives 0.000-0.100 mm.

## Licence

Hardware licensed under [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt),
see [LICENSE](LICENSE). Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).
