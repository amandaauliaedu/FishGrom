# 🐟 FishGrom: Non-Contact Fish Monitoring Using Binocular Stereo Vision

FishGrom is a prototype system designed to automatically detect, count, and measure milkfish (*Chanos chanos*) using **Binocular Stereo Vision** and **Computer Vision** techniques. The system aims to improve efficiency in aquaculture monitoring by replacing manual measurement and counting processes with an automated, real-time solution.

This project was developed as part of the **Program Kreativitas Mahasiswa (PKM-KC)** and is intended for research, educational, and community service purposes.

---

## 📖 Overview

Monitoring fish growth in aquaculture is traditionally performed manually, requiring significant time, labor, and human intervention. FishGrom provides an alternative solution by utilizing a binocular camera and image processing algorithms to automatically:

- Detect milkfish objects
- Count the number of fish
- Measure fish dimensions in centimeters
- Display measurement results in real-time

The system is portable, lightweight, and designed for use in both laboratory-scale aquariums and actual fish ponds.

---

## ✨ Features

- 🎥 Real-time object detection
- 📏 Automatic fish size measurement
- 🔢 Automatic fish counting
- 📊 Average fish size calculation
- 💾 Measurement data storage
- 🖥 User-friendly graphical interface
- ⚙ Camera calibration mode
- 🔍 Image normalization and threshold adjustment
- 📈 Real-time monitoring display

---

## 🏗 System Architecture

The FishGrom prototype consists of:

- Binocular Stereo Vision Camera (2 MP)
- STB B860H (Linux Armbian)
- 7-inch LCD Display
- Power Bank (20,000 mAh)
- Adjustable PVC frame
- Underwater lighting

The binocular camera captures fish images from two viewpoints. The captured frames are processed using OpenCV to detect contours, calculate object dimensions, and estimate the average fish size.

---

## 🛠 Technologies Used

### Programming Language

- Python

### Libraries

- OpenCV
- NumPy
- Pandas
- Tkinter
- CustomTkinter

### Hardware

- Binocular Stereo Camera
- STB B860H
- Mini LCD Display
- Power Bank
- PVC Frame

---

## 📂 Project Structure

```
FishGrom/
│
├── camruler.py          # Main measurement and detection program
├── frame_capture.py     # Camera thread management
├── frame_draw.py        # Drawing utilities
├── gui.py               # Graphical User Interface
├── camruler_cal.csv     # Camera calibration data
├── camruler_config.csv  # Configuration settings
└── README.md
```

---

## ⚙ How It Works

1. Position the binocular camera above the observation area.
2. Adjust camera focus and lighting.
3. Perform camera calibration.
4. Start the FishGrom application.
5. Capture real-time video.
6. Detect fish objects using contour detection.
7. Measure object dimensions.
8. Count detected fish.
9. Display and save measurement results.

---

## 📐 Prototype Specifications

### Mechanical

| Specification | Value |
|--------------|-------|
| Height | 1 meter |
| Length | 80 cm |
| Width | 30 cm |
| Weight | 1.5 kg |
| Material | PVC & Plastic |

### Electrical

| Component | Specification |
|-----------|--------------|
| Camera | Binocular Stereo Vision 2 MP |
| Display | 7-inch LCD |
| Controller | STB B860H |
| Battery | 20,000 mAh Power Bank |

### Operational

- Voltage: **12 V**
- Operating Time: **≈5 hours**

---

## 🧠 Image Processing Pipeline

```
Video Capture
      │
      ▼
Image Normalization
      │
      ▼
Gaussian Blur
      │
      ▼
Thresholding
      │
      ▼
Contour Detection
      │
      ▼
Bounding Box
      │
      ▼
Fish Measurement
      │
      ▼
Fish Counting
      │
      ▼
Display & Save Results
```

---

## 🖥 User Interface

The application provides:

- Start / Stop Monitoring
- Camera Calibration
- Live Detection Display
- Object Count
- Average Fish Length
- Data Recording

---

## 📊 Output

The system generates:

- Number of detected fish
- Fish width
- Fish height
- Fish area
- Average fish size
- Measurement history

Data can be exported into CSV format.

---

## 🚀 Installation

Clone this repository:

```bash
git clone https://github.com/yourusername/FishGrom.git
cd FishGrom
```

Install dependencies:

```bash
pip install opencv-python
pip install numpy
pip install pandas
pip install customtkinter
```

Run the application:

```bash
python gui.py
```

---

## 📷 Calibration

Before performing measurements:

1. Place a ruler inside the camera view.
2. Enter calibration mode.
3. Match pixel distance to the real-world distance.
4. Save calibration data.

Proper calibration significantly improves measurement accuracy.

---

## ⚠ Troubleshooting

### Fish Not Detected

- Check camera position.
- Improve lighting.
- Clean the camera lens.
- Adjust camera focus.

### Inaccurate Measurements

- Recalibrate the camera.
- Ensure sufficient illumination.
- Verify camera alignment.

---

## 🎯 Applications

FishGrom can be used for:

- Aquaculture monitoring
- Fish farming
- Fisheries research
- Smart aquaculture
- Educational laboratories
- Community service projects

---

## 📈 Future Improvements

- Deep Learning-based fish detection
- YOLO object detection integration
- Multi-species classification
- Cloud database integration
- IoT implementation
- Mobile application
- Real-time dashboard
- Automatic growth prediction

---

## 👥 Authors

Developed by the **FishGrom Team**

Department of Data Science  
Universitas Pembangunan Nasional "Veteran" Jawa Timur

---

## 📄 License

This project is intended for educational, research, and community service purposes.

Please cite or acknowledge the authors when using this project in academic publications or derivative works.

---

## 🙏 Acknowledgements

- Universitas Pembangunan Nasional "Veteran" Jawa Timur
- Program Kreativitas Mahasiswa (PKM-KC)
- Ministry of Education, Culture, Research, and Technology of Indonesia
- OpenCV Community
- Python Software Foundation
