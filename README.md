# Road Damage Detection using YOLOv8

This project uses the YOLOv8 model to detect and segment road damages from video frames. It leverages a custom-trained model (`best.pt`) and processes video files to visualize detected damages with bounding boxes and class labels.

## Features
- Road damage detection and segmentation using YOLOv8
- Processes video files and displays results frame-by-frame
- Visualizes detected damages with contours and class names

## Requirements
- Python 3.8+
- OpenCV
- NumPy
- Ultralytics YOLOv8
- cvzone

## Installation
1. Clone this repository:
   ```sh
   git clone <your-repo-url>
   cd <repo-folder>
   ```
2. (Optional) Create and activate a virtual environment:
   ```sh
   python -m venv Yolo8
   .\Yolo8\Scripts\activate
   ```
3. Install dependencies:
   ```sh
   pip install ultralytics opencv-python numpy cvzone
   ```

## Usage
1. Place your trained YOLOv8 model weights (`best.pt`) in the project folder.
2. Place your input video (e.g., `p.mp4`) in the project folder.
3. Run the detection script:
   ```sh
   python test.py
   ```
4. The script will display the processed video frames with detected damages. Press `q` to exit.

## File Structure
- `test.py` : Main script for running detection on video
- `best.pt` : Trained YOLOv8 model weights
- `p.mp4` : Example input video
- `road_damage_detection.ipynb` : Jupyter notebook for experiments
- `al road damage detection 3.v1i.yolov8/` : Dataset folder
- `Yolo8/` : Python virtual environment (optional)

## Dataset
The dataset is organized in the `al road damage detection 3.v1i.yolov8/` folder, with separate directories for training, validation, and testing images and labels. See `README.dataset.txt` for more details.

## Model Training
Model training is performed using the Ultralytics YOLOv8 framework. For training instructions, refer to the [Ultralytics YOLOv8 documentation](https://docs.ultralytics.com/).

## License
This project is for academic and research purposes.

## Acknowledgements
- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)
- [OpenCV](https://opencv.org/)
- [cvzone](https://www.cvzone.com/)

---
Feel free to contribute or raise issues!

