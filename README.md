# Outdoor Stereo-Inertial Odometry Benchmark

How consistently do stereo-inertial odometry methods track across outdoor robot datasets? This repository compares **OKVIS 1, ORB-SLAM3, and Voxel-SVIO** on three recorded sequences using stereo images and IMU only. ORB-SLAM3 loop closure is disabled. The repository contains the experiment configs, dataset adapters, and saved results so the comparison can be inspected without downloading the raw recordings.

## Results

Each cell gives **translation APE RMSE / translation RPE RMSE**, both in metres. APE measures trajectory error after alignment; RPE measures relative pose error over 1 m of reference travel.

| Sequence | OKVIS 1 | ORB-SLAM3 | Voxel-SVIO |
| --- | ---: | ---: | ---: |
| BotanicGarden `1018_13` | 1.787 / 0.093 | 1.180 / 0.061 | 1.048 / 0.061 |
| ANYmal GrandTour `kaeb_1` | 1.470 / 0.027 | 0.980 / 0.074 | 1.035 / 0.024 |
| GEODE Offroad1 γ | 1.969 / 0.120 | 0.578 / 0.098 | × |

ORB-SLAM3 had the lowest translation APE on GrandTour and GEODE in these saved runs. On GrandTour, the lower APE came with higher short-range RPE than either of the other methods. Voxel-SVIO had the lowest APE on BotanicGarden, but repeat attempts did not establish reliable tracking on GEODE (×). The numerical result from its saved attempt remains in the raw results.

These are individual reference runs, not averages over repeats. Different output timestamps also affect comparability: ORB-SLAM3 is evaluated at its saved keyframes. GEODE uses a documented reference-orientation correction; its GNSS/INS reference and extrinsics have not been independently validated.

**Inspect the results:** [full metrics and evaluation files](artifacts/report/README.md) · [raw CSV](artifacts/report/reference_results.csv) · [trajectory and error plots](artifacts/report/figures/)

## Evaluation protocol

- [Main experiment](configs/experiments/report.yaml): three methods × three sequences. A separate [sqrtVINS configuration](configs/experiments/sqrtvins.yaml) is provided; it is not part of the table above.
- Methods use stereo and IMU inputs, with dataset-specific calibration and shared IMU noise profiles. Reference poses are used for scoring only.
- [evo](https://github.com/MichaelGrupp/evo) evaluates body poses after rigid SE(3) alignment, without scale correction. ORB-SLAM3 camera poses are converted to body poses using the recorded calibration.
- Pose association tolerance is 50 ms. RPE uses a 1 m reference distance with 10% relative tolerance and all eligible pairs; pose gaps longer than 1 s split evaluation segments.

See [dataset preparation and coordinate frames](docs/DATASETS.md), [method adapters](docs/METHODS.md), and [validation and limitations](docs/VALIDATION.md).

## Reproduce the comparison

The documented setup is Linux x86-64 with Git, GNU Make, Docker, and Docker Compose. ROS is not required on the host. The Ubuntu 22.04 image and pinned VSLAM-LAB submodule supply the software environment.

```bash
git clone --branch main --recurse-submodules https://github.com/dyepine/vio_research.git
cd vio_research

# Verify the archived results without Docker or datasets (Python 3).
python3 scripts/build_report_table.py --check

make configure
# Optionally edit VIO_DATA_DIR and VIO_RESULTS_DIR in .envrc.
make config
make build
make prepare
make run RGB_MAX=200 JOBS=1   # smoke test, not a benchmark result
make run JOBS=1               # full experiment matrix
make evaluate EVAL_ARGS=--saved-protocol
```

- Datasets default to `./datasets/`. To reuse prepared data, point `VIO_DATA_DIR` at the directory containing `VSLAM-LAB-Benchmark/`. Make reads `.envrc`; there's no need to source it.
- Preparation estimates the space needed for downloads and derived data. Defaults are a **15 GB free-space reserve** on top of that estimate and a **30 GB dataset-directory cap**; the Docker image and caches need additional space. Both values can be adjusted under `Preparation` in the experiment YAML. To apply custom limits, pass `CONFIG=configs/experiments/report.yaml` to `make prepare`.
- Evaluation defaults to the latest run. To select a specific one, pass its printed path as `RUN_DIR=...`. The default output root is `results/vio/`; each run keeps its logs, `comparison.csv`, evo metrics, and plots.
- A fresh run uses the current adapters, including a Voxel-SVIO memory fix added after the reference runs. It is not expected to reproduce the archived trajectories exactly. See [validation notes](docs/VALIDATION.md) for what has and has not been run from scratch.

### Other commands

```bash
make test
make run PLAN=1                             # list recipes after preparation
make run CONFIG=configs/experiments/sqrtvins.yaml JOBS=1
make help
```

For an existing Ubuntu 22.04 native toolchain, add `VIO_NATIVE=1` to `make prepare`, `make run`, and `make evaluate`. See [the Dockerfile](docker/Dockerfile) for system dependencies and [OKVIS 1 build notes](docs/METHODS.md#okvis1) for the Ceres version constraint.
