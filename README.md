# 🤖 CyberJett – Voice-Based AI Assistant

CyberJett is a **voice-controlled AI assistant** that integrates **speech recognition, natural language processing (NLP), system automation, and Arduino-based hardware control**.  
It is designed as a lightweight, customizable, and offline-capable alternative to cloud-based assistants like Alexa or Google Assistant.  

---

## ✨ Features

- 🎤 **Voice Interaction** – Speak commands via microphone using speech recognition.  
- 🧠 **Intent Classification Model** – Custom-trained ANN model on `intents.json` for conversational responses.  
- 🔊 **Text-to-Speech** – Natural responses using `pyttsx3`.  
- 💻 **System Automation** – Open/close apps, adjust volume, browse the web, check system health.  
- ⚡ **Hardware Control via Arduino** – Control LED, buzzer, and servo motor through serial communication.  
- 🔒 **Offline Operation** – No cloud dependency; everything runs locally.  

---

## 🛠️ Tech Stack

- **Languages:** Python, C++ (Arduino)  
- **Libraries:**  
  - `tensorflow`, `keras` – Model training & inference  
  - `speech_recognition` – Voice-to-text  
  - `pyttsx3` – Text-to-speech  
  - `pyautogui` – System automation  
  - `psutil` – CPU/battery monitoring  
  - `pyserial` – Arduino communication  
- **Hardware:** Arduino Uno R3, LED, Buzzer, Servo motor, Breadboard, Jumper wires  

---

## 📂 Project Structure
CyberJett_Voice_Based_AI_Assistant/
│── main.py # Main assistant script (voice, NLP, automation, Arduino control)
│── model_train.py # Trains ANN model on intents.json
│── model_test.py # CLI testing of trained model
│── intents.json # Intents dataset (patterns + responses)
│── chat_model.h5 # Trained ANN model
│── tokenizer.pkl # Tokenizer for text preprocessing
│── label_encoder.pkl # Label encoder for intent classification
│── Cyberjett.ino # Arduino sketch (LED, buzzer, servo control)
