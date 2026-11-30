
# Illegal Parking Detection and Enforcement Route Prioritization

Digital Image Processing (PCD) Final Project — Group 2

**Universitas Gadjah Mada | Computer Science | 2026**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This project explores how classical digital image processing can be used to detect potential illegal parking from traffic camera footage and help enforcement officers prioritize which locations to inspect.

The system combines digital image processing with tabular Q-learning. It detects stationary objects within a designated no-parking zone, estimates road obstruction, and recommends an inspection order.

No deep learning is used in this project.

## Methodology

### 1. Digital Image Processing

- Image acquisition from traffic camera footage
- Grayscale conversion and image enhancement
- Background subtraction
- Thresholding and binary segmentation
- Morphological operations
- Feature extraction and object tracking
- Parking duration and road obstruction estimation

### 2. Enforcement Route Prioritization

- Tabular Q-learning
- Alert severity and travel cost estimation
- Inspection route recommendation
- Comparison with baseline routing strategies

### System Workflow

```mermaid
flowchart TD
    A[Traffic Camera Footage] --> B[Image Preprocessing]
    B --> C[Background Subtraction]
    C --> D[Segmentation and Morphology]
    D --> E[Feature Extraction and Tracking]
    E --> F[Potential Parking Alerts]
    F --> G[Tabular Q-Learning]
    G --> H[Recommended Inspection Route]
```

## Experimental Results

The image processing pipeline was evaluated using night-time traffic footage, while the Q-learning model was evaluated through simulated routing scenarios.

The system is intended to support inspection decisions rather than automatically confirm parking violations. Human verification is still required.

## Project Deliverables

| Deliverable | Description |
|---|---|
| [Project Proposal](<Digital Image Processing(PCD)_Proposal_Group2.pdf>) | Initial problem formulation and proposed methodology |
| [Jupyter Notebook](<illegal_parking_detection_v2.ipynb>) | Final project implementation |
| [IEEE Final Report](<PCD_FinPro_Group2_IEEE.pdf>) | Methodology, experiments, results, and discussion |
| [Presentation Slides](<PCD_Group2_Presentation.pdf>) | Final project presentation |
| [Video Presentation](<video presentation.mp4>) | Recorded group presentation |

## How to Run

1. Download the Jupyter Notebook from this repository.
2. Open it in Google Colab.
3. Prepare the required video inputs as described in the notebook.
4. Run the cells in order.

## Technologies Used

- Python
- OpenCV
- Jupyter Notebook / Google Colab
- Classical Digital Image Processing
- Tabular Q-Learning

## Group Members

| No. | Name |
|---|---|
| 1 | Alif Ryanatha Azhar Suryanto |
| 2 | Muhammad Reshma Ramadhan |
| 3 | Pannayaka Janggleng Renggo Loekito |
| 4 | Harsha Danendra Priotomo |
| 5 | Ni Wayan Regina Raytana Putri |


## Google Drive

All project materials, including the implementation notebook, final report, presentation slides, and recorded presentation, are also available on Google Drive.

[![Google Drive](https://img.shields.io/badge/Google_Drive-Project_Files-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1IVvdXqTpbuNlqmXC3QX2rq5hxdzA3lD1?usp=drive_link)

## Academic Context

Developed as a group final project for the Digital Image Processing (PCD) course at the Department of Computer Science and Electronics, Faculty of Mathematics and Natural Sciences, Universitas Gadjah Mada.

November 2026.
