# LiDAR Object Detection & Tracking

![LiDAR Visualization](https://img.shields.io/badge/LiDAR-Detection%20%26%20Tracking-blue)

A robust pipeline for object detection and tracking using solid-state LiDAR data (Blickfeld). The project processes raw point cloud frames, detects and classifies objects (cars, pedestrians, fences, houses, treetops), and tracks their movement using a multi-object Kalman filter. The pipeline includes advanced preprocessing, ground removal, clustering, classification, and visualization (2D/3D), with performance metrics such as label stability (CCR) and false alarm rate (FAR).

---

## Features
- **Raw LiDAR Data Ingestion**: Handles large-scale CSV point cloud frames.
- **Preprocessing**: Ego-vehicle removal, voxel downsampling, statistical outlier filtering.
- **Ground Removal**: RANSAC-based ground plane fitting and removal.
- **Clustering & Classification**: DBSCAN clustering and size/shape-based object classification.
- **Multi-Object Tracking**: Kalman filter-based tracking with Hungarian assignment.
- **Visualization**: 2D/3D plots, animations, and export to GIF/MP4.
- **Metrics**: Label stability (CCR), false alarm rate (FAR), and more.

---

## Project Structure
```
main.ipynb           # Main notebook (run this)
dataset/             # LiDAR CSV frames (see below)
lidar_output/        # Output images, plots, and animations
README.md            # This file
```

---

## Get Started

### 1. Install Dependencies

```bash
pip install numpy pandas matplotlib scikit-learn filterpy imageio imageio-ffmpeg pillow scipy
```

### 2. Prepare Dataset
- Place the provided dataset folders inside the `dataset/` directory as shown above.

### 3. Run the Pipeline
- Open `main.ipynb` in Jupyter or VS Code and run all cells sequentially.
- Output images, animations, and plots will be saved in the `lidar_output` directory in your home folder.

---

## 2. Prepare Dataset
- Create a folder named ```dataset``` in the project root.
- Add the provided dataset folders and CSV files inside the dataset directory.
- The folder structure should look like this

```
dataset/
    192.168.26.26_2020-11-25_20-01-45_frame-1899_part_1/
        ...
    192.168.26.26_2020-11-25_20-01-45_frame-2155_part_2/
        ...
    192.168.26.26_2020-11-25_20-01-45_frame-2414_part_3/
    192.168.26.26_2020-11-25_20-01-45_frame-2566_part_4/
```
<mark style="background-color:rgb(242, 255, 0)">Due to large file size, the dataset  cannot be upload due to github memory limit</mark>

## Architecture Overview

1. **Sanity Check & Data Loading**
   - Loads raw CSV frames, checks for artifacts (NaN, Inf, duplicates, noise).
   - Visualizes point distributions and data quality.
2. **Preprocessing**
   - Removes ego-vehicle points, downsamples with voxel grid, and filters outliers.
3. **Ground Removal**
   - Fits a ground plane using RANSAC and removes ground points.
   - Applies a height filter to retain object points.
4. **Clustering & Classification**
   - Uses DBSCAN for 3D clustering.
   - Classifies clusters by size and shape into cars, pedestrians, fences, houses, treetops, or unknown.
5. **Detection Visualization**
   - Plots detected objects with bounding boxes and labels in BEV and side views.
6. **Multi-Object Tracking**
   - Tracks objects using a constant-velocity Kalman filter.
   - Assigns detections to tracks using the Hungarian algorithm.
   - Handles track lifecycle (birth, confirmation, deletion) and velocity-based reclassification (static/moving).
7. **Tracking Visualization**
   - Renders per-frame tracking results in 2D (BEV/side) and 3D perspective.
   - Exports animations (GIF/MP4) for the full sequence.
8. **Performance Metrics**
   - Computes label stability (CCR), motion consistency, false alarm rate (FAR), and multi-feature consistency score (MFCS).
   - Provides summary statistics and plots for evaluation.

---

## Example Output

<p align="center">
  <img src="lidar_output/01_raw_frame_1849.png" width="400"/>
  <img src="lidar_output/02_preprocessing_1849.png" width="400"/>
</p>

---

## References
- [Blickfeld LiDAR Documentation](https://www.blickfeld.com/)
- [DBSCAN Clustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.DBSCAN.html)
- [Kalman Filter (filterpy)](https://filterpy.readthedocs.io/en/latest/)

---

## License

This project is for research and educational purposes.

---

## Acknowledgements
- Open source libraries: NumPy, pandas, scikit-learn, filterpy, matplotlib, imageio, etc.
