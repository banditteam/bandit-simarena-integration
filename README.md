<img width="1280" height="624" alt="image" src="https://github.com/user-attachments/assets/b6ee0082-f3dc-4156-bb7b-d3d771af26a3" />

# Bandit SimArena Integration - you can also inspect GIST 

**Bring Bandit into the browser. Explore it. Extend it.**

Bandit SimArena Integration is the open-source workspace for bringing **Bandit**, a community-built humanoid raccoon robot, into [SimArena](https://simarena.ai/), a browser-based robotics simulation environment.

This repository hosts the scene definitions, articulated robot assets, meshes, and supporting resources used to load Bandit directly in the SimArena editor. It connects Bandit's custom appearance and **24-degree-of-freedom (24-DOF)** robot structure with an environment that contributors can explore and extend online.

Whether you're a robotics developer, researcher, designer, student, or curious contributor, you can open Bandit's scene and help improve its browser-simulation integration.

**[Launch Bandit in SimArena](https://app.simarena.ai/editor?scene=https%3A%2F%2Fraw.githubusercontent.com%2Fbanditteam%2Fbandit-simarena-integration%2Fmain%2Fsimarena%2Frobotics%2Fbandit.physics.scene.json)**

> **Current scope:** Direct scene loading and visual/articulated model inspection are available. Full physics execution with the complete visual-mesh set, as well as browser-side execution of Bandit's ONNX policies, are ongoing integration work. Loading the scene is not the same as validating a running physical controller.

## What Can You Explore?

- **Bandit in 3D** — Inspect the robot and its custom raccoon appearance inside a browser-based editor.
- **Articulated robot structure** — Explore the 24-DOF model, including legs, waist, and arms.
- **Scene composition** — Work with the environment, robot placement, and scene settings using SimArena scene definitions.
- **Robot asset configuration** — Inspect how joints, rigid bodies, collision shapes, meshes, and materials are represented.
- **Simulation integration** — Experiment with bringing Bandit's physics model and controllers into browser-native MuJoCo.
- **Community contributions** — Improve asset delivery, simulation compatibility, documentation, and controller integration.

## Quick Start

### 1. Open Bandit Instantly

Click **[Load Bandit in SimArena](https://app.simarena.ai/editor?scene=https%3A%2F%2Fraw.githubusercontent.com%2Fbanditteam%2Fbandit-simarena-integration%2Fmain%2Fsimarena%2Frobotics%2Fbandit.physics.scene.json)**.

The URL uses SimArena's `scene` query parameter to load the scene JSON hosted in this repository. You do **not** need to download the repository or manually import a file for this workflow.

Once loaded, you can inspect Bandit in the editor and explore its scene hierarchy, transforms, joints, and asset definitions.

### 2. Clone the Integration Repository (Optional)

```bash
git clone https://github.com/banditteam/bandit-simarena-integration.git
cd bandit-simarena-integration
```

A local clone is useful if you want to inspect JSON files, modify the robot asset, prepare experiments, or submit improvements.

### 3. Open a Scene Manually

For local experimentation, use the SimArena editor's import/open functionality and select a compatible `.scene.json` file, such as:

```text
simarena/robotics/bandit.physics.scene.json
```

A scene may reference other asset files and externally hosted geometry. Keep those references reachable when moving or publishing a scene.

## What's Included?

| Component | Purpose |
| --- | --- |
| **SimArena scene definitions** | Describe the environment and reference the Bandit robot asset. |
| **Bandit robot assets** | Define the articulated robot hierarchy, joint types, physical bodies, actuator properties, collision shapes, and visual references. |
| **24-DOF articulated model** | The leg, waist, and arm joint structure used by Bandit's existing RP1-derived configuration. |
| **Mesh and visual resources** | Geometry and material resources used to give Bandit its recognizable 3D appearance. |
| **Physics integration assets** | Experimental representations for browser-side MuJoCo compilation and execution. |
| **Direct scene URL** | Loads the hosted scene in SimArena without a manual download. |

### Repository Layout

The primary entry points are:

```text
bandit-simarena-integration/
├── meshes/                         # Robot geometry and supporting assets
├── simarena/
│   ├── bandit.asset.json           # Bandit asset definition
│   ├── bandit.scene.json           # Bandit scene definition
│   └── robotics/
│       ├── bandit.physics.asset.json  # Articulated physics asset
│       └── bandit.physics.scene.json  # Physics-scene entry point
└── README.md
```

Other repository resources may support development and asset hosting. The files under `simarena/robotics/` are the entry points used by the **Launch Bandit** link above.

## How the Integration Works

```text
Bandit robot description (URDF / geometry)
                  │
                  ▼
       SimArena robot asset JSON
       - articulated body hierarchy
       - joints and actuators
       - physics and collision data
       - mesh/material references
                  │
                  ▼
          SimArena scene JSON
       - world and environment
       - robot asset reference
                  │
                  ▼
       Publicly hosted scene URL
                  │
                  ▼
          SimArena web editor
```

### Scene vs. Asset

**Scene (`.scene.json`)**

A scene organizes the environment and references the robot asset. It is the file supplied to SimArena through the `?scene=` URL parameter.

**Robot asset (`.asset.json`)**

An asset describes the robot itself: rigid bodies, parent-child relationships, joint axes and limits, drives, masses, inertias, collision geometry, and visual mesh references.

**Meshes and materials**

Visual geometry is resolved separately from the physics configuration. Mesh URLs must be accessible to the browser and compatible with SimArena's renderer and MuJoCo loading path. A robot can render in the editor even when some assets are not yet accepted by the physics backend.

## Physics and Motion Policies

Bandit's main robotics repository already includes two locally validated MuJoCo implementations:

| Policy | Existing implementation | Current role in this integration |
| --- | --- | --- |
| **Expressive wave** | Pretrained ONNX policy, reference `wave.npz`, joint-space PD control; supported floating base | Candidate for browser-side policy integration |
| **Walking** | Velocity-conditioned ONNX policy, observation history, MuJoCo physics | Candidate for subsequent browser-side integration |

The current SimArena integration **does not yet expose these policies as working browser-side controllers**. They should not be confused with scene import or animation playback.

**Source implementations:**

- [Bandit Robotics — wave controller](https://github.com/banditteam/bandit-robotics/blob/main/bandit_motion/scripts/test_bandit_wave_stable.py)
- [Bandit Robotics — walking controller](https://github.com/banditteam/bandit-robotics/blob/main/bandit_motion/scripts/test_bandit_walk_v2.py)
- [Bandit Robotics — standalone MJCF and model resources](https://github.com/banditteam/bandit-robotics/tree/main/bandit_description)

### Current Development Focus

- Improve interoperability between Bandit's visual assets and SimArena's MuJoCo mesh-loading pipeline.
- Validate complete physics compilation and articulated simulation in the browser.
- Integrate the existing ONNX wave controller while preserving its reference-motion inputs, joint order, PD control, and supported-base behavior.
- Extend the integration to locomotion and additional community-contributed capabilities.

The existing wave test uses **a supported base**, not autonomous balancing. Successful browser execution should reproduce that condition before making claims about free-standing stability.

## Building and Publishing Your Own Scene

1. **Start from an existing scene and asset.** Copy the relevant JSON files instead of overwriting the published main entry points.
2. **Edit the asset.** Adjust robot geometry references, transforms, joints, and supported simulation properties as needed.
3. **Update the scene reference.** Point its robot `asset` field to the URL where your new asset will be hosted.
4. **Host dependencies.** Make the scene, asset, meshes, textures, and any controller resources publicly accessible to SimArena.
5. **Open the new scene.** Use `https://app.simarena.ai/editor?scene=<URL_ENCODED_PUBLIC_SCENE_URL>`.
6. **Validate independently.** Confirm scene loading first, then physics compilation, then policy/controller execution. These are distinct milestones.
7. **Contribute the result.** Include reproduction steps, expected behavior, and screenshots or logs in your pull request.

### Publishing Notes

- GitHub's **raw file URLs** can serve public JSON configurations, provided referenced assets are accessible.
- Prefer a **separate feature branch** for experiments. Avoid replacing the published scene before a new version is verified.
- Keep visual and collision geometry logically separated when authoring assets.
- Avoid introducing large binary files or generated artifacts into unrelated commits.
- Verify any web-hosted policy model and auxiliary data files are compatible with the SimArena runtime before announcing them as supported.

## Development Status

| Area | Status |
| --- | --- |
| Public scene hosting and direct URL | **Available** |
| Browser-based visual loading | **Available** |
| 24-DOF articulated robot asset | **Available** |
| JSON scene and asset definitions | **Available** |
| Full visual-mesh MuJoCo compilation | **In progress** |
| ONNX wave policy execution in SimArena | **Experimental / not yet validated** |
| ONNX locomotion execution in SimArena | **Planned** |
| Community-authored browser simulation scenarios | **Open for contributions** |

## Contributing

Bandit is built through open collaboration. Contributions can include:

- Improving mesh packaging, geometry compatibility, and rendering performance.
- Testing scene and asset definitions across SimArena versions.
- Refining joint mappings, physics parameters, and collision representations.
- Adding reproducible scene examples and diagnostics.
- Integrating motion policies and documenting their observation/action interfaces.
- Improving setup instructions, documentation, and contributor experience.

To contribute, create a feature branch or fork, test your changes, and open a pull request. Include the affected scene/asset paths, clear reproduction steps, and any relevant validation output.

For robot-wide controller and policy changes, coordinate with the source implementation in [Bandit Robotics](https://github.com/banditteam/bandit-robotics) to prevent incompatible model variants.

## The Bandit Ecosystem

Bandit is developed as a collection of complementary open-source projects:

| Project | Focus |
| --- | --- |
| [**Bandit Robotics**](https://github.com/banditteam/bandit-robotics) | Standalone MuJoCo model, ONNX policies, controllers, and robotics experimentation. |
| [**Bandit Design**](https://github.com/banditteam/bandit-design) | Character design, 3D appearance, and mechanical design resources. |
| [**Bandit SimArena Integration**](https://github.com/banditteam/bandit-simarena-integration) | Browser-based scenes, articulated assets, and simulation interoperability. |
| [**Bandit Motion Studio**](https://github.com/banditteam/bandit-motion-studio) | Community-facing motion authoring and reusable movement compositions. |

## Vision

The goal is to make Bandit accessible to people who want to explore, simulate, and improve a shared humanoid robot—without requiring everyone to set up a full local robotics development environment.

A designer may refine its appearance. A developer may improve its simulation assets. A researcher may contribute a controller. Another community member may create a new behavior.

Every improvement gives the next contributor something stronger to build on.

**Build it. Move it. Make it yours.**

[**Launch Bandit in SimArena**](https://app.simarena.ai/editor?scene=https%3A%2F%2Fraw.githubusercontent.com%2Fbanditteam%2Fbandit-simarena-integration%2Fmain%2Fsimarena%2Frobotics%2Fbandit.physics.scene.json) · [Bandit Robotics](https://github.com/banditteam/bandit-robotics) · [Bandit Motion Studio](https://github.com/banditteam/bandit-motion-studio)

