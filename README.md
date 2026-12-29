# Two-Pole Brushed DC Motor

**Electrical Machines Course Project | Semester 5**  
[Project report (PDF)](report/dc-motor.pdf) · [LaTeX source](report/dc-motor.tex)

We built an open-frame DC motor to watch the armature and commutator work together. We first ran the motor with a bare shaft, then fitted a pair of spur gears to see how the second shaft changes speed and direction.

## Motor in motion

| Bare shaft | With spur gears |
| :---: | :---: |
| [![Copper windings spinning between two magnets](media/without-gears.gif)](media/without-gears.mp4) | [![Motor driving the external gear pair](media/with-gears.gif)](media/with-gears.mp4) |
| [Watch without gears (MP4 with sound)](media/without-gears.mp4) | [Watch with gears (MP4 with sound)](media/with-gears.mp4) |

## Inside the motor

<p align="center">
  <img src="media/armature.jpg" width="35%" alt="Open frame with curved magnets above and below the wound rotor, copper commutator and wire contacts">
  <img src="media/gears.jpg" width="62%" alt="Large gear on the motor shaft meshing with a smaller gear on the right">
</p>

The black arcs above and below the rotor are permanent magnets. The wire contacts touch the copper commutator on the right of the windings. As the rotor turns, the commutator switches current through the coils to keep the torque acting in the same direction.

The large gear sits on the motor shaft. A [bearing at the rear](media/rear-bearing.jpg) supports the other end of the shaft.

| Component or setting | Value |
| --- | --- |
| Field | 2 poles, formed by two arc-segment permanent magnets |
| Armature | 4 coils, 25 turns each |
| Winding wire | 22-gauge enamelled copper |
| Supply voltage setting | 12 V DC |
| Supply current limit | 3 A |

## 3D models

Open the 3MF files in a compatible slicer to inspect each part and check the print settings for your printer.

| Part | Model file |
| --- | --- |
| Motor casing | [motor casing.3mf](motor%20casing.3mf) |
| Armature core | [core.3mf](core.3mf) |
| Commutator | [commutator.3mf](commutator.3mf) |

## Calculations

- **Total winding count** — 4 coils × 25 turns = **100 turns** across the armature.
- **Electrical input** — 12 V × 3 A = **36 W** at both supply limits. Actual input depends on the terminal voltage and current during the run.
- **Gear speed** — The [36-tooth motor gear](media/gears.jpg) drives a 12-tooth gear. The small gear makes **36 ÷ 12 = 3 revolutions** in the opposite direction for every motor revolution.

The clips show rotation. Calculating shaft power and efficiency would require measured speed, torque and electrical input under the same load.

## Rebuild the report

With Tectonic installed, run these commands from the repository root.

```sh
cd report
tectonic dc-motor.tex
```

The source uses the photos in `../media/` and produces `dc-motor.pdf`.
