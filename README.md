# Computer Vision Projects

A collection of advanced computer vision projects using **OpenCV**, **MediaPipe**, and **PyTorch**, featuring real-time hand tracking, face detection, gesture recognition, and AI-powered image classification.

## 🎯 Project Overview

This repository contains 11 specialized computer vision applications demonstrating:
- Real-time hand and face tracking
- Gesture recognition and classification
- Interactive drawing and painting systems
- Gaze tracking and eye movement detection
- ASL (American Sign Language) number recognition
- Image classification using deep learning (ResNet50)

## 🛠 Tech Stack

- **Python 3.7+**
- **OpenCV (cv2)**: Real-time image processing and video manipulation
- **MediaPipe**: State-of-the-art hand, face, and pose detection
- **PyTorch & TorchVision**: Deep learning for image classification
- **NumPy**: Numerical computing and geometry calculations
- **PIL (Pillow)**: Image loading and preprocessing

## 📁 Projects

### Hand Tracking & Detection

#### 1. **cv-basic-hand-detect.py**
Basic hand detection and landmark identification.
- Detects up to 5 hands in frame
- Displays hand landmarks in real-time
- **Dependencies**: OpenCV, MediaPipe

#### 2. **cv-hand-track-min.py**
Hand tracking with FPS counter and visual landmarks.
- Tracks multiple hands simultaneously
- Shows connection lines between landmarks
- Real-time FPS display

#### 3. **cv-draw.py** 🎨
Virtual painting system using hand gesture.
- Draw on canvas using index finger
- Press 'C' to clear canvas
- Press 'Q' to quit
- **Interactive Features**: Real-time drawing, canvas overlay

### Heart Detection Projects

#### 4. **cv-heart-v2.py** ❤️
Detects the "heart" hand gesture (both thumbs and pinkies together).
- Recognizes specific hand configuration
- Displays celebratory message with colored lines
- Multi-hand coordination detection

#### 5. **cv-heart-viz.py** ❤️
Visualization of inter-hand distance measurements.
- Analyzes distances between hand landmarks across both hands
- Gesture detection with visual feedback

### Eye & Gaze Tracking

#### 6. **cv-iris-tracker.py** 👁️
Rreal-time iris and gaze tracking.
- Detects iris position and eye corners
- Determines gaze direction (Left, Center, Right)
- Gaze ratio calculation for precise eye tracking

### Sign Language & Gesture Recognition

#### 7. **cv-sign-language-ASL.py** 🤟
American Sign Language (ASL) number recognition (1-10).
- Recognizes hand gestures for numbers 1-10
- Real-time finger distance analysis
- Color-coded feedback for each number

#### 8. **cv-six-seven-meme.py** 😄
Fun gesture recognition for the "6-7" meme reference.
- Detects when thumb and index finger are close but not touching
- Displays meme text overlay

### Advanced Hand Tracking

#### 9. **cv-monkey.py** 🐵
Overlays a "thinking monkey" emoji when specific hand gesture is detected.
- Gesture-triggered overlay
- Loads and positions custom images
- Provides visual feedback with color changes

#### 10. **cv-updt-monkey.py** 🐵
Updated version of monkey project with improved hand flip handling.
- Enhanced camera flip logic
- Better overlay positioning

### Image Classification

#### 11. **cv-image-detect.py** 📸
AI-powered image classification using ResNet50.
- Loads image and performs inference
- Displays top-5 predictions with confidence scores
- Uses pre-trained PyTorch model
- **Example**: `cv-image-detect.py` expects an image file named "w-cake.png"

## 🚀 Getting Started

### Installation

```bash
# Clone the repository
git clone https://github.com/Atharvakdm/CV-Projects.git
cd CV-Projects

# Install required dependencies
pip install opencv-python mediapipe numpy torch torchvision pillow
```

### Running Projects

#### Basic Hand Detection
```bash
python cv-basic-hand-detect.py
```

#### Virtual Painter
```bash
python cv-draw.py
# Controls: Move index finger to draw, press 'C' to clear, 'Q' to quit
```

#### ASL Number Recognition
```bash
python cv-sign-language-ASL.py
# Show hand gestures 1-10 to the camera
```

#### Iris/Gaze Tracking
```bash
python cv-iris-tracker.py
# Look left, center, or right - gaze direction will be displayed
```

#### Image Classification
```bash
python cv-image-detect.py
# Ensure you have an image file named "w-cake.png" in the directory
```

## 🎮 Interactive Controls

- **'Q' Key**: Quit application (most projects)
- **'C' Key**: Clear canvas (cv-draw.py)
- **Camera Webcam**: Required for all projects except cv-image-detect.py

## 📊 Key Features

✅ **Real-Time Processing**: All projects run at interactive frame rates  
✅ **Multi-Hand Support**: Track multiple hands simultaneously  
✅ **Gesture Recognition**: Recognize complex hand configurations  
✅ **Visual Feedback**: Interactive overlays and drawings  
✅ **Accurate Detection**: Powered by Google's MediaPipe  
✅ **Deep Learning**: AI-powered image classification  
✅ **Easy to Extend**: Well-commented code for customization  

## 🔧 Performance Tips

1. **Lighting**: Ensure good lighting for better hand detection
2. **Camera Quality**: Higher resolution cameras provide better results
3. **Distance**: Keep hands within 1-2 meters of camera for optimal tracking
4. **Gesture Speed**: Perform gestures slowly for accurate recognition

## 📚 Core Concepts Used

- **Euclidean Distance**: For measuring distances between hand landmarks
- **Landmark Detection**: Extracting 21 hand landmarks via MediaPipe
- **Bitwise Operations**: For canvas overlay in virtual painter
- **Deep Neural Networks**: ResNet50 for image classification
- **Computer Vision Pipelines**: Frame capture, processing, and display

## 🎓 Learning Resources

- [MediaPipe Documentation](https://mediapipe.dev)
- [OpenCV Tutorials](https://docs.opencv.org/)
- [PyTorch Documentation](https://pytorch.org/docs)
- Hand Landmark Model: [Google MediaPipe Hands](https://mediapipe.dev/solutions/hands)

## 📝 Notes

- Some projects (cv-monkey.py, cv-updt-monkey.py) require external image files (e.g., "monkey-think.jpg")
- Camera permission is required to run projects
- Python 3.7+ is recommended for optimal compatibility

## 🤝 Contributing

Feel free to fork, enhance, and submit pull requests!

## 📄 License

This project is open source and available under the MIT License.

---

**Author**: Atharvakdm  
**Created**: 2025  
**Last Updated**: 2026
