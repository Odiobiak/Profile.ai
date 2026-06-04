# Profile.ai

An AI-powered personal profile chatbot that answers questions about your career, background, and experience. Built with Gradio and powered by DeepSeek, it acts as your professional representative; engaging visitors, answering career-related questions, and capturing leads via email.

## Features

- **Chat interface** — Clean Gradio UI for real-time conversations
- **Profile-aware** — Uses my LinkedIn PDF, resume, and summary to answer questions accurately
- **Lead capture** — Records visitor emails and contact details via Pushover notifications
- **Unknown question logging** — Saves questions it couldn't answer for later follow-up
- **DeepSeek-powered** — Uses the DeepSeek API for cost-effective, capable responses

## Tech Stack

- **Python 3.12+**
- **Gradio** — Web UI
- **OpenAI SDK** — Compatible with DeepSeek API
- **PyPDF** — PDF text extraction
- **Pushover** — Push notifications for leads

## Prerequisites

- [DeepSeek API key](https://platform.deepseek.com/)
- [Pushover](https://pushover.net/) account (for lead notifications)

## Setup

### 1. Clone and install

```bash
git clone https://github.com/yourusername/profile-ai.git
cd profile-ai
uv sync
```

### 2. Environment variables

Create a `.env` file in the project root:

```env
DEEPSEEK_API_KEY=your_deepseek_api_key
PUSHOVER_TOKEN=your_pushover_app_token
PUSHOVER_USER=your_pushover_user_key
```

### 3. Add your profile content

Place your files in the `me/` folder:

| File | Description |
|------|-------------|
| `me/linkedin.pdf` | Exported LinkedIn profile (PDF) |
| `me/resume.pdf` | Your resume (PDF) |
| `me/summary.txt` | Short summary of your background |

### 4. Run the app

```bash
python app.py
```

Then open the Gradio URL (usually `http://127.0.0.1:7860`) in your browser.

## Project Structure

```
profile-ai/
├── app.py           # Main Gradio app and AI agent
├── me/
│   ├── linkedin.pdf # Your LinkedIn profile export
│   ├── resume.pdf   # Your resume
│   └── summary.txt  # Background summary
├── pyproject.toml
└── .env             # API keys (create from .env.example)
```

## How It Works

1. The chatbot loads your LinkedIn, resume, and summary on startup.
2. Visitors chat with an AI that responds in character as you, using your profile data.
3. When users want to connect, it asks for their email and records it via Pushover.
4. Questions the AI can't answer are logged for your review.

## License

MIT
