# Medical Video Segmentation — MSU Capstone

**Course:** CMSE 495 — Experiential Learning in Data Science | Spring 2026  
**Partner:** Henry Ford Health System  
**Project Title:** Improving Technique Training Through Synchronized Video and Motion Analysis

> **Note:** This repository contains only documentation and methodology descriptions. No data, model weights, or proprietary code from Henry Ford Health is included, in compliance with a signed NDA and IP agreement.

---

## Project Overview

This capstone project builds on prior semester work by integrating synchronized video analysis with motion tracking sensor data to improve the identification of key procedural steps during **Rapid Ultrasound in Shock (RUSH)** medical exams.

RUSH exams are used to quickly diagnose shock in patients by scanning the heart, vascular system, and vessels with an ultrasound probe. Training clinicians to perform this exam consistently is time-intensive because it typically requires an instructor to be present. This project explores whether machine learning and computer vision can automate the detection of key procedural steps — reducing the need for manual oversight in training.

---

## My Role

**HMM Team & Github Lead** — 5-person team

- Maintained reproducibility standards across the full codebase
- Led peer code review and ensured pipeline consistency from ingestion to evaluation
- Coordinated team documentation and contributed to model evaluation and analysis

---

## Technical Approach

### Data Sources (de-identified)
- Over-the-shoulder (OTS) videos of clinicians performing RUSH procedures
- Ultrasound video streams
- Motion tracking data from wrist-worn accelerometers

### Pipeline

```
Raw Video → Optical Flow Extraction → Feature Matrix → HMM Segmentation → RUSH Point Labels
                                                              ↑
                                              Motion Tracking Features (fused)
```

### Methods
- **Optical flow** (dense) to extract motion magnitude, direction, and flow vectors from video frames
- **Hidden Markov Models (HMM)** for temporal segmentation — identifying when each RUSH exam point occurs
- **Multimodal fusion** of video-derived features and accelerometer-based motion tracking features
- **Hyperparameter tuning** via duration weight sweep across model configurations

### Evaluation Metrics
- F1 Score
- RMSE
- Mean / Median / Max Timing Error (seconds)
- Precision and Recall per RUSH exam point

---

## Key Findings

- Optical flow combined with HMM segmentation successfully identified RUSH procedural steps from video alone
- Fusing motion tracking features with video features improved robustness in ambiguous segments
- Duration weighting in the HMM had a measurable impact on segmentation timing accuracy

---

## Skills Applied

`Python` `OpenCV` `Optical Flow` `Hidden Markov Models` `Signal Processing`  
`Feature Engineering` `Model Evaluation` `Healthcare ML` `Team Collaboration` `Technical Documentation`

---

## Team

Araynah Dover · Jonathan Dela Cruz · Kendall Lesure · Vu Song Thuy, Nguyen · Shanze Owais · (5-person team)  
Faculty Advisors: Dr. Justin Gambrell & Dr. Dirk Colbry — Michigan State University  
Community Partner: Henry Ford Health System

---

*Michigan State University | CMSE 495 | Spring 2026*
