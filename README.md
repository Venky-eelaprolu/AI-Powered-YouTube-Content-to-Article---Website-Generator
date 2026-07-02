# 🎥 AI-Powered YouTube Content to Article & Website Generator

Convert any YouTube video into a **professional article** and a **responsive website** using **Generative AI**, **LangChain**, **Google Gemini**, and **Streamlit**.

---

## 🚀 Features

- 🎬 Extracts transcripts from YouTube videos
- 📝 Converts transcripts into well-structured, professional articles
- 🌐 Automatically generates a responsive HTML website
- 🤖 Powered by Google Gemini LLM
- 🔗 Uses LangChain for prompt orchestration
- 📦 Download the generated website as a ZIP file
- 🎨 Clean and user-friendly Streamlit interface

---

## 📸 Demo

### Home Page

> Enter a YouTube URL and click **Generate Article & Website**.

<img width="1816" height="469" alt="image" src="https://github.com/user-attachments/assets/00208d48-19a1-4d58-a80b-bef480678fc4" />


---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Backend Development |
| Streamlit | Web Interface |
| LangChain | LLM Integration |
| Google Gemini | Content Generation |
| youtube-transcript-api | Transcript Extraction |
| HTML | Website Generation |
| CSS | Styling |
| JavaScript | Interactivity |

---

## 📂 Project Structure

```text
AI-Powered-YouTube-Content-to-Article---Website-Generator/
│
├── app.py
├── requirements.txt
├── .gitignore
├── README.md
│
├── generated/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── website.zip
│
└── images/
    └── home.png
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/Venky-eelaprolu/AI-Powered-YouTube-Content-to-Article---Website-Generator.git

cd AI-Powered-YouTube-Content-to-Article---Website-Generator
```

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Environment

Windows

```bash
.venv\Scripts\activate
```

Linux / macOS

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Configure API Key

Create a **.env** file in the project root.

```env
gemini_key=YOUR_GEMINI_API_KEY
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will be available at

```
http://localhost:8501
```

---

## 💡 How It Works

1. User enters a YouTube URL.
2. The application extracts the transcript.
3. LangChain prepares the prompt.
4. Google Gemini generates a professional article.
5. HTML, CSS, and JavaScript files are generated.
6. The website is packaged into a ZIP file.
7. User downloads the generated website.

---

## 📦 Requirements

- Python 3.10+
- Streamlit
- LangChain
- Google Generative AI
- youtube-transcript-api
- python-dotenv

Install using

```bash
pip install -r requirements.txt
```

---

## ✨ Example Workflow

```
YouTube URL
      │
      ▼
Transcript Extraction
      │
      ▼
Prompt Engineering
      │
      ▼
Google Gemini
      │
      ▼
Professional Article
      │
      ▼
HTML Website Generation
      │
      ▼
ZIP Download
```

---

## 🔮 Future Improvements

- 🎙️ Support videos without transcripts using Speech-to-Text
- 🌍 Multi-language article generation
- 📄 PDF export
- 📑 DOCX export
- 🎨 Multiple website templates
- 📷 AI image generation
- ☁️ One-click deployment
- 🌐 SEO optimization

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Venkata Durga Rao Eelaprolu**

- GitHub: https://github.com/Venky-eelaprolu
- LinkedIn: https://www.linkedin.com/in/venkyeelaprolu6303266966/

---
