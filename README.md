# VoiceBot – AI Voice-Controlled Robot & Object Detection

<p align="center">
  <img src="voicebot_logo.png" width="140" alt="VoiceBot Logo">
</p>

<h3 align="center">
  An intelligent robotic assistant combining voice recognition, real-time object detection and ESP32-based robot control.
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8--3.10-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/GUI-Kivy-00AEEF?logo=kivy&logoColor=white" alt="Kivy">
  <img src="https://img.shields.io/badge/AI-YOLOv5-00FFFF?logo=pytorch&logoColor=black" alt="YOLOv5">
  <img src="https://img.shields.io/badge/Vision-OpenCV-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Voice-SpeechRecognition-8A2BE2" alt="Speech Recognition">
  <img src="https://img.shields.io/badge/Hardware-ESP32-E7352C?logo=espressif&logoColor=white" alt="ESP32">
  <img src="https://img.shields.io/badge/Communication-Wi--Fi-orange" alt="Wi-Fi">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License">
</p>

---

## 1. Project Overview

**VoiceBot** is an intelligent robotic control application developed using Python, Kivy, computer vision and embedded systems technologies.

The project combines voice recognition and visual object detection to provide an interactive way to control a mobile robot.

Through a graphical interface, users can issue voice commands such as *forward*, *backward*, *left* and *right*. These commands are transmitted over Wi-Fi to an ESP32 microcontroller, which controls the robot's motors.

At the same time, a webcam provides live images that are processed by a YOLOv5 object detection model to identify objects in the surrounding environment.

The application is designed to support simultaneous voice interaction and camera-based object detection.

### Main Objectives

- Develop a graphical interface for intelligent robot interaction.
- Implement voice-command recognition.
- Integrate real-time object detection using YOLOv5.
- Establish wireless communication between Python and ESP32.
- Control robot movement through HTTP commands.
- Support multilingual interface and speech-recognition configurations.
- Explore the integration of artificial intelligence with embedded robotic systems.

## 2. Key Features

### Voice-Controlled Robot

Control the robot using spoken commands:

| Voice Command | Robot Action |
|---|---|
| Forward | Move forward |
| Backward | Move backward |
| Left | Turn left |
| Right | Turn right |

The application uses a microphone to capture audio and Google Speech Recognition to convert spoken commands into text.

Recognized commands are sent to the ESP32 through HTTP GET requests over the local Wi-Fi network.

### Real-Time Object Detection

- Live webcam acquisition using OpenCV.
- YOLOv5s pretrained object detection model.
- Frame-by-frame image inference.
- Bounding-box visualization.
- Object labels and confidence scores.
- Display of detected object names in the interface.
- Start and stop detection controls.

### Multilingual Support

The project includes language configurations for four languages:

| Language | Code |
|---|---|
| English | `en` |
| French | `fr` |
| Spanish | `es` |
| Arabic | `ar` |

### Text-to-Speech

The project includes a `pyttsx3`-based text-to-speech component.

- Spoken application feedback.
- Configurable speech rate.
- Configurable volume.
- Language-specific voice selection where compatible system voices are available.

### Graphical User Interface

- Login screen.
- Main control screen.
- Voice recognition controls.
- Object identification screen.
- Settings interface.
- Language selection.
- Voice feedback settings.
- Navigation between application screens.

### Simultaneous Processing

Voice recognition and object detection use separate processing mechanisms:

- Voice commands are handled using Python background threads.
- Camera updates and image processing are scheduled through Kivy's Clock.

This allows the application to handle voice interaction while the camera-based detection screen is active.

## 3. System Architecture

VoiceBot combines three main subsystems:

1. Voice interaction and command recognition.
2. Computer vision and object detection.
3. Embedded robot control through ESP32.

### Overall System Architecture

```mermaid
flowchart TD
    A["User"] --> B["VoiceBot Application"]
    B --> C["Kivy GUI"]

    C --> D["Voice Recognition"]
    C --> E["Object Detection"]

    D --> F["Microphone"]
    F --> G["SpeechRecognition"]
    G --> H["Google Speech Recognition"]
    H --> I["Command Processing"]

    I --> J["HTTP GET Request"]
    J --> K["Wi-Fi Network"]
    K --> L["ESP32 Web Server"]

    L --> M["L298N Motor Driver"]
    M --> N["DC Motors"]
    L --> O["Servo Motor"]

    E --> P["Webcam"]
    P --> Q["OpenCV"]
    Q --> R["YOLOv5s"]
    R --> S["Object Labels and Bounding Boxes"]
    S --> C
```

### Voice-Control Workflow

```mermaid
flowchart TD
    A["User Speaks"] --> B["Microphone"]
    B --> C["Audio Capture"]
    C --> D["Speech Recognition"]
    D --> E["Recognized Text"]
    E --> F{"Command?"}

    F -->|Forward| G["/forward"]
    F -->|Backward| H["/backward"]
    F -->|Left| I["/left"]
    F -->|Right| J["/right"]

    G --> K["HTTP Request"]
    H --> K
    I --> K
    J --> K

    K --> L["ESP32"]
    L --> M["Motor Control"]
    M --> N["Robot Movement"]
```

### Object Detection Workflow

```mermaid
flowchart TD
    A["Webcam"] --> B["OpenCV Camera Capture"]
    B --> C["Frame Acquisition"]
    C --> D["BGR to RGB Conversion"]
    D --> E["YOLOv5s Inference"]
    E --> F["Object Detection Results"]
    F --> G["Confidence Filtering"]
    G --> H["Bounding Box Generation"]
    H --> I["Object Labels"]
    I --> J["Kivy Camera Display"]
```

## 4. Technologies and Tools

| Technology | Role |
|---|---|
| Python | Main programming language |
| Kivy | Graphical interface |
| OpenCV | Camera acquisition and image processing |
| YOLOv5s | Deep-learning object detection |
| PyTorch | Model loading and inference |
| SpeechRecognition | Speech-to-text processing |
| Google Speech Recognition | Online voice recognition |
| PyAudio | Microphone audio acquisition |
| pyttsx3 | Text-to-speech engine |
| NumPy | Numerical processing |
| Requests | HTTP communication with ESP32 |
| Pillow | Image handling |
| YAML | Configuration management |
| Arduino IDE | ESP32 firmware development |
| ESP32 | Embedded robot controller |
| L298N | DC motor driver |

## 5. Hardware Architecture

### Main Components

| Component | Function |
|---|---|
| Computer | Runs the VoiceBot Python application |
| Microphone | Captures spoken commands |
| Webcam | Captures images for object detection |
| ESP32 | Receives wireless movement commands |
| L298N | Controls the DC motors |
| Two DC Motors | Drive the mobile robot |
| Servo Motor | Provides scanning-like movement |
| LED | Indicates successful Wi-Fi connection |

### ESP32 Hardware Configuration

The ESP32 firmware is implemented in Arduino C++ using:

```cpp
#include <WiFi.h>
#include <WebServer.h>
#include <ESP32Servo.h>
```

The ESP32 connects to the local Wi-Fi network and starts an HTTP server on port 80.

### HTTP Endpoints

| HTTP Endpoint | Function |
|---|---|
| `/` | Basic ESP32 connection test |
| `/forward` | Move the robot forward |
| `/backward` | Move the robot backward |
| `/left` | Turn the robot left |
| `/right` | Turn the robot right |

The current firmware executes each movement for approximately three seconds before stopping the motors.

### ESP32 Pin Configuration

| ESP32 GPIO | Connected Component | Function |
|---|---|---|
| GPIO18 | L298N IN1 | Motor control |
| GPIO19 | L298N IN2 | Motor control |
| GPIO5 | L298N IN3 | Motor control |
| GPIO27 | L298N IN4 | Motor control |
| GPIO25 | L298N ENA | Motor A speed |
| GPIO26 | L298N ENB | Motor B speed |
| GPIO14 | Servo | Servo control |
| GPIO2 | LED | Wi-Fi status indicator |

**Important:** Check the actual wiring and motor-driver configuration before powering the robot. Ensure the ESP32 and motor driver have an appropriate common ground and power supply.

## 6. Software Architecture

The project is divided into several Python modules, each responsible for a particular function.

### Repository Structure

```text
VoiceBot/
│
├── GUI.py
│
├── Speech_Reco.py
├── object_detection.py
├── voice_detection.py
├── language_support.py
├── my_utils.py
│
├── controlled_robot.ino
│
├── config.yaml
│
├── translations/
│   ├── en.json
│   ├── fr.json
│   ├── es.json
│   └── ar.json
│
├── src/
│
├── requirements.txt
├── LICENSE
├── README.md
│
└── voicebot_logo.png
```

### Main Python Modules

| File | Responsibility |
|---|---|
| `GUI.py` | Main Kivy application, screen navigation, voice-control integration and YOLOv5 camera interface |
| `Speech_Reco.py` | Voice recognition and command-processing utilities |
| `object_detection.py` | Separate OpenCV/PyTorch object-detection utility |
| `voice_detection.py` | Audio processing and voice activity detection using WebRTC VAD |
| `language_support.py` | Language configuration and translation management |
| `my_utils.py` | Configuration, logging, credentials and text-to-speech utilities |
| `controlled_robot.ino` | ESP32 Wi-Fi server, motor control, servo operation and HTTP endpoint handling |
| `config.yaml` | Application configuration |
| `requirements.txt` | Python package dependencies |
| `translations/` | Language translation files |

## 7. Installation and Setup

### Prerequisites

**Hardware**

- Computer with microphone and webcam.
- ESP32 development board.
- L298N motor driver.
- Two DC motors.
- Servo motor.
- Appropriate power supply.

**Software**

- Python 3.8–3.10.
- Arduino IDE.
- ESP32 board support package.
- Git.
- Local Wi-Fi network.

### Step 1 – Clone the Repository

```bash
git clone https://github.com/hadil-ftini/VoiceBot.git

cd VoiceBot
```

### Step 2 – Create a Virtual Environment

**Windows:**

```powershell
python -m venv venv

venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv

source venv/bin/activate
```

### Step 3 – Install Python Dependencies

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

The repository specifies the following dependencies:

| Package | Version |
|---|---|
| Kivy | 2.2.1 |
| OpenCV | 4.8.0.76 |
| PyTorch | 2.0.1 |
| TorchVision | 0.15.2 |
| SpeechRecognition | 3.10.0 |
| pyttsx3 | 2.90 |
| NumPy | 1.24.3 |
| Requests | 2.31.0 |
| Pillow | 10.0.0 |
| PyAudio | 0.2.14 |

The `voice_detection.py` module also imports `webrtcvad`, which should be installed separately if you intend to use that module.

```bash
pip install webrtcvad
```

**Note:** PyAudio, PyTorch and Kivy installation can vary depending on your operating system and Python version.

### Step 4 – Install System Dependencies

**Ubuntu / Debian:**

```bash
sudo apt update

sudo apt install -y \
    python3-dev \
    portaudio19-dev \
    ffmpeg \
    libsdl2-dev \
    libsdl2-image-dev \
    libsdl2-mixer-dev \
    libsdl2-ttf-dev \
    espeak \
    espeak-ng
```

For macOS, install the relevant SDL2 and PortAudio dependencies using Homebrew.

### Step 5 – Configure the ESP32 IP Address

Open `GUI.py` and locate the ESP32 IP configuration:

```python
ESP32_IP = "192.168.46.16"
```

Replace the example address with the IP address assigned to your ESP32.

For example:

```python
ESP32_IP = "192.168.1.100"
```

Both the computer and ESP32 must be connected to the same local network.

**Security recommendation:** Do not commit personal IP configurations or Wi-Fi credentials to a public repository. Store private settings separately.

### Step 6 – Configure the ESP32

1. Open `controlled_robot.ino` in Arduino IDE.
2. Select the correct ESP32 board.
3. Configure your Wi-Fi credentials locally.
4. Verify the motor-driver and servo pin assignments.
5. Connect the ESP32 through USB.
6. Compile and upload the firmware.
7. Open the Serial Monitor at 115200 baud.
8. Check the Wi-Fi connection and printed IP address.

The firmware starts an HTTP server on port 80 after successfully connecting to Wi-Fi.

### Step 7 – Verify the ESP32 Connection

Open a terminal and test the root endpoint:

```bash
curl http://192.168.1.100/
```

Expected response:

```text
Hello from ESP32!
```

Replace the IP address with your actual ESP32 address.

**Caution:** The movement endpoints activate the motors. Test the robot with its wheels safely lifted or the robot secured before issuing movement commands.

### Step 8 – Verify the Camera and Microphone

Connect a webcam and microphone before launching the application.

**Test the webcam:**

```python
import cv2

cap = cv2.VideoCapture(0)

if cap.isOpened():
    ret, frame = cap.read()
    print("Camera working:", ret)
    cap.release()
else:
    print("Camera not accessible")
```

**Test the microphone:**

```python
import speech_recognition as sr

recognizer = sr.Recognizer()

with sr.Microphone() as source:
    print("Say something...")
    audio = recognizer.listen(source)

    print(recognizer.recognize_google(audio))
```

### Step 9 – Launch VoiceBot

```bash
python GUI.py
```

The Kivy application should start and display the login interface.

## 8. User Guide

### A. Login Screen

1. Launch VoiceBot.
2. Enter the configured login information.
3. Access the main application screen.

The current repository includes testing-oriented credential logic. Do not use it as a secure authentication system without implementing proper credential validation.

### B. Voice-Controlled Robot

1. Connect the computer and ESP32 to the same Wi-Fi network.
2. Verify the ESP32 IP address.
3. Open the main application screen.
4. Click **Start** to enable voice recognition.
5. Speak one of the supported movement commands.
6. The application recognizes the command and sends the corresponding HTTP request.
7. The ESP32 receives the request and controls the motors.

Click **Stop** to stop the voice-listening loop.

### C. Object Identification

1. Open the Object Identification screen.
2. Click **Identify**.
3. Allow the application to initialize the webcam.
4. The application loads the pretrained YOLOv5s model.
5. Camera frames are processed continuously.
6. Detected objects are displayed with bounding boxes and confidence scores.
7. Click **Stop** to stop the detection process.

**First-run note:** The YOLOv5 model is loaded using PyTorch Hub, so internet access may be needed to download the model and its dependencies the first time.

### D. Settings

The settings screen provides controls for:

- Voice volume.
- Speech rate.
- Voice feedback.
- Application navigation.

The language-management module provides configurations for English, French, Spanish and Arabic.

## 9. Object Detection: YOLOv5

VoiceBot uses the YOLOv5 object detection architecture.

YOLO stands for **You Only Look Once**. It is a family of deep-learning models designed to detect objects in images and video frames.

### Model Used

The main GUI loads the pretrained YOLOv5s model using:

```python
import torch

model = torch.hub.load(
    'ultralytics/yolov5',
    'yolov5s',
    pretrained=True
)
```

The `yolov5s` model is a small variant designed to provide a balance between inference speed and detection accuracy.

### Detection Pipeline

1. Capture a frame from the webcam.
2. Convert the frame from BGR to RGB.
3. Pass the frame to the YOLOv5 model.
4. Retrieve bounding-box predictions.
5. Filter detections using a confidence threshold of `0.25`.
6. Extract the detected object class and confidence score.
7. Draw bounding boxes and labels.
8. Update the Kivy interface.

### Detection Output

Each detected object includes:

- Object class.
- Confidence score.
- Bounding-box coordinates.

The current application uses the pretrained model's available object classes.

## 10. Voice Recognition and Multilingual Processing

### Speech Recognition

The application uses the Python `SpeechRecognition` library to capture microphone input and convert spoken words into text.

The recognition helper uses Google's online speech-recognition service.

| Language | Google Recognition Code |
|---|---|
| English | `en-US` |
| French | `fr-FR` |
| Spanish | `es-ES` |
| Arabic | `ar-SA` |

### Command Processing

After speech recognition, the application processes the resulting text and identifies the requested movement.

Example command-processing logic:

```python
if "forward" in text:
    send_command("forward")

elif "backward" in text:
    send_command("backward")

elif "left" in text:
    send_command("left")

elif "right" in text:
    send_command("right")
```

The main GUI's current voice-command loop uses these English command keywords. The multilingual recognition helper and translation resources provide additional language support, but multilingual command execution should be tested and integrated consistently before claiming that all four languages control the robot.

### Text-to-Speech

The project includes `pyttsx3` for local speech synthesis.

The voice engine attempts to select available system voices and configure speech rate and volume.

Available voices depend on the operating system and installed speech engines.

## 11. ESP32 Firmware and Robot Control

The ESP32 acts as a wireless HTTP server.

It receives requests from the Python application and translates them into motor-control operations.

### Communication Protocol

The Python application sends HTTP GET requests.

Example:

```python
import requests

ESP32_IP = "192.168.1.100"

def send_command(command):
    url = f"http://{ESP32_IP}/{command}"

    try:
        response = requests.get(url)
        print("Command:", command)
        print("Response:", response.text)

    except Exception as error:
        print("Communication error:", error)
```

### ESP32 HTTP Server

The Arduino firmware registers the following routes:

```cpp
server.on("/forward", []() {
    moveForward();
    delay(3000);
    stopMotors();
    server.send(200, "text/plain", "Moved Forward");
});

server.on("/backward", []() {
    moveBackward();
    delay(3000);
    stopMotors();
    server.send(200, "text/plain", "Moved Backward");
});

server.on("/left", []() {
    turnLeft();
    delay(3000);
    stopMotors();
    server.send(200, "text/plain", "Turned Left");
});

server.on("/right", []() {
    turnRight();
    delay(3000);
    stopMotors();
    server.send(200, "text/plain", "Turned Right");
});
```

### Servo Scanning

The ESP32 firmware also controls a servo motor connected to GPIO14.

The servo moves between 0° and 180° and returns to its initial position, producing a scanning-like movement.

This servo operation is independent of the YOLOv5 camera-based object detection pipeline.

## 12. Current Development Status

The repository contains the graphical application, YOLOv5 inference pipeline, voice-command integration and ESP32 firmware.

Some utilities and security-related components still require improvement.

| Component | Current Status |
|---|---|
| Kivy graphical interface | Implemented |
| Login screen | Implemented |
| Main application navigation | Implemented |
| Camera acquisition | Implemented |
| YOLOv5s model loading in GUI | Implemented |
| Object detection in GUI | Implemented |
| Bounding-box visualization | Implemented |
| Speech recognition | Implemented |
| English movement command handling | Implemented |
| HTTP communication with ESP32 | Implemented |
| ESP32 HTTP server | Implemented |
| L298N motor control | Implemented |
| Servo scanning | Implemented |
| Language configuration | Implemented |
| Multilingual command execution in main GUI | Requires further integration |
| Secure login and credential management | Requires improvement |
| Persistent application settings | Requires improvement |
| Separate `object_detection.py` utility | Incomplete |
| Fully integrated speech feedback | Requires further improvement |

## 13. Troubleshooting

### Microphone Problems

Possible causes:

- Microphone not connected.
- Incorrect audio input device.
- Missing PyAudio installation.
- Microphone permissions not granted.

Install PyAudio if necessary:

```bash
pip install PyAudio
```

### Camera Problems

- Check that the webcam is connected.
- Ensure another application is not using the camera.
- Verify that OpenCV can access camera index `0`.
- Check camera permissions.

### YOLOv5 Model Loading Problems

- Ensure an internet connection is available during initial model download.
- Verify PyTorch and TorchVision compatibility.
- Check that the YOLOv5 repository can be accessed.
- Verify that the computer has sufficient memory.

The main GUI currently loads `yolov5s`. Changing to a smaller model such as `yolov5n` would require modifying the model-loading function.

### ESP32 Connection Problems

- Check the ESP32 Wi-Fi connection.
- Confirm that both devices are connected to the same network.
- Verify the IP address in `GUI.py`.
- Confirm that the ESP32 server is running.
- Test the HTTP root endpoint before sending movement commands.

### Kivy Installation Problems

Kivy installation may require additional SDL2 dependencies, especially on Linux and macOS.

Consult the official installation documentation:

https://kivy.org/doc/stable/gettingstarted/installation.html

## 14. Privacy and Security

- Microphone audio is processed using the configured speech-recognition service.
- Google Speech Recognition requires internet connectivity.
- YOLOv5 inference is performed locally after the model has been loaded.
- ESP32 communication currently uses HTTP over the local network, without application-level authentication.
- Do not expose the ESP32 control server directly to the public internet.
- Do not commit Wi-Fi passwords, personal credentials or private configuration files.
- Replace the current testing-oriented login logic with secure authentication before deployment.

## 15. Future Improvements

Potential developments include:

- Integrate object detection results with voice feedback.
- Add multilingual movement commands.
- Add wake-word detection.
- Implement offline speech recognition.
- Add obstacle avoidance using distance sensors.
- Integrate ultrasonic sensors with the ESP32.
- Improve motor speed control using PWM.
- Add configurable movement duration.
- Implement a secure authentication mechanism.
- Add real-time robot status monitoring.
- Improve error handling and Wi-Fi reconnection.
- Optimize YOLO inference for Raspberry Pi deployment.
- Add a robot camera stream accessible from the GUI.

## 16. References

- [Kivy Documentation](https://kivy.org/doc/stable/)
- [OpenCV Documentation](https://docs.opencv.org/)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [YOLOv5 Repository](https://github.com/ultralytics/yolov5)
- [SpeechRecognition](https://pypi.org/project/SpeechRecognition/)
- [pyttsx3](https://pypi.org/project/pyttsx3/)
- [ESP32 Arduino Core](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [Arduino Documentation](https://docs.arduino.cc/)

## 17. Author

**Hadil Ftini**

Electrical Engineering Student | Embedded Systems | Robotics | AI & Computer Vision

- GitHub: [hadil-ftini](https://github.com/hadil-ftini)
- LinkedIn: [Hadil Ftini](https://www.linkedin.com/in/ftini-hadil/)
- Portfolio: [hadil-ftini.github.io](https://hadil-ftini.github.io/)

---

<p align="center">
  <i>Bringing together artificial intelligence, voice interaction and embedded robotics.</i>
</p>

## License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.
