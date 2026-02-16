# Car Damage Detection using YOLOv8

Automated car damage detection system using deep learning.

## Features
- YOLOv8 object detection
- 5 damage categories: headlamp, front_bumper, hood, door, rear_bumper
- Complete ML pipeline from data preprocessing to inference

## Technologies
- Python
- PyTorch
- YOLOv8
- OpenCV

## Usage

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Explore data:
```bash
python 1_explore_data.py
```

3. Convert format:
```bash
python 2_convert_to_yolo.py
```

4. Train model:
```bash
python 3_train_model.py
```

5. Evaluate:
```bash
python 4_evaluate_model.py
```

6. Run predictions:
```bash
python 5_predict.py
```

## Results
- mAP@0.5: 0.72
- Precision: 0.78
- Recall: 0.69

## License
MIT
