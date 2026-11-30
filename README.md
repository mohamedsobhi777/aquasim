# AquaSim

Pilot an underwater robot along a pipeline or through a coral reef. At any point you can save what its camera sees, how far away each surface is, and which object occupies each pixel. Replay the same dive with murkier water or different lighting to see which details disappear.

[![Subsea wellheads seen from the robot, with the telemetry HUD at lower left and the scene, water, inspection path and capture controls on the right](docs/media/subsea-installation.jpg)](docs/media/aquasim-demo.mp4)

[Watch the 90-second dive (MP4)](docs/media/aquasim-demo.mp4). The recording starts at a bolted pipe joint, circles the subsea installation, then heads to the reef and looks up through the waves.

## Run it locally

Use Node.js 22.12 or later in the 22.x series and a browser with WebGL 2 support. From the folder containing `package.json`, run:

```sh
npm ci
npm run dev
```

Open the local address printed by Vite. You’ll start at the well template in **Subsea production installation**. Fly with **WASD**, descend with **Q**, ascend with **E**, and drag to look around. Hold **Shift** to move faster. Press **V** to see the robot from outside.

## Try a dive

- **Inspect a joint.** Under **Scene → scenario**, choose **Pipe flange inspection**, then **Play pipe inspection**. The ten-second approach ends beside the flange. Switch the lamps off and on to see what they reveal around the bolts.
- **Survey the reef.** Choose **Coral reef monitoring**. Under **Inspection paths**, select `fan-coral-orbit` and click **replay**. Watch the branch tips as you change **Suspended particles → current (m/s)**. Changing the scene seed gives you a different arrangement of colonies.
- **Explore the installation.** Return to **Subsea production installation** and replay `template-orbit` to circle the equipment. The `valve-approach` path takes the robot close enough to the seabed to stir up sediment.

## What a capture contains

These three images come from one pose near the end of the pipe inspection. The flange is orange in the label preview. In the depth preview, the pipe gets darker as it recedes from the camera.

| Robot camera                                                                         | Depth preview                                                                         | Object-label preview                                                                                |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| ![Headlights illuminating a bolted joint on the pipeline](docs/media/flange-rgb.png) | ![The near pipe is bright and the far end fades to grey](docs/media/flange-depth.png) | ![An orange flange joins two blue pipe sections above brown supports](docs/media/flange-labels.png) |

Under **Dataset capture**, choose **capture current view** for a single frame or **capture selected path** for a sequence. Set the resolution and frame count in the same panel. Both use the robot camera, even while you’re watching from outside. The browser saves the dataset to a folder or downloads a ZIP.

| File                  | How to read it                                                                                                             |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `rgb/000000.png`      | The tone-mapped sRGB camera image.                                                                                         |
| `depth/000000.npy`    | A float32 array of shape `[height, width]`. Values are metres along the camera’s optical axis. Zero means open water.      |
| `semantic/000000.png` | Read the raw RGB bytes. The red byte is the class ID. Decode the instance ID as `256 * G + B`. Zero is reserved for water. |
| `meta/000000.json`    | Simulation time, camera intrinsics, and camera-to-world transforms in OpenGL and OpenCV conventions.                       |
| `preview/`            | Depth and label images you can inspect by eye, like the examples above.                                                    |
| `dataset.json`        | Scene seed, trajectory, settings, class names and instance IDs for the whole capture.                                      |

Depth and labels describe opaque geometry. A cloud of silt can hide a pipe in the colour image while the depth and mask still record the pipe behind it. The water colours and scattering coefficients are tuned for appearance.

## Development

Run `npm test` for the test suite and `npm run build` to type-check and build the production app in `dist/`. To measure rendering cost, choose a path and select **Evaluation → evaluate effects on path**. The simulator renders the same poses with individual effects switched off and exports frame times, geometry counts, image differences, and label checks as CSV and JSON.

The three scenes live in [src/scenes](src/scenes). Each supplies its geometry, labels, and camera paths through [SceneModule](src/core/sceneModule.ts). The [water shader](src/core/water.ts), [capture passes](src/core/capture.ts), and [dataset writer](src/core/dataset.ts) are shared. To add a scene, register its module in the [scene registry](src/scenes/registry.ts). If its vertices move, give the colour and label passes the same deformation so their silhouettes line up.

## Credits

AquaSim was built for HKUST COMP5411 by **MORSI, Mohamed Sobhy** and **Ngoc Linh Ta**. Linh developed the four coral generators. Mohamed led the shared simulator, inspection scenes, and reef integration. Claude and Codex assisted with implementation and tests. The installation, external robot view, capture, and evaluation code came from the earlier AI-assisted prototype at `d03d529`. The flange scene was implemented with Codex assistance.

The renderer uses Three.js and WebGL. The water shader draws on Akkaynak and Treibitz’s _A Revised Underwater Image Formation Model_ (CVPR 2018). FastNoiseLite supplies procedural noise. [Paper](https://openaccess.thecvf.com/content_cvpr_2018/html/Akkaynak_A_Revised_Underwater_CVPR_2018_paper.html) · [Vendored noise library](src/vendor/fastnoise-lite/README.md)
