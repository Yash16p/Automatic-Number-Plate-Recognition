### Automatic Number Plate Recognition (ANPR) with YOLOv8

This repository implements a simple ANPR pipeline:
- **Vehicle detection** with YOLOv8 (COCO classes)
- **License plate detection** with a custom YOLO model
- **OCR** of cropped license plates using EasyOCR
- **Multi-object tracking** using SORT
- **CSV export** of per-frame results, optional interpolation for missing frames, and a final **video visualization** overlay

### Repository structure
- `main.py`: Runs detection + tracking + OCR on `sample.mp4` and writes `test.csv`.
- `add_missing_data.py`: Interpolates missing frames between detections and writes `test_interpolated.csv`.
- `visualize.py`: Renders an annotated video `out.mp4` using `test_interpolated.csv`.
- `util.py`: OCR utilities, post-processing, CSV writer, and car/plate association logic.
- `requirements.txt`: Pinned dependencies.

### Requirements
- Python 3.10–3.11 recommended
- Windows 10/11 (tested), should also work on Linux/macOS with minor adjustments
- GPU optional. This setup runs on CPU by default (EasyOCR is initialized with `gpu=False`).

Install dependencies:
```bash
python -m venv .venv
.venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Models and assets
- COCO detector: `yolov8n.pt` is downloaded automatically by `ultralytics` on first run.
- License plate detector: place your model at `./models/license_plate_detector.pt`.
  - Use your own trained YOLOv8 plate model, or any compatible `.pt` file.
- Input video: place a video at `./sample.mp4` (or change the path in scripts).
- SORT tracker: the code imports `from sort.sort import *`.
  - Ensure a `sort` package/directory is available at `./sort/` with the standard SORT implementation (`sort.py`, etc.).
  - If you don’t have it, clone or copy a SORT implementation into `./sort/` so that `sort/sort.py` provides a `Sort` class.

Expected minimal layout:
```
./
  main.py
  add_missing_data.py
  visualize.py
  util.py
  requirements.txt
  sample.mp4
  models/
    license_plate_detector.pt
  sort/
    sort.py  (and any required tracker utils)
```

### How it works (high level)
- `main.py`:
  - Loads YOLOv8 COCO model and the license plate detector.
  - Reads frames from `sample.mp4`.
  - Detects vehicles (COCO classes [2, 3, 5, 7] → car, motorbike, bus, truck).
  - Tracks them with SORT to assign stable `car_id`s.
  - Detects license plates, associates each plate to its enclosing vehicle.
  - Crops, binarizes the plate and runs EasyOCR → plate text + confidence.
  - Writes rows to `test.csv` with per-frame results.
- `add_missing_data.py`:
  - Loads `test.csv`.
  - Interpolates bounding boxes across frame gaps per `car_id`.
  - For imputed frames, sets plate text/score to 0; preserves originals for observed frames.
  - Writes `test_interpolated.csv`.
- `visualize.py`:
  - Loads `test_interpolated.csv` and `sample.mp4`.
  - For each frame, draws vehicle border, plate bbox, crops best plate image per `car_id`, and overlays the best plate text.
  - Writes `out.mp4`.

### Sample video
- You can download a sample traffic video from Pexels: [Traffic flow in the highway](https://www.pexels.com/video/traffic-flow-in-the-highway-2103099/).
- Save it as `sample.mp4` in the repository root (or update paths in the scripts).

### Usage
1) Run detection + OCR → write CSV
```bash
python main.py
```
- Output: `test.csv`

2) Interpolate missing frames
```bash
python add_missing_data.py
```
- Output: `test_interpolated.csv`

3) Render annotated video
```bash
python visualize.py
```
- Output: `out.mp4`

### CSV schema
`test.csv` and `test_interpolated.csv` share the header:
```
frame_nmr,car_id,car_bbox,license_plate_bbox,license_plate_bbox_score,license_number,license_number_score
```
- **frame_nmr**: frame index
- **car_id**: stable ID from SORT
- **car_bbox**: `[x1 y1 x2 y2]` (stringified)
- **license_plate_bbox**: `[x1 y1 x2 y2]` (stringified)
- **license_plate_bbox_score**: confidence from plate detector (0 for imputed rows)
- **license_number**: OCR’d plate text (0 for imputed rows)
- **license_number_score**: OCR confidence (0 for imputed rows)

### Configuration tips
- Change the input video path in:
  - `main.py`: `cv2.VideoCapture('./sample.mp4')`
  - `visualize.py`: `video_path = 'sample.mp4'`
- Replace `yolov8n.pt` with a different YOLOv8 model if needed.
- Update the vehicle classes in `main.py` via `vehicles = [2, 3, 5, 7]`.
- EasyOCR runs with `gpu=False` in `util.py`. Set up CUDA and change to `gpu=True` if desired.

### Troubleshooting
- **ModuleNotFoundError: sort.sort**
  - Ensure a `sort` directory exists with a `sort.py` that defines `Sort`. Import path should be `sort/sort.py`.
- **Models not found**
  - Place `license_plate_detector.pt` at `./models/`.
  - `yolov8n.pt` downloads automatically; if blocked, manually download and point to it in `main.py`.
- **OpenCV video read fails**
  - Verify `sample.mp4` exists and is decodable; try different codec or path.
- **Slow inference/OOM**
  - Use smaller YOLO model (`yolov8n.pt`), reduce frame size before inference, or run on GPU.
- **EasyOCR accuracy**
  - OCR assumes a 7-character pattern with alphanumeric corrections. Adjust `util.py` if your plate formats differ.
- **Unicode/locale issues on Windows terminal**
  - Run in a UTF-8 environment or redirect output to file.

### Notes
- This code is a minimal reference implementation. For production, consider:
  - Robust data handling, batched inference, async pipelines
  - Model quantization/acceleration
  - Region-specific plate formats and better OCR post-processing
  - Stronger tracking (e.g., DeepSORT/ByteTrack) and ID re-association

### License
See `LICENSE` for details.
