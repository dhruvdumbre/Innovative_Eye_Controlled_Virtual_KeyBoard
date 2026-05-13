👁️ Innovative Eye Controlled Virtual Keyboard
> Type using only your eyes — no hands, no touch, just vision.
An AI-powered virtual keyboard that tracks eye movement and blinking to let users type on a computer screen using gaze detection. This project combines Computer Vision, AI, and Human-Computer Interaction to create an accessible and futuristic typing experience.

🚀 Why This Project?
Traditional keyboards are not always accessible for everyone. This project was created to explore how Artificial Intelligence and Computer Vision can help people communicate using only eye movement.
The system detects:
* 👀 Eye movement
* 😉 Eye blinking
* 🎯 Gaze direction
* ⌨️ Virtual keyboard selection
It transforms eye gestures into real-time typing actions.

✨ Features
* 🔍 Real-time face and eye detection
* 👁️ Eye gaze tracking
* 😉 Blink detection for key selection
* ⌨️ Interactive virtual keyboard
* 🔊 Sound feedback for actions
* 🧠 AI-powered landmark prediction using dlib
* ⚡ Smooth and responsive interface
* ♿ Accessibility-focused project

🛠️ Technologies Used

| Technology         | Purpose                       |
| ------------------ | ----------------------------- |
| Python             | Core programming language     |
| OpenCV             | Computer vision processing    |
| dlib               | Facial landmark detection     |
| NumPy              | Mathematical operations       |
| AI/Computer Vision | Eye tracking & gaze detection |

📂 Project Structure
```bash
Gaze_Controlled_Keyboard/
│
├── face_detection_p0.py
├── eye_detection_p1.py
├── eye_blinking_detection_p2.py
├── eye_gaze_detection_p3.py
├── eye_gaze_detection_p4-(with colour combination).py
├── virtual_keyboard_p5.py
├── virtual_keyboard_p6.py
├── virtual_keyboard_p7.py
├── typing_using_eyes_p8.py
├── add_sounds_p9.py
├── final_project_p10.py
│
├── SOUNDS/
├── CLIPS/
└── shape_predictor_68_face_landmarks.dat
```
⚙️ Installation
1️⃣ Clone the Repository
```bash
git clone <your-repository-link>
cd Gaze_Controlled_Keyboard
```
2️⃣ Install Required Libraries
```bash
py -m pip install opencv-python
py -m pip install numpy
py -m pip install dlib
```
3️⃣ Download Shape Predictor File
Make sure the following file exists in the project folder:
```bash
shape_predictor_68_face_landmarks.dat
```
▶️ Run the Project
Run the final integrated project:
```bash
py final_project_p10.py
```

🧠 How It Works
1. 📷 Webcam captures the user's face
2. 🧍 Face detection identifies facial landmarks
3. 👀 Eyes are tracked in real-time
4. 🎯 Gaze direction determines keyboard navigation
5. 😉 Blinking selects a character
6. ⌨️ Selected letters appear on the screen

🎥 Project Demo
Demo clips are available inside the `CLIPS/` folder.

🌍 Real-World Applications
* ♿ Assistive technology for disabled users
* 🧠 Human-computer interaction research
* 🚗 Hands-free systems
* 🕶️ Smart wearable interfaces
* 🤖 AI accessibility solutions

📈 Future Improvements
* 🔥 Faster gaze prediction
* 🌐 Multi-language keyboard support
* 🗣️ Speech output integration
* 📱 Mobile device support
* 🤖 Deep learning-based eye tracking

👨‍💻 Author
Dhruv Dadabhau Dumbre
B.Tech CSE (AI) Student
Passionate about AI, Computer Vision, and Accessibility Technology.

💡 Final Note
"Technology becomes truly powerful when it becomes accessible to everyone."
This project is a step toward creating smarter and more inclusive human-computer interaction systems.
