# CLAUDE.md — Multical Codebase Guide

This file provides guidance for AI assistants working in this repository.

---

## Project Overview

**Multical** is a Python library and CLI tool for multi-camera calibration. It supports ChArUco, AprilGrid, and checkerboard calibration patterns, multiple camera distortion models, and interactive 3D/2D visualization.

- **Package:** `multical`
- **Version:** 0.2.1
- **License:** LGPLv3
- **Python:** >= 3.6

---

## Repository Structure

```
multical/
├── multical/                    # Main Python package
│   ├── app/                     # CLI subcommands (entry points)
│   │   ├── multical.py         # Main CLI dispatcher
│   │   ├── calibrate.py        # Multi-camera calibration command
│   │   ├── intrinsic.py        # Single-camera intrinsic calibration
│   │   ├── boards.py           # Board generation and detection
│   │   └── vis.py              # Visualization command
│   ├── board/                   # Calibration pattern definitions
│   │   ├── board.py            # Abstract Board base class
│   │   ├── charuco.py          # ChArUco board (OpenCV aruco)
│   │   ├── aprilgrid.py        # AprilGrid board
│   │   ├── aprilgrid_detector.py
│   │   ├── common.py
│   │   └── calico_config.py    # CALICO format support
│   ├── camera.py               # Pinhole camera model
│   ├── camera_fisheye.py       # Fisheye camera variant
│   ├── config/                 # CLI argument dataclasses and workspace config
│   │   ├── arguments.py
│   │   ├── runtime.py
│   │   └── workspace.py
│   ├── image/                  # Image loading, detection, display
│   │   ├── detect.py
│   │   ├── find.py
│   │   └── display.py
│   ├── interface/              # Qt-based GUI (requires [interactive] extras)
│   │   ├── visualizer.py
│   │   ├── viewer_image.py
│   │   ├── viewer_3d/
│   │   └── *.ui               # Qt Designer UI files
│   ├── io/                     # Export, import, logging, caching
│   │   ├── export_calib.py
│   │   ├── import_calib.py
│   │   ├── logging.py
│   │   └── detections.py
│   ├── motion/                 # Camera motion models
│   │   ├── motion_model.py    # Abstract MotionModel base
│   │   ├── static_frames.py   # Default: static cameras
│   │   ├── rolling_frames.py  # Rolling shutter
│   │   └── hand_eye.py        # Hand-eye calibration
│   ├── optimization/           # Bundle adjustment
│   │   ├── calibration.py     # Main Calibration class
│   │   ├── parameters.py      # Parameter management, Jacobian builder
│   │   ├── pose_set.py
│   │   └── hand_eye.py
│   ├── transform/              # Geometric transformation utilities
│   │   ├── matrix.py          # 4x4 homogeneous matrices
│   │   ├── rtvec.py           # Rodrigues rotation/translation
│   │   ├── hand_eye.py
│   │   ├── hypothesis.py
│   │   ├── qtvec.py           # Quaternion vectors
│   │   ├── common.py
│   │   └── interpolate.py
│   ├── workspace.py            # High-level Workspace API (main orchestrator)
│   ├── tables.py               # Multi-dimensional table operations
│   ├── display.py
│   ├── graph.py
│   └── threading.py
├── example_boards/             # Example board YAML configs
├── setup.py
├── README.md
├── FORMAT.md                   # Calibration JSON output format spec
└── CHANGELOG.md
```

---

## Installation

```bash
# Basic install
pip install multical

# With interactive visualization (Qt + PyVista)
pip install multical[interactive]

# Development install from source
pip install -e .
pip install -e ".[interactive]"
```

### Key Dependencies

| Dependency | Purpose |
|---|---|
| `numpy`, `scipy` | Numerical computation |
| `opencv-contrib-python>=4.5` | Camera calibration, ArUco/ChArUco |
| `simple-parsing` | Dataclass-based CLI argument parsing |
| `py-structs<1.0` | Efficient nested data structures (`struct`, `Table`) |
| `omegaconf` | Configuration management |
| `numpy-quaternion` | Quaternion math |
| `numba` | JIT acceleration |
| `qtpy`, `pyvistaqt`, `pyvista` | Interactive GUI (optional) |

---

## CLI Usage

The main entry point is the `multical` console script:

```bash
# Multi-camera calibration
multical calibrate --image_path /path/to/images --boards example_boards/charuco_16x22.yaml

# Single-camera intrinsic calibration
multical intrinsic --image_path /path/to/images --boards example_boards/charuco_16x22.yaml

# Generate/visualize board images, test detection
multical boards --boards example_boards/charuco_16x22.yaml

# Visualize saved calibration
multical vis --workspace_file calibration.pkl
```

### Expected Image Folder Layout

```
images/
  camera_name_1/
    frame_001.jpg
    frame_002.jpg
  camera_name_2/
    frame_001.jpg
    frame_002.jpg
```

---

## Core Architecture

### Workspace (Primary API)

`multical/workspace.py` — `Workspace` class is the main orchestration object used by the CLI and available for scripting:

```python
from multical import Workspace
from multical.board import load_config

boards = [load_config("example_boards/charuco_16x22.yaml")]
ws = Workspace(boards=boards)
ws.add_camera_images("path/to/images")
ws.detect_boards()        # Detects patterns; caches to detections.pkl
ws.calibrate_single()     # Per-camera intrinsics via OpenCV
ws.initialise_poses()     # Initial pose estimation (PnP)
ws.calibrate()            # Bundle adjustment (scipy.optimize.least_squares)
ws.export_json("calibration.json")
```

### Parameters Pattern (Optimization Interface)

Camera and board objects implement a consistent interface for bundle adjustment:

- `.params` — returns a flattened `numpy` array of optimizable parameters
- `.with_params(p)` — returns a new instance with updated parameters

This allows generic optimization over any object implementing this interface.

### Data Structures

- **`struct`** (from `py-structs`) — Lightweight dict with attribute access, used for heterogeneous data groups
- **`Table`** — N-dimensional sparse/dense arrays, keyed by camera × frame × board × point indices
- Tables are the primary data representation for detections and poses across all cameras/frames

### Motion Models

Found in `multical/motion/`:
- `StaticFrames` — Default; cameras are stationary, boards move between frames
- `RollingFrames` — Rolling shutter compensation
- `HandEyeCalibration` — Robot hand-eye calibration

### Camera Models

- `Camera` — Standard pinhole with OpenCV distortion (standard, rational, tilted, thin-prism)
- `CameraFisheye` — Fisheye / equidistant distortion model

Both implement the `Parameters` interface for optimization.

### Board Types

- `CharucoBoard` — ChArUco (combined chessboard + ArUco markers); recommended
- `AprilGrid` — AprilTag grid; requires `apriltags2-ethz` (Linux only)
- Boards are loaded from YAML config files; see `example_boards/`

---

## Output Files

After calibration, the following files are written to the image directory:

| File | Description |
|---|---|
| `calibration.json` | Camera intrinsics and extrinsics (see `FORMAT.md`) |
| `calibration.pkl` | Full `Workspace` object (pickle); loadable for inspection/visualization |
| `detections.pkl` | Cached board detections; reused on re-run to skip detection |

The JSON format is documented in `FORMAT.md`.

---

## Code Conventions

### Python Style

- **Python 3.6+** — f-strings, type hints (sparse), `@dataclass` for config
- **PascalCase** for classes (`Camera`, `Board`, `Workspace`, `Calibration`)
- **snake_case** for functions and variables
- **Relative imports** within the package (`from . import module`)
- **Assertions** for precondition checking; logging over exceptions where possible

### CLI Arguments

CLI arguments are defined as `@dataclass` classes in `multical/config/arguments.py` and parsed with `simple-parsing`. To add a new argument, add a typed field to the relevant dataclass. Avoid raw `argparse`.

### Adding a New Board Type

1. Create a new class in `multical/board/` that inherits from `Board`
2. Implement the required interface methods (detection, pose estimation, point arrays)
3. Register the board type in the board loader (`multical/board/common.py`)
4. Add an example YAML file to `example_boards/`

### Adding a New Camera Model

1. Create a class in the `multical/` root (e.g., `camera_new.py`)
2. Implement `.params` and `.with_params()` for optimization
3. Implement pose estimation via OpenCV or equivalent
4. Register in the camera factory used in `Workspace`

### Adding a New Motion Model

1. Subclass `MotionModel` in `multical/motion/`
2. Implement the required interface
3. Wire into the CLI via arguments dataclass

---

## Optimization Details

Bundle adjustment uses `scipy.optimize.least_squares` with:
- Precomputed Jacobian sparsity patterns (`IndexMapper` in `optimization/parameters.py`)
- Configurable loss functions: `linear`, `soft_l1`, `huber`, `arctan`
- Iterative outlier rejection (configurable threshold and iterations)

---

## Testing

There is **no automated test suite** in this repository. Validation is done manually:

1. Compare reprojection errors before/after optimization
2. Compare calibrations from independent image subsets
3. Use the `multical vis` command to inspect results visually

When making changes, manually run calibration on a sample dataset to verify correctness.

---

## No CI/CD

There is no GitHub Actions, Travis, or other CI/CD pipeline configured. All releases are managed manually.

---

## Common Pitfalls

- **AprilGrid requires Linux** — `apriltags2-ethz` is Linux-only; ChArUco works cross-platform
- **Detection caching** — If board config changes, delete `detections.pkl` to force re-detection
- **`py-structs<1.0`** — The version constraint is strict; newer `py-structs` versions break the API
- **OpenCV version** — Requires `opencv-contrib-python>=4.5.0.0` for ArUco support
- **Interactive install** — GUI commands (`multical vis`) require `pip install multical[interactive]`

---

## Key Files for AI Assistants

| Task | Primary File(s) |
|---|---|
| Understand CLI structure | `multical/app/multical.py`, `multical/config/arguments.py` |
| Understand calibration flow | `multical/workspace.py` |
| Understand optimization | `multical/optimization/calibration.py`, `parameters.py` |
| Understand camera models | `multical/camera.py`, `camera_fisheye.py` |
| Understand board detection | `multical/board/charuco.py`, `aprilgrid.py` |
| Understand data structures | `multical/tables.py` |
| Understand transforms | `multical/transform/matrix.py`, `rtvec.py` |
| Output format reference | `FORMAT.md` |
