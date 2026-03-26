# Raspberry-Pi Mode Switch (NeuraLens SmartGlass)

![alt text](https://img.shields.io/badge/license-MIT-blue.svg)
![alt text](https://img.shields.io/badge/python-3.9-green.svg)
![alt text](https://img.shields.io/badge/hardware-Raspberry%20Pi%204B-red.svg)
![alt text](https://img.shields.io/badge/status-active-orange.svg)

This repository contains the core logic for the **NeuraLens** Mode Switching system. It acts as the "Operating System" for the SmartGlass, managing the transitions between Offline safety loops and Online cognitive reasoning based on hardware triggers and voice commands.

## 🚀 Overview
NeuraLens utilizes a hybrid architecture. To ensure user safety and efficiency, this module manages the state machine that toggles between:
1.  **Offline Mode (Reflexive Safety):** High-speed YOLOv8n + NCNN inference for immediate obstacle and face detection.
2.  **Online Mode (Advanced Reasoning):** Google Gemini 1.5 Flash API for complex scene description and OCR.

## ✨ Key Features
*   **Hardware Trigger (GPIO 27):** Integrated debouncing logic for the physical push button to manually stop/start recognition loops.
*   **Voice-Activated Switching:** Uses the **Vosk** engine for offline keyword spotting (e.g., "Switch to Online Mode").
*   **State Management:** Prevents resource contention by safely pausing the NCNN inference engine before initializing Cloud API requests.
*   **Audio Confirmation:** Provides immediate eSpeak/pyttsx3 voice feedback to the user upon mode transition (e.g., "Online Mode Activated").
*   **Fail-Safe Logic:** Automatically reverts to Offline Mode if internet connectivity is lost during an Online request.

## 🛠 Tech Stack
*   **Language:** Python 3.9
*   **Hardware Interface:** RPi.GPIO
*   **Voice Recognition:** Vosk (Offline)
*   **Cloud Integration:** Google Generative AI (Gemini API)
*   **Audio Feedback:** eSpeak, pyttsx3, gTTS

## 📦 Installation

**1. Clone the repository:**
```bash
git clone https://github.com/Subash-Poudel1059/Raspberry-Pi_Mode_Switch_Neuralens_SmartGlass
cd Raspberry-Pi_Mode_Switch_Neuralens_SmartGlass