# Chatbot-About Me-Python

A lightweight Gradio‑based chatbot that answers questions about **user** using his LinkedIn profile and a pre‑generated résumé summary. The bot runs on the free OpenRouter endpoint (`gpt‑4o‑mini` by default) and can be hosted locally or shared publicly with Gradio’s `share=True` flag.

---

## Table of Contents
- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the App](#running-the-app)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

---

## Features
- **Context‑aware chat**: Uses a custom system prompt that incorporates a résumé summary and LinkedIn text.
- **Gradio UI**: Interactive web interface with chat history.
- **OpenRouter integration**: Works with any model available on OpenRouter (default: `openai/gpt-4o-mini`).
- **Simple deployment**: Run locally with a single Python command.

---

## Installation

### Prerequisites
- Python 3.10+ (tested on Windows 10/11)
- Git (optional, for cloning)

### Steps
```powershell
# 1️⃣ Clone the repository (if you haven't already)
git clone https://github.com/yourusername/Chatbot-Python.git
cd Chatbot-Python/Python

# 2️⃣ Create a virtual environment (recommended)
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # PowerShell
# or
.\.venv\Scripts\activate.bat   # Command Prompt

# 3️⃣ Install dependencies
pip install -r requirements.txt
```

**`requirements.txt`** (included in the repo):
```
python-dotenv
openai
pypdf
gradio
```

---

## Configuration
1. **OpenRouter API key** – Sign up at https://openrouter.ai and obtain an API key.
2. Create a `.env` file in the project root:
```dotenv
OPENROUTER_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
3. (Optional) Adjust the model used by editing `aboutme_chatbot.py`:
```python
DEFAULT_MODEL = "openai/gpt-4o-mini"   # change to any allowed OpenRouter model
```
4. Ensure the résumé files exist:
   - `files/summary.txt` – plain‑text résumé summary.
   - `files/linkedin.pdf` – PDF export of the LinkedIn profile.

---

## Running the App
```powershell
# Activate the virtual environment if not already active
.\.venv\Scripts\Activate.ps1   # PowerShell

# Launch the chatbot
python aboutme_chatbot.py
```
The terminal will display something like:
```
Running on local URL:  http://127.0.0.1:7860
```
Open the URL in a browser, type a question, and the bot will respond using the provided context.

**Public sharing** (optional):
```python
gr.ChatInterface(chat, share=True).launch()
```
Add `share=True` in the `launch()` call to obtain a temporary public link.

---

## Project Structure
```
ResumeParseAI/
├─ Python/
│  ├─ aboutme_chatbot.py      # Main application
│  ├─ requirements.txt        # Python dependencies
│  ├─ .env (git‑ignored)      # API key
│  └─ files/
│     ├─ linkedin.pdf         # LinkedIn export
│     └─ summary.txt          # Résumé summary
├─ docs/
│  └─ demo.png                # (optional) screenshot for README
└─ README.md
```

---

## Contributing
Contributions are welcome! Feel free to open issues or submit pull requests.
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes and push to your fork.
4. Open a Pull Request describing the changes.
Please ensure that new code follows the existing style and that the app still runs with `python aboutme_chatbot.py`.

---

## License
This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

*Happy chatting!* 🎉