# Final Project Submission - Emotion Detector Application

## 📌 Project Overview
This project is an Emotion Detection web application that analyzes user input text and identifies emotions such as joy, sadness, anger, fear, and disgust using IBM Watson Natural Language Understanding API.

---

## 🚀 Features
- Detects emotions from text input
- Returns emotion scores for:
  - Anger
  - Disgust
  - Fear
  - Joy
  - Sadness
- Identifies the dominant emotion
- Web interface built using Flask
- Modular and reusable code structure
- Includes unit testing
- Error handling for invalid inputs

---

## 🛠️ Technologies Used
- Python
- Flask
- IBM Watson Natural Language Understanding API
- Requests Library
- Unittest
- Pylint (for static code analysis)

---

## 📂 Project Structure

emotion-detector/

│── EmotionDetection/  
│   ├── __init__.py  
│   └── emotion_detection.py  

│── templates/  
│   └── index.html  

│── server.py  
│── test_emotion_detection.py  
│── README.md  
│── requirements.txt  

│── outputs/  
│   ├── 2a_emotion_detection.txt  
│   ├── 2b_application_creation.txt  
│   ├── 3a_output_formatting.txt  
│   ├── 3b_formatted_output_test.txt  
│   ├── 4b_packaging_test.txt  
│   ├── 5a_unit_testing.txt  
│   ├── 5b_unit_testing_result.txt  
│   ├── 6a_server.txt  
│   ├── 6b_deployment_test.png  
│   ├── 7a_error_handling_function.txt  
│   ├── 7b_error_handling_server.txt  
│   ├── 7c_error_handling_interface.png  
│   ├── 8a_server_modified.txt  
│   ├── 8b_static_code_analysis.txt  

---

## ⚙️ Installation & Setup

1. Clone the repository:
git clone https://github.com/your-username/emotion-detector.git

2. Navigate to the project folder:
cd emotion-detector

3. Create a virtual environment:
python -m venv venv

4. Activate the environment:

Windows:
venv\Scripts\activate

5. Install dependencies:
pip install -r requirements.txt

---

## ▶️ How to Run the Application

Run the Flask server:
python server.py

Open your browser and go to:
http://127.0.0.1:5000

---

## 🧪 Running Unit Tests

Run the following command:
python -m unittest test_emotion_detection.py

Expected output:
----------------------------------------------------------------------
Ran 2 tests in X.XXXs

OK

---

## 📊 Example Output

{
  "anger": 0.01,
  "disgust": 0.02,
  "fear": 0.01,
  "joy": 0.90,
  "sadness": 0.02,
  "dominant_emotion": "joy"
}

---

## ⚠️ Error Handling

- Returns error if input text is empty
- Handles API failure cases
- Returns appropriate status codes (e.g., 400 for bad request)

Example:
Invalid input

---

## 📈 Static Code Analysis

Pylint is used to ensure code quality.

Run:
pylint server.py

Expected:
Your code has been rated at 10.00/10

---

## 🔑 Important Note

Before running the application, replace the following in the code:
- IBM Watson API Key
- IBM Watson Service URL

---

