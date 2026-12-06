# Topology Optimisation & Voxel Population for Grasshopper

[![Rhino 8](https://img.shields.io/badge/Rhino-8-801010)](#requirements)
[![Grasshopper definition](https://img.shields.io/badge/Grasshopper-definition-6BA539)](topo-optimisation-voxel-population.gh)
[![tOpos needs NVIDIA CUDA](https://img.shields.io/badge/tOpos-NVIDIA%20CUDA-76B900)](#requirements)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Status: archived](https://img.shields.io/badge/status-archived-lightgrey)](#)

> **This repository is archived.** Version 1.0.0 is the final release: the definition is complete and no longer maintained.

A Grasshopper definition for Rhino 8 that finds a structural form from loads and supports, and then builds that form out of voxel blocks. [tOpos](https://www.food4rhino.com/en/app/topos) runs a 3D topology optimisation of a design domain on the GPU. The von Mises stress of each voxel that remains picks one of five blocks, from a solid cube where the stress is highest to a thin 3D cross where it is lowest, and [Human](https://www.food4rhino.com/en/app/human) places them in Rhino as block instances.

![The sample result: a 50 m tall voxel structure, seen from two sides and in a close-up of its lattice](docs/img-hero.jpg)

> **Context.** I built this definition in 2022 and 2023 for my Master's Thesis at ETSAM-UPM, [*campos alíseos*](https://javierfidalgosaeta.com/en/#TFM), and used it again in my proposal for the [Nakagin Capsule Challenge](https://javierfidalgosaeta.com/public/pdf-nakagin-capsule-challenge.pdf), which won second prize. In December 2026 I cleaned it up, tested it again on Rhino 8 and wrote this documentation.

## How it works

![The three stages: design domain with loads and supports, optimised stress field, and voxel population](docs/img-workflow.jpg)

1. **Design domain.** A closed Brep defines the space the structure may occupy: a 20 × 25 × 50 m box in the sample. A second Brep marks the supports, and two surfaces carry the loads, each with a value of −500 kN/m² that tOpos applies along the surface normal. tOpos divides the domain into cubic elements, 20 along X, so the sample has 25,000 voxels of 1 m.
2. **Topology optimisation.** tOpos removes material where it does no work until only 10 % of the volume is left, using the SIMP method with an Optimality Criteria update on the GPU. Its PrincipalStress component then gives the von Mises stress of every voxel. Voxels below a minimum stress are treated as empty, which leaves 9,382 of them in the sample.
3. **Voxel population.** The stress range is split into five bands relative to the maximum stress: 0–5, 5–25, 25–45, 45–65 and 65–100 %. Each band has a block, and PlaceBlock from Human places one block at the centre of every voxel, previews the result and bakes it on demand.

### The voxel blocks

![The five voxel blocks, from a solid cube to a thin 3D cross](docs/img-voxel-blocks.png)

| Block | Shape | Material | Stress band (% of the maximum) | Voxels in the sample |
|---|---|--:|:-:|--:|
| `vx00` | Solid cube | 100 % | 65–100 | 1,004 |
| `vx01` | 3D cross, arms 0.8 of the voxel wide | 89.6 % | 45–65 | 1,726 |
| `vx02` | 3D cross, arms 0.6 wide | 64.8 % | 25–45 | 1,625 |
| `vx03` | 3D cross, arms 0.4 wide | 35.2 % | 5–25 | 2,282 |
| `vx04` | 3D cross, arms 0.2 wide | 10.4 % | 0–5 | 2,745 |

Every arm of a cross reaches the faces of its voxel, so neighbouring blocks always touch and the lattice stays connected. In the sample the blocks add up to 4,692 m³ of material: half of what the same 9,382 voxels would need as solid cubes, and 19 % of the design domain.

## Requirements

- **Rhino 8 for Windows**, with Grasshopper. The definition was last tested on Rhino 8 SR37.
- **[tOpos](https://www.food4rhino.com/en/app/topos) 1.1**, by Sebastian Białkowski. It runs on CUDA, so it needs an NVIDIA graphics card with compute capability 3.0 or higher and up-to-date NVIDIA drivers. The sample ran on a 4 GB GeForce GTX 1050. tOpos is licensed for educational, non-commercial use only.
- **[Human](https://www.food4rhino.com/en/app/human) 1.7.3**, by Andrew Heumann, for the PlaceBlock component.

## Installation

1. Download this repository with **Code → Download ZIP** and unzip it, or clone it:

   ```bash
   git clone https://github.com/javi-arch/grasshopper-topology-voxels.git
   ```

2. Install tOpos from food4rhino by following its `INSTALL.txt`: copy `tOpos.gha` and its DLL files to the Grasshopper components folder (**File → Special Folders → Components Folder** in Grasshopper), copy the two files in `UserObject` to the user objects folder, and unblock every file in **Properties** if Windows blocked the download.
3. Install Human from food4rhino the same way.
4. Restart Rhino.

## Quick start

1. Open `samples/voxel-tower-sample-rhino8.3dm` in Rhino 8. It is in metres and holds the domain, the support and the two load surfaces that the definition references, the five block definitions, and the baked result on the `VOXELS` layer.
2. Start Grasshopper and open `topo-optimisation-voxel-population.gh`. The results of the sample optimisation are stored in the definition, so the voxel stage solves straight away, without running tOpos. To see the voxels coloured by stress band, turn on the preview of the **Custom Preview** component in the *VISUALIZATION* group and hide the domain.
3. To bake the blocks, hide or delete the existing ones on the `VOXELS` layer and press **Bake** in the *VOXELS CREATION* group. PlaceBlock adds one block instance per voxel to the current layer: 9,382 blocks, the same as the baked result in the sample.

## Running your own optimisation

1. Model a closed Brep for the domain, a Brep for the supports and a surface for each load, and set them in the *DOMAIN - MESH*, *SUPPORTS - MESH* and *LOADS* groups. As the note on the canvas says, loads and supports must lie within the domain.
2. Adjust the [parameters](#parameters), press **Reset** and set **Run!** to `True`. The Optimus component shows the current iteration. When it stops, at 50 iterations or once the compliance no longer changes, set **Run!** back to `False`.
3. Click the arrow on the **Data Dam** component to pass the optimised model to PrincipalStress.
4. In the *Internalise data* group, connect each live parameter on the left to the stored one on its right, then right-click the stored one and choose **Internalise data**. The voxel stage now uses the new results, and they are saved with the definition.
5. Check the result with the **Custom Preview** component, and bake.

### Parameters

| Parameter | Where | Value in the sample |
|---|---|---|
| Resolution | *RESOLUTION* group | 20 elements along X, which gives 1 m voxels |
| Volume fraction | `TargetDens` slider | 0.10 |
| Material | `Young inGPa` and `Poisson` sliders | 70 GPa and 0.3 |
| Iterations | `Iterations` slider | 50 |
| Load value | Panels in the *LOADS* group | −500 kN/m² on each surface |
| Minimum stress | Panel in the *Minimum value filter* group | 2,000 |
| Band limits | Panel in the *% VALUES --> GROUPS* group | 0, 5, 25, 45, 65 and 101 % of the maximum stress |
| Blocks | Panel in the *VOXELS CREATION* group | `vx00` to `vx04`, from the highest stress band to the lowest |

The number of block names must match the number of bands; the panel under *NUMBER OF GROUPS* shows how many bands there are.

### Tips

- **Work in metres.** Loads are given in kN/m², and the sample parameters assume metres. When I tested the same model in millimetres, the optimisation did not converge.
- **Draw blocks at the voxel size.** PlaceBlock only moves each block to its voxel centre; it does not scale it. Model every block centred on its base point and as large as one voxel (the *VOXEL SIZE* panel shows it). If you change the resolution, redraw the blocks to match.
- **More detail costs GPU memory.** Each doubling of the resolution multiplies the number of voxels by eight. The *Free Memory in MB* panel shows what the graphics card has left, and **Reset Cuda** resets the CUDA context.

## Grasshopper definition

[![The Grasshopper definition: tOpos on the left, the voxel stage on the right](docs/img-grasshopper-definition.png)](docs/img-grasshopper-definition.png)

The left half runs tOpos and the right half places the voxels. The *Internalise data* group in the middle stores the optimisation results, so the voxel stage can be explored and baked without running the optimisation again. Open the image for the full resolution.

## Repository structure

```text
topo-optimisation-voxel-population.gh   Grasshopper definition
samples/
└── voxel-tower-sample-rhino8.3dm       Sample model in metres: domain, loads, supports, blocks and baked result
docs/                                   Images used in this README
```

Version history is in [CHANGELOG.md](CHANGELOG.md).

## Used in

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://javierfidalgosaeta.com/en/#TFM"><img src="https://javierfidalgosaeta.com/public/img-tfm-campos-aliseos.png" width="200" height="200" alt="Master's Thesis campos alíseos: a voxel structure in the mist of the Anaga mountains"></a><br>
      <b>Master's Thesis · ETSAM-UPM, 2023</b><br>
      <i>campos alíseos</i>, the self-sufficient commune of Punta de Anaga
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://javierfidalgosaeta.com/public/pdf-nakagin-capsule-challenge.pdf"><img src="https://javierfidalgosaeta.com/public/img-nakagin-capsule-challenge.png" width="200" height="200" alt="Proposal for the Nakagin Capsule Challenge: a voxel lattice lining a capsule interior"></a><br>
      <b>Nakagin Capsule Challenge, 2023</b><br>
      Second prize
    </td>
  </tr>
</table>

## Resumen en español

**Optimización topológica y población de vóxeles** es una definición de Grasshopper para Rhino 8 que obtiene una forma estructural a partir de cargas y apoyos y la construye con bloques de vóxeles:

- **Optimización topológica:** [tOpos](https://www.food4rhino.com/en/app/topos) optimiza un dominio de diseño en la GPU y calcula la tensión de Von Mises de cada vóxel.
- **Población de vóxeles:** cada vóxel recibe uno de cinco bloques según su rango de tensión, desde un cubo macizo donde la tensión es máxima hasta una cruz 3D fina donde es mínima, y [Human](https://www.food4rhino.com/en/app/human) los coloca en Rhino como bloques.

Necesita Rhino 8 para Windows, tOpos 1.1 (con una tarjeta gráfica NVIDIA compatible con CUDA) y Human 1.7.3. Para probarla, abre `samples/voxel-tower-sample-rhino8.3dm` en Rhino y después `topo-optimisation-voxel-population.gh` en Grasshopper: los resultados de la optimización de ejemplo están guardados en la definición, así que la parte de vóxeles se resuelve sin volver a ejecutar tOpos, y el botón **Bake** genera los 9.382 bloques. Trabaja en metros.

La desarrollé en 2022 y 2023 para mi Trabajo Fin de Máster en la ETSAM-UPM, *campos alíseos*, y la usé de nuevo en mi propuesta para el Nakagin Capsule Challenge, que obtuvo el segundo premio.

## Credits

- [tOpos](https://www.food4rhino.com/en/app/topos), by Sebastian Białkowski (Lodz University of Technology), for the topology optimisation.
- [Human](https://www.food4rhino.com/en/app/human), by Andrew Heumann, for placing and baking the blocks.

Neither plugin is included in this repository; install them from food4rhino under their own licenses.

## License

[MIT](LICENSE) © 2022-2026 Javier Fidalgo Saeta. The license covers the definition, the sample model and the images in this repository.

## Author

**Javier Fidalgo Saeta**, architect and BIM specialist: [javierfidalgosaeta.com](https://javierfidalgosaeta.com) · [LinkedIn](https://www.linkedin.com/in/javi-arch/) · [GitHub](https://github.com/javi-arch)
