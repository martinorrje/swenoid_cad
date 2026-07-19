# Swenoid CAD

Mechanical source for the 0.68 m, 7.1 kg, 24-DoF
[Swenoid humanoid robot](https://github.com/martinorrje/swenoid).

## Current contents

- `full_robot_assembly.step`: complete robot assembly in neutral pose, stored
  with Git LFS.

The repository is a release preview. Editable native part sources, print-ready
exports, assembly instructions, and a reviewed bill of materials still need to
be added before the hardware release is complete. The software repository
already contains the simulation meshes required for MuJoCo training and
evaluation.

## Opening the assembly

Clone with Git LFS enabled, then open the STEP file in a STEP-compatible CAD
tool such as FreeCAD, Fusion, Onshape, or SolidWorks:

```bash
git lfs install
git clone https://github.com/martinorrje/swenoid_cad.git
cd swenoid_cad
git lfs pull
```

## License status

No hardware license has been selected yet. Until a `LICENSE` file is added, no
permission to reproduce, modify, or redistribute these CAD files is granted.
The repository will remain private until that release decision is made.
