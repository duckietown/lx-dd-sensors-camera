<p align="center">
<a href="https://duckietown.com"><img src="./assets/images/dtlogo.png" alt="Duckietown Logo" width="30%"></a>
</p>

# Learning Experience (LX): The Duckiedrone Camera

`Software: ente`; `Hardware: DD24-B`

A camera is one of the most capable sensors a robot can carry. From a single stream of images, software can recognize objects, read markers, follow a path, spot obstacles, and work out how the robot itself is moving. The Duckiedrone carries one on its front, recording color images of everything ahead of it many times a second.

In this learning experience (LX), learners look at the Duckiedrone's images in three ways, down to the numbers a program receives, and change how the camera takes them. They then calibrate the camera, measuring how its lens maps the scene onto the image and where the camera sits on the Duckiedrone, and use both measurements to find where a duckie on the floor is relative to the Duckiedrone.

## Intended learning outcomes

After completing this LX, learners will be able to:

1. Retrieve images from a Duckiedrone's camera in the dashboard, in the Image Viewer, and on the ROS 2 topic, and explain what each view shows.

2. Adjust lens focus and camera settings, and inspect their effects on sharpness, brightness, motion blur, image size, and delivery rate.

3. Calibrate the intrinsics of a Duckiedrone's camera, and check the result against what is known about the camera and by undistorting an image.

4. Calibrate the extrinsics of a Duckiedrone's camera, and check the result with a view of the floor from above.

5. Estimate the body-frame position of a visible floor contact from a recorded pixel and compare it with a measurement on the checkerboard.

## Run this LX

Follow the [LX General Instructions](https://docs.duckietown.com/ente/opmanual-dd24/50-learning-experiences/lx-general-procedure.html) to open this LX in a prepared environment, and the manual's [Camera LX page](https://docs.duckietown.com/ente/opmanual-dd24/50-learning-experiences/supported-lxs/sensors-camera.html) for the steps specific to this LX. Work through the notebooks in order: each one uses what the one before it measured.

## Notebooks

[Notebook 1](./notebooks/1-looking-at-camera-images.ipynb) and [Notebook 2](./notebooks/2-changing-how-the-camera-acquires-images.ipynb) cover the images themselves: what they are made of, where to look at them, and how the camera takes them. [Notebook 3](./notebooks/3-camera-intrinsic-calibration.ipynb) and [Notebook 4](./notebooks/4-camera-extrinsic-calibration.ipynb) calibrate the camera. [Notebook 5](./notebooks/5-find-the-duckie.ipynb) chains the four into one result, the position of a duckie on the floor.

| # | Notebook | Description |
| --- | --- | --- |
| 1 | [Looking at Camera Images](./notebooks/1-looking-at-camera-images.ipynb) | What an image is made of, and the same images in the dashboard, the Image Viewer, and on the ROS 2 topic |
| 2 | [Changing How the Camera Acquires Images](./notebooks/2-changing-how-the-camera-acquires-images.ipynb) | Where the camera driver runs, focusing the lens, and the driver's settings: exposure, resolution, and frame rate |
| 3 | [Camera Intrinsic Calibration](./notebooks/3-camera-intrinsic-calibration.ipynb) | The pinhole model, lens distortion, and calibrating and checking the intrinsics |
| 4 | [Camera Extrinsic Calibration](./notebooks/4-camera-extrinsic-calibration.ipynb) | The camera's pose, the homography to the floor, and calibrating and checking the extrinsics |
| 5 | [Find the Duckie](./notebooks/5-find-the-duckie.ipynb) | The four notebooks chained, from a pixel of an image to a position on the floor |

## Prerequisites

Complete the Duckietown Manual's [Initial Setup](https://docs.duckietown.com/ente/duckietown-manual/10-setup/setup-introduction.html) so Docker and the Duckietown Shell (`dts`) are installed and configured on the base station.

The base station is the computer running Docker and `dts`. The `dts code editor` terminal belongs to a separate browser-editor environment: its filesystem and `localhost` are not the base station's. Keep a separate base-station terminal available for device commands.

### Choose the terminal

| Task | Where to run it |
| --- | --- |
| Read the notebooks and run their cells | `dts code editor` |
| Open the dashboard, and run `dts duckiebot image_viewer`, `dts duckiebot calibrate_intrinsics`, `dts duckiebot calibrate_extrinsics`, or `ssh` | A browser or a separate base-station terminal, outside `dts code editor` |
| Edit the camera driver's configuration and restart its containers | A terminal on the Duckiedrone, reached with `ssh` (physical) or `dts duckiebot virtual connect` (virtual) from the base station |
| Run `ros2 topic` commands | A shell inside the `ros2-camera` container on the Duckiedrone, as in [Notebook 1](./notebooks/1-looking-at-camera-images.ipynb#step-3) |

### Local notebooks and checkpoints

Open the notebooks in `dts code editor`. Each notebook ends with an interactive checkpoint, which uses the notebook path supplied by that editor in execution-message metadata. A Jupyter/IPython kernel with `ipywidgets` alone is not sufficient.

### Virtual or physical Duckiedrone

For live activities, use a Duckiedrone running the `ente` software stack. The supplied images and calibration files support the offline activities below.

| Notebook | What it needs |
| --- | --- |
| 1 | A physical or a virtual Duckiedrone |
| 2 | Run the exposure model offline. Use a physical Duckiedrone to adjust the lens and test acquisition settings. |
| 3 | Use the supplied wall image and calibration offline. Collect calibration views with a physical Duckiedrone or the pattern in the Duckiematrix garage. |
| 4 | Use the supplied image and files to inspect the floor projection offline. A physical Duckiedrone is needed to measure a new floor map. |
| 5 | Locate the duckie in the supplied photograph and compare the estimate with the checkerboard. The optional physical activity uses a new photograph, matching calibration files and a measured floor mark. |

On a virtual Duckiedrone, the Duckiematrix has to be running, with the Duckiedrone attached to an entity, before the camera publishes images.

### Calibration pattern

The calibrations of Notebooks 3 and 4 need the calibration pattern that comes with the Duckiedrone, or a [print of it](https://github.com/duckietown/lib-dt-computer-vision/blob/ente/assets/extrinsics/camera_calibration_pattern_A3_rev0424.pdf) on A3 paper at 100% scale, with squares 31 mm wide.

## Further reading

Each notebook links its sources where it uses them. The main ones are:

- __Images and acquisition:__ the Duckietown computer vision slides on [image acquisition](https://hubs.ly/Q02bk7310).

- __Camera models:__ the Duckietown slides on the [pinhole camera](https://hubs.ly/Q02bk73b0), the [pinhole camera](https://github.com/duckietown/lx-computer-vision/blob/ente/notebooks/01-Pinhole-Camera/pinhole_camera_matrix.ipynb) and [homographies](https://github.com/duckietown/lx-computer-vision/blob/ente/notebooks/02-Homographies/homographies.ipynb) notebooks of the Computer Vision LX, and OpenCV's [fisheye camera model](https://docs.opencv.org/4.x/db/d58/group__calib3d__fisheye.html).

- __Calibration:__ the Duckietown slides on [camera calibration](https://hubs.ly/Q02bk75q0), Zhang's [A Flexible New Technique for Camera Calibration](https://www.microsoft.com/en-us/research/publication/a-flexible-new-technique-for-camera-calibration/), OpenCV's [calibration tutorial](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html), and the Duckietown Manual's [intrinsic](https://docs.duckietown.com/ente/duckietown-manual/20-operations/04-calibrations/duckiebot-intrinsics-camera-calibration.html) and [extrinsic](https://docs.duckietown.com/ente/duckietown-manual/20-operations/04-calibrations/duckiebot-extrinsics-camera-calibration.html) calibration procedures.

- __Duckiedrone setup and operation:__ the [Duckiedrone DD24 manual](https://docs.duckietown.com/ente/opmanual-dd24/).

## For LX authors

Learner material is in `notebooks/`, and the images and calibration files the notebooks load are in `assets/`. Checkpoint prompts and model answers are in `checkpoint_data/`, and structural and checkpoint checks are in `tests/`. Run checks from the LX root:

```bash
python3 -m pytest tests/
ruff check .
```

The exercise image recipe is maintained in the paired [`lx-dd-sensors-camera-recipe`](https://github.com/duckietown/lx-dd-sensors-camera-recipe) repository.
