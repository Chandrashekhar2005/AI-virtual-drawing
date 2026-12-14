# 🤖 AI Smart Product Identifier & Price Estimator

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.12-blue?logo=python](https://img.shields.io/badge/Python-3.12-blue?logo=python)" />   \<img src="[https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv)" />   \<img src="[https://img.shields.io/badge/YOLO-Object%20Detection-purple](https://img.shields.io/badge/YOLO-Object%20Detection-purple)" />   \<img src="[https://img.shields.io/badge/Status-In%20Development-orange](https://img.shields.io/badge/Status-In%20Development-orange)" /> \</p>

\<p align="center">   \<b>👁️ See an object. Identify it. Discover its estimated price!\</b> \</p>

---

## 🌟 About the Project

**AI Smart Product Identifier & Price Estimator** is a Python-based computer vision application that identifies everyday objects using a webcam or uploaded image and displays their estimated market price.

The system uses AI-powered object detection to recognize objects and provides useful information about the detected item.

🎯 **Project Goal:** To make product identification simple, interactive, and accessible through artificial intelligence.

---

## ✨ Key Features

- 📷 **Real-Time Detection** – Identify objects through a webcam.
- 🧠 **AI Object Recognition** – Detect and classify everyday objects.
- 💰 **Price Estimation** – Display an approximate price range based on the identified category.
- 🔊 **Voice Assistant** – Announce the detected object's name.
- 🖼️ **Image Upload** – Identify objects from uploaded images.
- 📊 **Detection History** – Maintain a record of previously detected objects.
- ⚡ **Fast Processing** – Use computer vision for real-time object recognition.

*Note: Features will be implemented and tested progressively. Price estimates are illustrative until connected to a reliable product-price database.*

---

## 🛠️ Technologies Used

| Technology | Purpose                            |
| ---------- | ---------------------------------- |
| Python     | Core programming language          |
| OpenCV     | Image processing and webcam access |
| YOLO       | AI-based object detection          |
| NumPy      | Numerical and image operations     |
| pyttsx3    | Text-to-speech functionality       |
| Pillow     | Image handling                     |

---

## ⚙️ How It Works

```text
       📷 Webcam / Image Upload
                 |
                 ▼
          🖼️ Image Processing
                 |
                 ▼
          🧠 AI Object Detection
                 |
                 ▼
          🔍 Object Identification
                 |
                 ▼
           💰 Price Estimation
                 |
                 ▼
       🔊 Voice + Visual Output
```

---

## 📂 Project Structure

```text
AI-Smart-Product-Identifier/
│
├── main.py
├── requirements.txt
│
├── models/
│   └── yolov8n.pt
│
├── utils/
│   ├── object_detection.py
│   ├── price_estimator.py
│   └── voice_assistant.py
│
├── assets/
├── detected_images/
│
├── README.md
└── .gitignore
```

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Smart-Product-Identifier.git
```

### 2️⃣ Open the Project Folder

```bash
cd AI-Smart-Product-Identifier
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Run the Application

```bash
python main.py
```

---

## 📦 Requirements

Add the following dependencies to `requirements.txt`:

```text
opencv-python
numpy
ultralytics
pyttsx3
Pillow
```

---

## 💡 Example Output

| Detected Object |   Estimated Price |
| --------------- | ----------------: |
| Laptop          | ₹25,000 – ₹70,000 |
| Mobile Phone    |  ₹8,000 – ₹50,000 |
| Water Bottle    |       ₹100 – ₹500 |
| Backpack        |     ₹500 – ₹2,000 |

*These are sample illustrative ranges, not verified live market prices.*

---

## 🔮 Future Enhancements

- [ ] Advanced product recognition
- [ ] Brand and model identification
- [ ] Live market price integration
- [ ] Product comparison
- [ ] Voice-based interaction
- [ ] React-based user interface
- [ ] Product search and purchase links
- [ ] Detection history dashboard

---

## 🎯 Learning Outcomes

Through this project, I aim to gain practical experience in:

- Artificial Intelligence and Computer Vision.
- Real-time object detection using YOLO.
- Image processing with OpenCV.
- Python application development.
- Integrating AI models with real-world applications.

---

## 👩‍💻 Developer

**Srinutha Devara**

Python Full Stack Developer | AI & Computer Vision Enthusiast

---

\<p align="center">
&#x20; ⭐ If you find this project interesting, consider giving it a star!
\</p>

\<p align="center">
&#x20; \<b>🚀 Turning Everyday Objects into Smart Information with AI!\</b>
\</p>
