# Third-party assets

Third-party assets are supplied under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
The street furniture and bark photoscans come from [Poly Haven](https://polyhaven.com), using the documented public API.
Road traffic uses the following imported models. The six generic models are simplified for real-time rendering.

| Runtime file | Source asset | Author | Licence |
|---|---|---|---|
| `assets/optimized/sedan.glb` | [Sedan car](https://www.innerscene.com/tools/library/3d-parts/sedan-car-42109739) | Innerscene | CC0-1.0 |
| `assets/optimized/suv.glb` | [SUV](https://www.innerscene.com/tools/library/3d-parts/suv-dc972cab) | Innerscene | CC0-1.0 |
| `assets/optimized/pickup-truck.glb` | [Pickup truck](https://www.innerscene.com/tools/library/3d-parts/pickup-truck-da45aa3f) | Innerscene | CC0-1.0 |
| `assets/optimized/delivery-van.glb` | [Delivery van](https://www.innerscene.com/tools/library/3d-parts/delivery-van-131990b3) | Innerscene | CC0-1.0 |
| `assets/optimized/generic-station-wagon-estate-car.glb` | [Station wagon](https://www.innerscene.com/tools/library/3d-parts/generic-station-wagon-estate-car-dec07098) | Innerscene | CC0-1.0 |
| `assets/optimized/generic-hot-hatch.glb` | [Hot hatch](https://www.innerscene.com/tools/library/3d-parts/generic-hot-hatch-a60561a5) | Innerscene | CC0-1.0 |
| `assets/optimized/generic-convertible-roadster.glb` | [Roadster](https://www.innerscene.com/tools/library/3d-parts/generic-convertible-roadster-05aace60) | Innerscene | CC0-1.0 |
| `assets/optimized/generic-minivan-mpv.glb` | [Minivan](https://www.innerscene.com/tools/library/3d-parts/generic-minivan-mpv-ef315aef) | Innerscene | CC0-1.0 |
| `assets/optimized/generic-mid-engine-supercar.glb` | [Supercar](https://www.innerscene.com/tools/library/3d-parts/generic-mid-engine-supercar-73f252c5) | Innerscene | CC0-1.0 |
| `assets/optimized/generic-two-door-coupe.glb` | [Coupe](https://www.innerscene.com/tools/library/3d-parts/generic-two-door-coupe-f57c8670) | Innerscene | CC0-1.0 |

## Street furniture models

| Runtime file | Source asset | Author(s) | Licence |
|---|---|---|---|
| `assets/optimized/hydrant.glb` | [Fire Hydrant](https://polyhaven.com/a/fire_hydrant) | Gonçalo Felício | CC0-1.0 |
| `assets/optimized/trash_can.glb` | [Metal Trash Can](https://polyhaven.com/a/metal_trash_can) | GurJas Studios | CC0-1.0 |
| `assets/optimized/cabinet_tall.glb` | [Utility Box 01](https://polyhaven.com/a/utility_box_01) | James Ray Cock | CC0-1.0 |
| `assets/optimized/cabinet.glb` | [Utility Box 02](https://polyhaven.com/a/utility_box_02) | James Ray Cock | CC0-1.0 |
| `assets/optimized/bench.glb` | [Modular Street Seating](https://polyhaven.com/a/modular_street_seating) | Stuart Attenborrow | CC0-1.0 |
| `assets/optimized/barrier.glb` | [Concrete Road Barrier](https://polyhaven.com/a/concrete_road_barrier) | Amal Kumar | CC0-1.0 |
| `assets/optimized/fence_panel.glb` | [Modular Chainlink Fence](https://polyhaven.com/a/modular_chainlink_fence) | James Ray Cock, Amal Kumar | CC0-1.0 |

## Bark textures (photoscans)

| Runtime files | Source asset | Author(s) | Tile size | Used for |
|---|---|---|---|---|
| `assets/optimized/bark/japanese_sycamore_{diff,nor}.jpg` | [Japanese Sycamore](https://polyhaven.com/a/japanese_sycamore) | Charlotte Baglioni | 1.1 × 2.2 m | London plane street trees, sycamores |
| `assets/optimized/bark/jolcham_oak_bark_01_{diff,nor}.jpg` | [Jolcham Oak Bark 01](https://polyhaven.com/a/jolcham_oak_bark_01) | Charlotte Baglioni | 1 × 2 m | oaks, shrubs |
| `assets/optimized/bark/pine_bark_{diff,nor}.jpg` | [Pine Bark](https://polyhaven.com/a/pine_bark) | Dimitrios Savva | 2 × 2 m | pines |
| `assets/optimized/bark/tree_bark_03_{diff,nor}.jpg` | [Tree Bark 03](https://polyhaven.com/a/tree_bark_03) | Rob Tuytel | 1 × 1 m | olives (desaturated) |

## Street and façade textures

| Runtime file | Source asset | Author | Licence |
|---|---|---|---|
| `assets/optimized/surfaces/asphalt_02.jpg` | [Asphalt 02](https://polyhaven.com/a/asphalt_02) | Rob Tuytel | CC0-1.0 |
| `assets/optimized/surfaces/concrete_slab_wall.jpg` | [Concrete Slab Wall](https://polyhaven.com/a/concrete_slab_wall) | Amal Kumar | CC0-1.0 |


## Aircraft

| Runtime file | Source | Author | Licence |
|---|---|---|---|
| `assets/optimized/helicopter.glb` | [Light helicopter](https://www.innerscene.com/tools/library/3d-parts/light-helicopter-eab26245) | Innerscene | CC0-1.0 |

## Human head anatomy

The head mesh in `src/traffic/anatomicalHead.json` is derived from the MakeHuman hm08 base, explicitly released under CC0 in September 2020 by Data Collection AB, Joel Palmius, and Jonas Hauquier. Source: https://github.com/makehumancommunity/makehuman/blob/master/makehuman/data/3dobjs/base.obj . `scripts/generate-head.mjs` extracts the head and eye helpers, subdivides the portrait mesh, and maps it to the game's rig. Only head geometry is used.

## Local bot dialogue

Transformers.js is Apache-2.0 licensed. Qwen2.5-0.5B-Instruct is Apache-2.0 licensed; its free ONNX weights download from `onnx-community/Qwen2.5-0.5B-Instruct` on Hugging Face on first use. Dialogue runs locally in a WebAssembly worker. No inference API or paid service is used.

Bundled runtime license texts are retained in `licenses/` and copied into the release package.
