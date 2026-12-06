# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-05

First tagged release. The optimisation and the voxel stage work as before: rerun on Rhino 8 SR37 with tOpos 1.1, the optimisation reproduces the stored results exactly, and baking gives the same 9,382 blocks as the sample.

### Added

- A README that explains the workflow, the requirements, installation, a quick start, how to run your own optimisation and every parameter, with a summary in Spanish.
- Renders of the sample result, the five voxel blocks and the Grasshopper definition, in `docs`, and an image for the GitHub social preview.
- MIT license and `.gitignore`.
- A description in the definition's properties.

### Changed

- The repository is archived: 1.0.0 is the final release.
- The repository is now called `grasshopper-topology-voxels` (it was `topo-optimisation-voxel-population-gh`; GitHub redirects the old address).
- `script.gh` is now `topo-optimisation-voxel-population.gh`, and `example.3dm` is now `samples/voxel-tower-sample-rhino8.3dm`.
- Descriptive names for the sliders that had none (`Iterations`, `Density threshold` and `Stress tolerance`), for the Python component (`Group by band`) and for the bake button (`Bake`).

### Removed

- 52 empty groups and 3 notes left over from another definition. The groups pointed to components that no longer exist, and the notes sat far outside the canvas.
- 107,249 stale values stored in a parameter that takes its data from a wire, so Grasshopper never used them. The definition went from 1.6 MB to 0.4 MB.

## History before 1.0.0

- **2026-02-20:** first upload to GitHub, with a README and a screenshot of the definition.
- **2026-01-10:** the sample model was created in Rhino 8.
- **2023:** used in the Master's Thesis *campos alíseos* (ETSAM-UPM) and in the proposal for the Nakagin Capsule Challenge.
- **2022-09-15:** the earliest date stored in the definition file.

[1.0.0]: https://github.com/javi-arch/grasshopper-topology-voxels/releases/tag/v1.0.0
