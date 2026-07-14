# AI-Driven-Smart-Door-Unlocking-System
An AI-powered Smart Door Unlocking System using ESP32-CAM, Arduino Uno, Python, OpenCV, and IoT. It provides secure access through face recognition and PIN authentication, controls a servo-based door lock, displays status on an LCD, and triggers alerts for unauthorized access. Designed for smart home and office security with real-time monitoring.
# Project Overview
The AI-Driven Smart Door Unlocking System is a smart security project developed using Arduino Uno, ESP32-CAM, Python, OpenCV, and IoT technologies. The system authenticates users through facial recognition and PIN verification, allowing only authorized people to unlock the door. It also provides real-time status updates through an LCD display, activates a buzzer during unauthorized access attempts, and can be extended for remote monitoring using IoT. This project demonstrates the integration of embedded systems, artificial intelligence, and computer vision to build a secure and intelligent access control system.
# Project Preview
# Hardware Setup
![Hardware Setup](https://github.com/ashrithad15-png/AI-Driven-Smart-Door-Unlocking-System/commit/c24c0898402083e72235e192b3fedd421e21d17e)
# Face Detection
![Face Detection]()
# Door Unlock
![Door Unlock]()
# Features
- AI-based face recognition using ESP32-CAM and OpenCV.
- PIN-based authentication using a 4x4 keypad.
- Automatic door locking and unlocking using a servo motor.
- Real-time status updates displayed on a 16x2 LCD.
- Buzzer alert for unauthorized access attempts.
- Arduino Uno controls all hardware components.
- IoT support for future remote monitoring and notifications.
- Cost-effective and easy-to-build smart security solution.
- Suitable for homes, offices, laboratories, and restricted areas.
- Modular design that can be upgraded with mobile app integration and cloud services.
# Hardware Components
The following hardware components were used to develop this project:
- Arduino Uno
- ESP32-CAM Module
- 4x4 Matrix Keypad
- Servo Motor
- 16x2 LCD Display
- Buzzer
- Regulated Power Supply
- USB Cable
- Connecting Wires
- Door Lock Mechanism
# Technologies Used
- Python 3.x
- OpenCV (cv2)
- NumPy
- Pillow (PIL)
- PySerial
- OS Module
- Time Module
- ESP32-CAM
- Arduino Uno
- Haar Cascade Face Detection
- LBPH Face Recognition Algorithm
- Serial Communication
- Image Processing
- Computer Vision
# Working Principle
1. The ESP32-CAM captures live video and streams it to the Python application over Wi-Fi.
2. The Python program reads the video stream and converts each frame into grayscale for faster processing.
3. A Haar Cascade Classifier detects human faces in the captured frames.
4. The detected face is compared with the trained dataset using the LBPH Face Recognizer.
5. If the face is recognized with sufficient confidence, the system sends an unlock signal (`1`) to the Arduino Uno through serial communication.
6. The Arduino activates the servo motor to unlock the door and displays the access status.
7. If the face is not recognized, the system sends a lock signal (`0`), keeps the door locked, and displays an access denied message.
8. The process repeats continuously, providing real-time authentication and secure access control.
# Project Structure

```
AI-Driven-Smart-Door-Unlocking-System/
│
├── Face_Dataset/                     # Captured face images
├── Trainer/
│   └── trainer.yml                   # Trained LBPH face recognition model
│
├── Python/
│   ├── collect_faces.py              # Face dataset collection
│   ├── train_model.py                # Face recognition model training
│   └── smart_door_unlock.py          # Main authentication program
│
├── Arduino/
│   └── smart_door_unlock.ino         # Arduino source code
│
├── Images/
│   ├── hardware_setup.jpg
│   ├── face_detection.png
│   └── door_unlock_demo.png
│
├── README.md
├── requirements.txt
└── LICENSE
# Installation
Follow these steps to set up and run the project:
1. Clone this repository.
   ```bash
   git clone https://github.com/your-username/AI-Driven-Smart-Door-Unlocking-System.git
   ```
2. Navigate to the project folder.
   ```bash
   cd AI-Driven-Smart-Door-Unlocking-System
   ```
3. Install the required Python libraries.
   ```bash
   pip install opencv-contrib-python numpy pillow pyserial
   ```
4. Upload the Arduino code to the Arduino Uno using the Arduino IDE.
5. Upload the ESP32-CAM camera streaming code and connect it to the same Wi-Fi network as your computer.
6. Update the ESP32-CAM IP address and Arduino COM port in the Python code.
7. Run the face collection program to capture images of authorized users.
8. Train the face recognition model.
9. Finally, run the main Smart Door Unlocking program to start the authentication system.
# Usage
1. Power on the Arduino Uno and ESP32-CAM modules.
2. Ensure the ESP32-CAM and the computer are connected to the same Wi-Fi network.
3. Run the face image collection program to capture images of authorized users.
4. Train the face recognition model using the collected dataset.
5. Launch the main authentication program.
6. The ESP32-CAM continuously streams live video to the Python application.
7. The system detects and recognizes faces in real time.
8. If an authorized face is detected, the Arduino receives the unlock command and opens the door.
9. If an unauthorized face is detected, the system keeps the door locked and displays an access denied message.
10. The authentication process continues automatically for every person approaching the door.
# Results
The AI-Driven Smart Door Unlocking System was successfully developed and tested. The system was able to detect and recognize authorized users using the ESP32-CAM and OpenCV-based face recognition. Upon successful authentication, the Arduino Uno received the unlock command and activated the door lock mechanism. Unauthorized users were denied access, and the system displayed the appropriate status while maintaining the door in the locked state. The project demonstrated reliable real-time performance and accurate communication between the ESP32-CAM, Python application, and Arduino Uno, making it suitable for smart home and office security applications.
# Future Enhancements
The following improvements can further enhance the functionality of this project:
- Develop a mobile application for remote door access and monitoring.
- Integrate cloud storage to maintain access logs and user activity.
- Implement fingerprint authentication as an additional security layer.
- Add OTP-based verification for multi-factor authentication.
- Send instant notifications via SMS or email for unauthorized access attempts.
- Improve face recognition accuracy using deep learning models.
- Enable voice assistant integration for smart home automation.
- Support multiple user profiles with role-based access control.

# Author
**D. Ashritha**  
B.Tech – Electronics and Communication Engineering  
St. Martin's Engineering College

GitHub: https://github.com/ashrithad15-png

# License
This project is developed for educational and academic purposes. Feel free to use and modify it with proper acknowledgment.
