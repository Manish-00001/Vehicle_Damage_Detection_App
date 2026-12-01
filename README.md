
# 🚗 Vehicle Damage Detection App

A deep learning-based application that detects and classifies vehicle damage from car images using **ResNet50 Transfer Learning**, PyTorch, and Streamlit.

Users can upload or drag and drop a car image to predict its damage category.

## 🔍 Project Features

- Upload car images through a Streamlit web interface.
- Automatically classify vehicle damage.
- Uses a trained ResNet50 deep learning model.
- Simple and user-friendly interface.

## 🧠 Model Details

- **Architecture:** ResNet50
- **Technique:** Transfer Learning
- **Dataset:** Approximately 1,700 images
- **Target Classes:** 6
- **Validation Accuracy:** Approximately 80%

### Damage Classification Classes

1. Front Normal
2. Front Crushed
3. Front Breakage
4. Rear Normal
5. Rear Crushed
6. Rear Breakage

**Note:** The model is trained on third-quarter front and rear views of vehicles. Upload images that clearly capture these views for better predictions.

## 🛠️ Technologies Used

- Python
- PyTorch
- ResNet50
- Deep Learning
- Computer Vision
- Streamlit

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/Manish-00001/Vehicle_Damage_Detection_App.git
```

**2. Navigate to the project folder**

```bash
cd Vehicle_Damage_Detection_App
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Streamlit application**

```bash
streamlit run app.py
```

## 📸 Application Screenshot

![Vehicle Damage Detection App](app_screenshot.jpg)

## 👨‍💻 Author

Manish Chaudhary

GitHub: [Manish-00001](https://github.com/Manish-00001)