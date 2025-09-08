
**BridgEd** 

*Bridging Knowledge, Empowering Ethiopian Students*

---

## 🚀 Project Overview

**BridgEd** is a web-based educational platform designed to **transcribe and translate English lecture content into Ethiopian Language**, making high-quality learning materials accessible to students in Ethiopia. The system focuses on bridging language and accessibility gaps in education, particularly for students in rural areas or those studying in English-medium programs.

This project is part of a thesis focused on using **AI-powered transcription and translation tools** to improve educational access in Ethiopia.

---

## 🎯 Features

### **Phase 1 – MVP**
- Upload English lecture audio/video files.
- Transcribe English audio → text.
- Translate English text → Ethiopian Languages.
- Display transcripts in a simple, user-friendly React interface.

### **Phase 2 – Core Expansion**
- Timestamps for transcript segments.
- Support for multiple subjects (e.g., Math, Science).
- Download transcripts as PDF or Word documents.
- Student feedback for translation quality.

### **Phase 3 – Advanced / Future Work**
- Support for more Ethiopian languages ( Amharic, Afan Oromo, Tigrinya, Somali).
- AI-powered lecture summaries.
- Offline-first functionality for rural areas.
- Searchable transcript archive.

---

## 🏗️ Technology Stack

- **Backend:** Django (Python)  
- **Frontend:** React.js  
- **Database:** PostgreSQL 
- **APIs:** Free speech-to-text and translation APIs (initially)  
- **Deployment:** Ready for Render, Railway, or Vercel  

---

## 📂 Project Structure

```

bridged-ethiopia/
│
├─ backend/             # Django backend
│   ├─ apps/            # Django apps (transcription, translation, users)
│   ├─ media/           # Uploaded lecture files
│   └─ ...
│
├─ frontend/            # React frontend
│   ├─ src/
│   └─ ...
│
├─ data/                # Sample lecture audio files
├─ README.md
└─ requirements.txt

````

---

## 💻 Installation (Development)

1. **Clone the repository**
```bash
git clone https://github.com/BeamlakF/BridgEd.git
cd bridged
````

2. **Backend Setup (Django)**

```bash
cd backend
python -m venv .venv
source .venv/bin/activate      # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

3. **Frontend Setup (React)**

```bash
cd frontend
npm install
npm start
```

## 📝 Usage

1. Login or access as guest.
2. Upload an English lecture audio/video file.
3. Wait for transcription and translation to complete.
4. View Amharic-more languages transcript in the interface.
5. Download transcript as PDF or Word document.

---

## 🧪 Evaluation

* Transcription accuracy: Word Error Rate (WER)
* Translation quality: BLEU score or human review
* Usability feedback: surveys with students

---

## 🌍 Societal Impact

* Improves educational access for Local language-speaking students.
* Supports equitable learning in rural and urban Ethiopia.
* Encourages digital preservation of Ethiopian languages and culture.

---

## 📌 Future Work

* Support for additional Ethiopian languages.
* AI-powered summaries of lectures.
* Offline-first mode for rural schools.
* Searchable database of transcripts for multi-subject education.

---

## 📧 Contact

For questions or collaboration:
**Author:** Beamlak Fekadu
**Email:** [beamlakfekadu562@.com](mailto:beamlakfekadu562@.com)
**GitHub:** [BeamlakF](https://github.com/BeamlakF)

