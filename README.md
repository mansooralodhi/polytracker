# PolyTracker

PolyTracker is a real-time 2D polygon detection and tracking prototype built with Python and OpenCV. It processes a video recording or webcam stream, separates colored objects from the frame, identifies basic polygon shapes, and assigns persistent IDs to detected objects as they move.

The project is intended for educational and experimental use in computer vision workflows.

## Features

- HSV color segmentation for foreground object isolation
- Morphological noise removal
- Distance-transform and watershed-based object separation
- Shape recognition for triangles, squares, rectangles, pentagons, and circle-like contours
- Small, medium, and large size classification
- Centroid-based object tracking with persistent IDs
- Live OpenCV preview for video files and webcams
- Draw.io pipeline diagrams and supporting project documentation



## How It Works

1. **Resize**: Each frame is resized to a width of 520 pixels.
2. **Segment**: The frame is converted from BGR to HSV and filtered using configurable color bounds.
3. **Clean**: Opening and closing operations remove isolated noise and fill small gaps.
4. **Separate**: A distance transform, local peak detection, and watershed segmentation split nearby or overlapping objects.
5. **Measure**: Contours are filtered by area and their centroids are calculated.
6. **Classify**: The contour polygon approximation determines the shape and area-based size.
7. **Track**: Euclidean centroid distances associate detections with existing object IDs.
8. **Display**: Shape names, size labels, centroids, and object IDs are drawn on the frame.

## Getting Started


Clone the repository and enter the project directory:

```bash
git clone <repository-url>
cd polytracker
```

Because the source modules use local imports and the default recording path is relative to `src/`, run the application from that directory.

### Requirements

Install the dependencies from the repository root:

```bash
python -m pip install -r requirements.txt
```

### Webcam

A working camera is required for webcam mode.

```bash
cd src
python -c "from main import execute; execute('camera')"
```

### Video File

The default `execute()` call expects a video at:

```text
demo/exp2.mp4
```

relative to the repository root.

Place the recording at that location, then run:

```bash
cd src
python main.py
```

Press `q` to close the preview window.

> The `demo/` directory and `demo/exp2.mp4` are not currently included in the repository.

## Configuration

The main tracking parameters are in [`src/main.py`](src/main.py):

| Parameter | Default | Purpose |
| --- | ---: | --- |
| `maxDisappeared` | `5` | Frames an object may remain missing before its ID is removed |
| `min_object_distance` | `40` | Minimum distance used to find watershed seed points |

The active detector in [`src/detectObjects.py`](src/detectObjects.py) uses these default HSV bounds:

```python
lower_color_bound = np.array([95, 50, 0])
upper_color_bound = np.array([115, 255, 255])
```

This range targets a blue region in HSV color space. Adjust the bounds, minimum contour area, and watershed parameters for a specific camera, background, or object set.

## Core Components

### [`DetectObjects`](src/detectObjects.py)

Performs HSV masking, noise reduction, distance-transform watershed segmentation, contour extraction, centroid calculation, shape recognition, and result annotation.

### [`TrackCentroids`](src/trackCentroids.py)

Uses Euclidean distance between detected and previously known centroids to match detections across frames. Tracks disappearances and deregisters objects after the configured number of missed frames.

### [`IdentifyObjects`](src/identifyObjects.py)

Uses OpenCV contour approximation to classify triangle, rectangle/square, pentagon, and circle-like contours. Contour area thresholds provide coarse size labels.

## Known Limitations

- Detection is tuned to a controlled environment and a blue HSV color range.
- Tracking relies on centroid movement and nearest-distance matching; it does not perform appearance-based re-identification.
- Close or rapidly crossing objects can be misassociated.
- Polygon recognition uses coarse contour and area thresholds.
- No automated test suite or dependency lock file is currently provided.



## Documentation

Project pipeline diagrams are available in [`docs/project_pipeline.drawio`](docs/project_pipeline.drawio) and [`docs/pipeline.drawio`](docs/pipeline.drawio). Additional project evaluation and presentation materials are stored in `docs/`.
