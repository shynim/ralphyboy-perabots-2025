# Ralphy Boy: PeraBots 2025 (Simulation)

A Webots simulation for PeraBots 2025 with a camera-equipped robot on a walled track. An OpenCV pipeline highlights the black walls and obstacles and the red floor markings in real time, while the robot is driven from the keyboard.

![Simulated track with obstacles](docs/arena.jpg)

## Vision pipeline

Each camera frame goes through two detectors:

- **Black objects:** a greyscale threshold, then contour detection
- **Red markings:** two HSV ranges combined, because red wraps around the hue scale, then contour detection

The results appear in one window with four views: the camera image, the black mask, the red mask, and the detected outlines drawn over the original.

| Camera view | Detected marking |
|---|---|
| ![Camera view](controllers/main/webots_original.png) | ![Detected contour](controllers/main/webots_contours.png) |

## Running it

1. Install [Webots R2023b](https://cyberbotics.com) and Python 3.
2. Install the dependencies:
   ```bash
   pip install opencv-python numpy
   ```
3. Open `worlds/pera bots.wbt` and press play.
4. Click the 3D view, then drive with the arrow keys. Press `q` in the vision window to quit.

## Repository layout

| Path | Contents |
|---|---|
| `controllers/main/main.py` | Vision pipeline and keyboard control |
| `controllers/main/move.py` | Motor control |
| `path/` | 3D models of the track walls |
| `worlds/` | The simulation world |

## Contributors

- Nimesh Muthunayaka
- [BEE2V](https://github.com/BEE2V)
