# Chest X-Ray Image Processing and Quantitative Analysis

A Python-based medical image processing project exploring preprocessing, image enhancement, edge detection, filtering and quantitative image quality assessment using chest X-ray images.

## Project Overview

Medical imaging plays an important role in modern healthcare, particularly in the investigation and assessment of respiratory diseases. The quality and characteristics of medical images can influence subsequent analysis and computer-aided diagnostic research.

This project implements a structured and reproducible image processing pipeline for chest X-ray images using Python and computer vision libraries.

The study applies multiple image processing techniques to a dataset of 5,856 chest X-ray images classified into NORMAL and PNEUMONIA categories. It investigates image intensity characteristics, contrast enhancement, edge information and the effects of different filtering methods.

The project focuses on medical image processing and quantitative analysis rather than the development of a trained diagnostic or classification model.

## Project Objectives

- Develop a modular Python pipeline for medical image loading and preprocessing.
- Convert chest X-ray images into grayscale representations for subsequent analysis.
- Investigate image intensity distributions through histogram analysis.
- Apply histogram equalisation and Contrast Limited Adaptive Histogram Equalisation (CLAHE).
- Detect image edges using the Canny edge detection algorithm.
- Apply Gaussian and median filtering techniques.
- Evaluate image quality using quantitative metrics.
- Compare image characteristics between NORMAL and PNEUMONIA categories.
- Generate visualisations and statistical summaries to support interpretation.

## Dataset

The project uses the **Chest X-Ray Images (Pneumonia)** dataset by Paul Mooney, available through Kaggle.

Dataset source: https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia

### Dataset distribution

| Dataset split | NORMAL | PNEUMONIA | Total |
|---|---:|---:|---:|
| Training | 1,341 | 3,875 |
