# OpenFrame-5F FreeCAD

An editable FreeCAD version of the OpenDrone [OpenFrame-5F](https://github.com/OpenDrone-hw/OpenFrame-5F), a 5" carbon fibre freestyle frame. This is not an official OpenDrone release.

![OpenFrame-5F assembly in FreeCAD](images/OpenFrame-5F.png)

The parts are native, parametric FreeCAD models with sketches and features, not imported STEP bodies. The assembly contains the complete frame: carbon plates, aluminium side plates, TPU parts, standoffs, pad, screws and nuts.

## How to use

1. Download the whole [`CAD`](CAD) folder. Keep the files together and keep their names, because the assembly links to them.
2. Open `CAD/OpenFrame-5F.FCStd` in FreeCAD 1.1.
3. To change a part, open the assembly first, edit the part, then recompute the assembly.

The key dimensions of most parts are in a spreadsheet named `Dimensions` inside each file. The screws come from the Fasteners addon. The assembly opens without the addon, but you need it to change screw sizes.

## Files

| File | Contents | Original revision |
|---|---|---|
| `OpenFrame-5F.FCStd` | Main assembly, start here | |
| `Base_Top_Assembly.FCStd` | Middle plate with press-fit nuts | |
| `Carbon_Fiber_Frame_Parts.FCStd` | Arm, Cross, Base_Top, Base_Bot, Top | rev2.2 |
| `Standoff.FCStd` | Camera side plates, left and right | rev2.2 |
| `Cam_Mount.FCStd` | Camera mounts, left and right | rev2.3 |
| `Boot.FCStd` | Arm boots, left and right | rev2, same shape as rev2.3 |
| `Bumper.FCStd` | Front bumper | rev2.3, modified |
| `VTX_Mount.FCStd` | VTX mount for two antennas, from [OpenFrame-3F](https://github.com/OpenDrone-hw/OpenFrame-3F) | rev2.3 |
| `Airtag_Antenna_Mount.FCStd` | AirTag and antenna mount | rev2.3 |
| `Anti_Slip_Pad.FCStd` | Battery pad | rev C size, modified |
| `Standoff_M3x20.FCStd` | M3 standoff, 20 mm | rev2.2 |
| `Fasteners.FCStd` | Screws and nuts | |

Electronics, camera, motors, propellers, battery and AirTag are not included.

## Changes from the original

FreeCAD version by Condyloma, based on OpenFrame-5F by OpenDrone. The VTX mount comes from OpenDrone's OpenFrame-3F, whose VTX mounts fit both frames. Changes made 2026-12-24:

- All parts were remodelled in FreeCAD.
- Bumper: made symmetric. The original has small differences between its left and right sides.
- Anti-slip pad: modelled without the logo.

## Accuracy

The main parts were compared with the original STEP files. These are the largest differences found:

| Part | Largest difference |
|---|---|
| Carbon parts, side plates, camera mounts | under 0.01 mm |
| Boots | about 0.02 mm |
| Bumper, compared with the original left side | about 0.02 mm |
| AirTag and antenna mount | about 0.1 mm |
| VTX mount | about 0.05 mm |

The Bumper screw holes are 0.5 mm closer to the centreline than the matching holes in the frame. This comes from the original design and was kept.

The models have not been checked against a physical frame. Check dimensions and fit before manufacturing parts.

## How it was made

Most of the parts were modelled with AI assistance (Claude), directed and reviewed by me. The main parts were compared with the original STEP files.

## Licence

Licensed under [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt), the same licence as the original. See [LICENSE](LICENSE). The files are provided without warranty.

Original designs: [OpenDrone-hw/OpenFrame-5F](https://github.com/OpenDrone-hw/OpenFrame-5F) and [OpenDrone-hw/OpenFrame-3F](https://github.com/OpenDrone-hw/OpenFrame-3F)
