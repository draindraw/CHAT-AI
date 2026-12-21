# CHAT-AI — LLM-Powered Chat Automation Bot

CHAT-AI is a Python-based intelligent chat automation system that leverages Large Language Models (LLMs) through the OpenRouter API to generate and deliver automated responses within a desktop chat interface.

The project combines generative AI, prompt engineering, API integration and desktop automation to streamline conversational interactions.

## Features

- AI-powered conversational response generation.
- Large Language Model integration using OpenRouter API.
- Automated chat reading and response delivery.
- Desktop GUI automation using PyAutoGUI.
- Clipboard-based text extraction using Pyperclip.
- Context-based response generation using extracted chat content.
- Independent prompt client for direct LLM interaction.
- Modular architecture separating model requests and chat automation.

## System Architecture

![image alt](https://github.com/draindraw/CHAT-AI/blob/3461f0e27e0a9fea2f644879fed47fe795a7355a/chatAI/draindraw-CHAT-AI-diagram.png)

The application consists of two primary components:

### Model Request Module (client.py)

- Handles direct communication with OpenRouter API.
- Sends prompts to the language model.
- Retrieves AI-generated completions.
- Enables independent testing of model responses.

### Chat Automation Module (bot.py)

- Reads messages from the desktop chat interface.
- Extracts conversation content for processing.
- Sends conversation context to the OpenRouter API.
- Generates relevant AI-powered responses.
- Automatically delivers generated replies through the chat interface.

## How It Works

1. The bot accesses the desktop chat interface.
2. Conversation content is extracted using desktop automation.
3. The extracted text is processed as input for the language model.
4. A request is sent to the OpenRouter API.
5. The language model generates a context-based response.
6. The bot enters and sends the generated response through the chat interface.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenRouter API | LLM integration and inference |
| Large Language Models | Conversational response generation |
| PyAutoGUI | Desktop and GUI automation |
| Pyperclip | Clipboard management |
| Prompt Engineering | Response generation and instruction design |
| REST API | Communication with external AI services |

## Project Structure

```text
CHAT-AI/
│
├── client.py           # Direct LLM requests and completions
├── bot.py              # Automated chat reading and replies
├── assets/
│   └── architecture.webp
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.x
- OpenRouter API key
- Internet connection
- Compatible desktop chat application

### 1. Clone the Repository

```bash
git clone https://github.com/draindraw/CHAT-AI.git
cd CHAT-AI
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\activate
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install openai pyautogui pyperclip requests
```

### 4. Configure OpenRouter API

Generate an API key from:

https://openrouter.ai/keys

Configure the API key according to the implementation in
client.py and bot.py.

It is recommended to store API credentials in environment
variables instead of hardcoding them.

### 5. Test the LLM Client

```bash
python client.py
```

### 6. Run the Chat Automation Bot

Open the intended desktop chat application and run:

```bash
python bot.py
```

Ensure that the screen coordinates used for GUI automation
match your desktop layout.

## Key Engineering Concepts

This project demonstrates practical implementation of:

- Generative AI and LLM integration.
- Prompt engineering.
- Automated conversational response generation.
- Desktop GUI automation.
- Context extraction and processing.
- External API integration.
- Modular Python development.
- AI-powered workflow automation.

## Use Cases

- Personal messaging assistants.
- AI-assisted customer support prototypes.
- Automated conversational workflows.
- Intelligent response generation.
- Desktop productivity automation.

## Limitations

- GUI automation may depend on screen resolution and layout.
- Response generation requires an active internet connection.
- Response quality depends on the selected language model
  and supplied conversation context.
- API usage may be subject to rate limits.
- AI-generated responses may require human review.

## Responsible Usage

Use this application only in authorised conversations.
Avoid sending sensitive or confidential conversation data
to external AI services without appropriate consent.
Review generated responses before sending them whenever
accuracy or privacy is important.

## Future Enhancements

- Persistent conversational memory.
- Context window management.
- Multi-model support and dynamic model selection.
- Sentiment analysis and tone-aware responses.
- Human-in-the-loop response approval.
- LLM response evaluation and monitoring.
- Asynchronous message processing.
- API-based messaging platform integration.
- Configurable graphical user interface.
- Agentic workflows and intelligent tool calling.

## Author

**Debtanu Datta**

AI/ML and Generative AI Developer

GitHub: https://github.com/draindraw
