<div align="center">

# 🎓 University Chatbot

### AI-Powered Chatbot for Handling College/University Queries

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Rule--Based-ffca28?style=for-the-badge&logo=google&logoColor=black)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-FF6F00?style=for-the-badge)
![Chatbot](https://img.shields.io/badge/AI-Chatbot-blue?style=for-the-badge)

**A Python-based chatbot that helps students with common university queries such as admissions, courses, fees, exams, campus facilities, certificates, and more — powered by rule-based NLP and a simple Tkinter GUI.**

[📖 Documentation](#features) | [🐛 Report Bug](https://github.com/TanayV24/University-chatbot/issues) | [💡 Request Feature](https://github.com/TanayV24/University-chatbot/issues)

</div>

---

## ✨ Features

### 💬 **Student Support Features**
- 🎓 **Admission FAQs** – Eligibility, courses, required documents  
- 💰 **Fees Information** – Annual fees, payment instructions  
- 📅 **Examination Details** – Timetable, form dates, hall ticket info  
- 🏢 **Department Guidance** – Faculty info, lab details, helpdesk  
- 🪪 **Certificates Help** – ID card, bonafide, TC procedures  
- 🚌 **Campus Information** – Facilities, library timings, hostel info  
- 💼 **Placement Assistance** – Recruitment details, eligibility  

### 🔧 **Chatbot Engine**
- 🤖 **Rule-Based NLP** with keyword/intent matching  
- 🧠 **Intent Recognition** using custom knowledge base  
- 🗃 **Expandable Intents** – Add new Q&A easily in JSON  
- 🖥 **Tkinter GUI** – Modern, scrollable chat window  
- 🎤 **Multi-Turn Dialogue** – Continue conversations naturally  
- 🧵 **Clean Architecture** – Separates UI, logic, data & utilities  

---

## 🛠 Tech Stack

<table>
<tr>
<td width="50%" valign="top">

### Core Stack
- **Python 3.8+**  
- **Tkinter** (GUI)  
- **Rule-Based NLP**  
- **JSON Knowledge Base**  

</td>
<td width="50%" valign="top">

### Additional Tools
- **Regex (re)** – Text processing  
- **Logging** – Chat history storage  
- **Custom Utilities** – Preprocessing, loaders  
- **Expandable Architecture** – ML/NLP upgrade ready  

</td>
</tr>
</table>

---

## 📋 Prerequisites

| Tool | Version | Link |
|------|---------|------|
| 🐍 Python | 3.8+ | https://python.org |
| 💻 Git | Latest | https://git-scm.com |

Verify installation:

```

python --version
git --version

````

---

## ⚙️ Installation & Setup

### 🚀 Quick Start

```bash
git clone https://github.com/TanayV24/University-chatbot.git
cd University-chatbot
python chatbot.py
````

> The Tkinter chatbot window will open automatically.

---

## 🎮 How to Use

1. Launch the application
2. Enter your question in the message box
3. Ask queries like:

   * “How do I apply for admission?”
   * “When are semester exams?”
   * “What are the library timings?”
4. Press **Send**
5. Chatbot responds instantly
6. Continue the conversation

---

# 📁 **Detailed Project Structure**

Below is a **fully expanded**, professional-grade structure with clear explanations for each file/folder.

```
University-chatbot/
│
├── chatbot.py
│   ├── Entry point of the application
│   ├── Launches Tkinter GUI
│   ├── Handles user input/output flow
│   └── Connects GUI → NLP Engine → Responses
│
├── core/                                # Chatbot intelligence layer
│   │
│   ├── intent_matching.py
│   │   ├── Matches user questions to intents
│   │   ├── Uses keyword scanning (Rule-Based NLP)
│   │   └── Returns best matching intent tag
│   │
│   ├── response_generator.py
│   │   ├── Loads responses from intents.json
│   │   ├── Maps intent → correct reply
│   │   └── Handles fallback logic if no match
│   │
│   └── text_preprocessing.py
│       ├── Cleans user input
│       ├── Lowercasing, punctuation removal
│       └── Tokenization & stopword filtering
│
├── data/                                # Knowledge base folder
│   │
│   ├── intents.json
│   │   ├── List of intents (tags)
│   │   ├── Each contains:
│   │   │   ├── "patterns": Example questions
│   │   │   └── "responses": Bot answers
│   │   └── Editable to expand knowledge
│   │
│   └── fallback.txt
│       ├── Replies when bot lacks an answer
│       └── Prevents blank responses
│
├── ui/                                  # User interface components
│   │
│   ├── main_window.py
│   │   ├── Layout of chat window
│   │   ├── Chatbox, scrollbars, buttons
│   │   ├── Message render functions
│   │   └── Input box + event handling
│   │
│   ├── styles.py
│   │   ├── App-wide UI styling variables
│   │   ├── Fonts, colors, padding presets
│   │   └── Reusable theme configuration
│   │
│   └── assets/
│       ├── icon.png
│       ├── logo.png
│       └── background.jpg
│       (Optional - UI icons & branding)
│
├── utils/                               # Helper & shared modules
│   │
│   ├── file_loader.py
│   │   ├── Loads JSON, text files safely
│   │   └── Error handling for missing files
│   │
│   ├── time_utils.py
│   │   ├── Timestamps for messages/logs
│   │   └── Used in conversation display
│   │
│   └── constants.py
│       ├── Bot name
│       ├── Default replies
│       ├── Color palette
│       └── Global configuration settings
│
├── logs/                                # Conversation logs
│   └── chat_history.log
│       ├── Stores chat sessions
│       ├── Useful for debugging
│       └── Can be used for ML model training
│
├── tests/                               # (Optional) Test cases
│   ├── test_intents.py
│   ├── test_responses.py
│   └── test_preprocessing.py
│
├── README.md
│
└── requirements.txt
    └── Python dependencies
```

---

## 🧠 Chatbot Working Logic

```
User Input
    ↓
Preprocessing (cleanup, tokenize)
    ↓
Intent Matching (pattern → tag)
    ↓
Response Generator (tag → reply)
    ↓
GUI displays bot answer
```

---

## 🐛 Troubleshooting

<details>
<summary>Chat window not opening</summary>

Try:

```
python chatbot.py
```

Make sure Tkinter is installed (comes with Python).

</details>

<details>
<summary>Bot gives incorrect answers</summary>

Update patterns/responses in:

```
data/intents.json
```

</details>

<details>
<summary>Unicode issues in console</summary>

Add this at top of file:

```
# -*- coding: utf-8 -*-
```

</details>
