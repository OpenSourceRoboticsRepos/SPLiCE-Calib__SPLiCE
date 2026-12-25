# CLAUDE.md

Guidance for working in this repository.

## What it is

MATLAB and Python code of *SPLiCE: Single-Point LiDAR and Camera Calibration & Estimation Leveraging
Manhattan World* (IROS 2025). A board that turns like a door is seen by a single-point ToF sensor
(Crazyflie multi-ranger) and a camera (AI deck); the LiDAR-to-camera extrinsic `R, t` is estimated
from three 3D points and image lines per frame.

## Main files

- `main_SPLiCE_extrinsic.m`: Parts 1-5 build the 3D points from the ToF file and match them to images,
  Part 6 pairs points and lines, Part 7 runs two `lsqnonlin` stages, Part 8 draws the result.
- `error_function_with.m` (Stage 1, point to vertical line), `function_error_second.m` (Stage 2,
  vanishing point), `find_x1.m` (last distance before the hole), `projection.m`.
- `dist_line_detection/`: undistortion, Hough and LSD line scripts (Python), sorting (MATLAB).
- `main_ransac_calibratoinboard_lines.m`, `detectOrthogonalLineRANSAC_3line.m`: Manhattan-frame figure;
  they call functions that are not in the repository (`Fn_*`, `plot_vertical_dominant_plane`, ...).
- `forDrawingFigures/`: drawing helpers. Its `lsd_1.6` copies are AGPL (see their `COPYING`).

Line files have one line per row, `x1 y1 x2 y2`: rows 1-3 vertical (hinge, middle, far edge, the order
of the 3D points), then the horizontal ones; Stage 2 uses the last two rows. Lengths are in mm.

No recordings are included. All paths are absolute (`/home/minjikim/calibration/...`).

## Docker (replication)

```
docker build -t osrr/splice-calib__splice:demo .
docker run --rm osrr/splice-calib__splice:demo                              # demo, simulated data
docker run --rm -e SEEDS=20 osrr/splice-calib__splice:demo                  # the 60 recordings of the log
docker run --rm osrr/splice-calib__splice:demo python3 docker/images_test.py
docker run --rm osrr/splice-calib__splice:demo bash docker/check_unmodified.sh
docker run --rm osrr/splice-calib__splice:demo octave-cli --norc --path /splice docker/check_height.m
```

- `docker/simulate.py` writes recordings with a known extrinsic in the authors' format.
- `docker/pipeline.py` runs the main script with other paths and an initial guess, and judges it.
- `docker/reference.py` is our own version of Eq. (9) and Eq. (13), only for comparison.
- `docker/octave_shims/` replaces MATLAB functions that Octave lacks (`lsqnonlin`, `readmatrix`, ...).
- `docker/recording.py` runs one recording, simulated or real; `docker/check_crop.py` tests `K` against the crop. More in `docker/README.md`.
- The exit code covers the working parts only (`-e STRICT=1`: all criteria).
