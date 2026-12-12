# X-ray Interactive Tool

**Live demo:** https://oishikabir.github.io/xray-interactive-tool/

This tool is an interactive simulator for single-crystal X-ray diffraction. It runs in any modern web browser and needs no installation. It follows one idea from start to finish: how atoms scattering X-rays turn into the rows of a `strong.refl` spot list from DIALS.

Built by Oishi Kabir, Physics and Mathematics, Gettysburg College.

## What you can do

The screen shows four linked views. One spindle angle φ drives all of them.

- **Real space.** See the crystal, the X-ray beam and the detector. Select a reflection and its lattice planes appear inside the crystal.
- **Reciprocal space.** Watch the reciprocal lattice turn with the crystal. Points light up as they cross the Ewald sphere.
- **Detector.** Read a simulated Pilatus 6M style image with resolution rings, module gaps and a beam stop. Hover to read the resolution at any pixel.
- **Data.** Four tabs show wavelet interference, Bragg's law, atomic form factors and a mock `strong.refl` table.

Eight short lessons guide you through the ideas in order:

1. Atoms scatter X-rays
2. Lattice planes and Bragg's law
3. The reciprocal lattice
4. The Ewald sphere
5. Rotating the crystal
6. The detector
7. Zones and the zone law
8. From images to `strong.refl`

## The physics inside

- Structure factors are computed from atomic positions with International Tables form factors (four Gaussians plus a constant).
- Space-group symmetry is applied for P1, P2₁2₁2₁ and P4₃2₁2. Systematic absences appear on their own.
- Thermal motion damps intensity through a B factor.
- Spot intensities include Lorentz and polarization factors, background and counting noise.
- Each reflection is predicted at both of its crossings of the Ewald sphere, entering and exiting.
- The "index it step by step" panel runs the DIALS geometry backwards: pixels to millimetres, to s₁, to S, rotated back to φ = 0, then multiplied by (UB)⁻¹ to get h k l.

## Samples

| Sample | Space group | Cell (Å) |
|---|---|---|
| Teaching cell | P1 | 8 × 8 × 8 |
| Small molecule | P2₁2₁2₁ | 6 × 9 × 12 |
| Lysozyme-like | P4₃2₁2 | 79.1 × 79.1 × 37.9 |

## What is simulated

All images and spot lists are simulated. The atom positions in each sample are made up for teaching, so they do not match a real structure. The indexing step uses the true orientation matrix, while real `dials.index` must first find it from the spots. Column names in the table follow DIALS so that students can move on to real data later.

## Run it

Open the live demo link above. To run it offline, download `index.html` and open it in a browser. Everything, including the 3D library, is inside that one file.

## Credits

3D graphics use [three.js](https://threejs.org) r128 and its OrbitControls, released under the MIT License. The license notice is kept in `index.html`.
