<h1 align="center">RawSLAM: ORB-SLAM2</h1>

<p align="center">
    <a href="https://scholar.google.com/citations?user=vg4rVmUAAAAJ&hl=es"><strong>Marina Orozco González</strong></a>
    ·
    <a href="https://scholar.google.es/citations?user=BNdMkI8AAAAJ&hl=es"><strong>Luis Merino</strong></a>
  </p>
  <p align="center"><a href="https://robotics.upo.es/">Service Robotics Lab</a> · Universidad Pablo de Olavide</p>

<h3 align="center">3DV 2027</h3>
<h3 align="center">
  <a href="https://arxiv.org/abs/2609.20589">Paper</a> |
  <a href="https://huggingface.co/datasets/marinaog00/RawSLAM">Dataset</a> |
  <a href="https://github.com/marinaog/RawSLAM">Main repository</a> |
  <a href="https://marinaog.github.io/RawSLAM/">Project Page</a>
</h3>

<p align="center">
This repository contains the version of <a href="https://github.com/raulmur/ORB_SLAM2">ORB-SLAM2</a> used as a baseline in our paper <a href="https://arxiv.org/abs/2609.20589">RawSLAM: Online HDR Gaussian SLAM from Linear Radiance</a> (3DV'27).
It runs ORB-SLAM2 (RGB-D) on the RawSLAM dataset, both on standard 8-bit LDR images and on 16-bit linear HDR images.
</p>
<br>

> [!NOTE]
> This repository is one part of the RawSLAM project: it contains our adaptation of [ORB-SLAM2](https://github.com/raulmur/ORB_SLAM2).
> Our method ([RawSLAM-MonoGS](https://github.com/marinaog/RawSLAM-MonoGS)), the other baselines and the code used to record the dataset
> are listed in the [main repository](https://github.com/marinaog/RawSLAM).

---

## 1. Clone the repository

```bash
git clone https://github.com/marinaog/RawSLAM-ORB_SLAM2.git
cd RawSLAM-ORB_SLAM2
```

## 2. Install with Docker

The Docker image contains the dependencies (OpenCV, Eigen 3.3.9, Pangolin v0.6). Download it:

```bash
docker pull marinaog/orbslam2:v1
```

or build it yourself from the root of the repository with `docker build -t marinaog/orbslam2:v1 .`.

Start a container with the repository mounted, so that your datasets and results stay on the host:

```bash
docker run -it --rm \
  -v "$(pwd)":/orbslam2 \
  -w /orbslam2 \
  marinaog/orbslam2:v1
```

Inside the container, build ORB-SLAM2 and the RawSLAM example (first time only):

```bash
chmod +x build.sh
./build.sh
```

This builds `lib/libORB_SLAM2.so` and the executable `Examples/RGB-D/rgbd_rawslam`, and uncompresses the ORB vocabulary.

To build without Docker, install the dependencies listed in the [original repository](https://github.com/raulmur/ORB_SLAM2#2-prerequisites) and run `./build.sh`.

## 3. Prepare the RawSLAM dataset

Download the dataset and extract the HDR and LDR images as described in
[RawSLAM-MonoGS](https://github.com/marinaog/RawSLAM-MonoGS#4-prepare-the-rawslam-dataset), so that every scene is in
`datasets/rawslam/<scene>/` inside this repository. If you extracted the dataset elsewhere, mount it when starting the
container instead (add `-v /path/to/datasets/rawslam:/orbslam2/datasets/rawslam` to the `docker run` command).

## 4. Run

ORB-SLAM2 reads the images listed in an association file. Create it for the LDR (`sRGB/`) and for the HDR (`raw_linear_sRGB/`) images:

```bash
python3 associate_rawslam.py datasets/rawslam/bottles        # -> Examples/RGB-D/associations/rawslam_bottles.txt
python3 associate_rawslam.py datasets/rawslam/bottles raw    # -> Examples/RGB-D/associations/rawslam_bottles_raw.txt
```

Then run ORB-SLAM2 with the RawSLAM camera settings (`Examples/RGB-D/rawslam.yaml`):

```bash
# LDR
./Examples/RGB-D/rgbd_rawslam Examples/Vocabulary/ORBvoc.txt Examples/RGB-D/rawslam.yaml \
  datasets/rawslam/bottles Examples/RGB-D/associations/rawslam_bottles.txt results/bottles/bottles

# HDR
./Examples/RGB-D/rgbd_rawslam Examples/Vocabulary/ORBvoc.txt Examples/RGB-D/rawslam.yaml \
  datasets/rawslam/bottles Examples/RGB-D/associations/rawslam_bottles_raw.txt results/bottles/bottles_raw
```

The estimated trajectories are saved as `CameraTrajectory.txt` and `KeyFrameTrajectory.txt` in the output folder
(the last argument). The viewer is off by default; to open it, set the environment variable `ORBSLAM_VIEWER`
(any value) and run with a display.

### Evaluation

Convert the ground truth to the TUM format, and compute the ATE with [evo](https://github.com/MichaelGrupp/evo)
(`pip install evo`, e.g. on the host, since it is not included in the Docker image):

```bash
python3 gt_tum.py datasets/rawslam/bottles   # -> datasets/rawslam/bottles/groundtruth_tum.txt

evo_ape tum datasets/rawslam/bottles/groundtruth_tum.txt results/bottles/bottles_raw/KeyFrameTrajectory.txt \
  --align --correct_scale
```

`run.sh` runs these steps three times for each scene listed at its top, for both the LDR and the HDR images.

## Citation

If you use this code or the dataset, please cite:

```bibtex
@inproceedings{orozco2027rawslam,
  title     = {{RawSLAM}: Online {HDR} Gaussian {SLAM} from Linear Radiance},
  author    = {Orozco Gonz{\'a}lez, Marina and Merino, Luis},
  booktitle = {International Conference on 3D Vision (3DV)},
  year      = {2027}
}
```

and the work this code is built on:

```bibtex
@article{murORB2,
  title   = {{ORB-SLAM2}: an Open-Source {SLAM} System for Monocular, Stereo and {RGB-D} Cameras},
  author  = {Mur-Artal, Ra\'ul and Tard\'os, Juan D.},
  journal = {IEEE Transactions on Robotics},
  volume  = {33},
  number  = {5},
  pages   = {1255--1262},
  doi     = {10.1109/TRO.2017.2705103},
  year    = {2017}
}
```

## License

This code is derived from ORB-SLAM2 and is released under the same license (GPLv3), see [LICENSE.txt](LICENSE.txt) and
[License-gpl.txt](License-gpl.txt).

---

The original README of ORB-SLAM2 can be found in the original repository: [raulmur/ORB_SLAM2](https://github.com/raulmur/ORB_SLAM2).
