# 🧠 Gemini AI Integrator

<!-- BADGES -->
![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Gemini API](https://img.shields.io/badge/Google-Gemini_Pro-8E75B2?style=for-the-badge&logo=google&logoColor=white)
![Aiogram](https://img.shields.io/badge/Aiogram-Async-blue?style=for-the-badge&logo=telegram&logoColor=white)

> **Model Architecture:** Google Gemini 2.5 flash
> **Context Window:** Dynamic Session Handling

## ⚡ The Mission
Standard chatbots are static and dumb. **Gemini Nexus** bridges the gap between the Telegram interface and Google's advanced Generative AI. It transforms a standard chat window into a **computational engine** capable of coding, creative writing, and complex logical analysis in real-time.

## ⚙️ Core Capabilities

### 🧠 Cognitive Processing (Text-to-Text)
- **Context Awareness:** Maintains conversation history, allowing for follow-up questions and iterative problem solving.
- **Code Generation:** Capable of writing, debugging, and explaining code snippets (Python, JS, C++) directly in chat with syntax highlighting.
- **Markdown Rendering:** Responses are formatted beautifully (Bold, Italic, Monospace) for maximum readability.

### 👁️ Multimodal Vision (Image-to-Text)
- **Visual Analysis:** Users can send an image with a prompt (e.g., "Explain this diagram" or "Extract text from this photo").
- **OCR & Logic:** The bot "sees" the image and applies logic to answer questions about the visual data.

### 🛡️ Safety & filtering
- **Content Guardrails:** Implements standard safety settings to prevent generation of harmful or restricted content.

---

## 🛠️ Technical Architecture

The system uses a persistent `ChatSession` object to store user history within the runtime memory.

