# AI Vision Cable Quality Checker

Internship project. A computer vision system that checks the wires and connector housing of cable assemblies. This repository contains the project summary and technical documentation. Client details, the dataset and the code are not included

## What it does
A USB camera captures the cable. An AI model finds each wire and the connector housing. The application puts the wire colours in order and compares them with the stored specification.

| Result | Meaning |
|---|---|
| PASS | The sequence matches and the required checks are met |
| FAIL | The sequence or another confirmed requirement does not match |
| REVIEW | The result is uncertain and needs a manual check |

```
Camera -> OpenCV -> AI model on edge device -> wire order check -> PASS / FAIL / REVIEW -> dashboard
```

## Dataset and model
- 333 images with 1,655 annotations
- Annotation split: 1,162 train, 332 validation, 161 test
- 9 classes: 8 wire colours and the connector housing

| Test metric | Score |
|---|---|
| mAP@50 | 98.0% |
| Precision | 98.0% |
| Recall | 91.3% |
| F1 | 94.4% |

## Tools
Python 3.11, OpenCV, PyTorch, Ultralytics YOLO, Roboflow, Streamlit, SQLite, HailoRT

## Limitations
- Lighting, camera placement and cable position affect performance.
- Confidence can vary between wire colours.
- Physical damage detection is not a validated feature.
