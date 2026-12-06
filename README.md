# AI Smart Router

An intelligent multi-model AI routing system that automatically classifies user prompts and selects the most suitable AI model based on the task.

Built using Python, Sarvam AI, Groq, OpenAI SDK, and Gradio.

## Overview

AI Smart Router simplifies multi-model AI interaction by identifying the intent of user prompts and directing them to specialized AI models.

The system supports automatic routing as well as manual model selection across four categories:

- **General:** Everyday queries and assistance.
- **Reasoning:** Logical analysis, problem-solving, and strategic tasks.
- **Language:** Translation and multilingual processing.
- **Coding:** Code generation, programming, and debugging.

## Features

- Automatic prompt classification and model selection.
- Integration with Sarvam AI and Groq.
- Specialized routing for different task categories.
- Manual routing mode.
- Response time and token usage tracking.
- Interactive Gradio interface.
- API error handling and input validation.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| Sarvam AI | AI model integration |
| Groq | AI model integration |
| OpenAI SDK | API communication |
| Gradio | User interface |
| Google Colab | Development environment |

## Model Configuration

**Sarvam AI**

| Category | Model |
|---|---|
| General | gemma4 |
| Reasoning | deepseekv4.1-flash-1017 |
| Language | sarvam-105b |
| Coding | qwen38-27b |

**Groq**

| Category | Model |
|---|---|
| General | openai/gpt-oss-20b |
| Reasoning | openai/gpt-oss-120b |
| Language | openai/gpt-oss-120b |
| Coding | openai/gpt-oss-120b |

## Workflow

1. User submits a prompt.
2. The router analyses the input using predefined keywords.
3. The appropriate task category is identified.
4. A suitable AI model is selected.
5. The selected model generates a response.
6. The output includes model information, routing details, response time, and token usage.

## Installation and Usage

**1. Clone the repository**

```bash
git clone https://github.com/sarveshhhhh12/AI-Smart-Router.git
cd AI-Smart-Router
```

**2. Install dependencies**

```bash
pip install openai gradio
```

**3. Configure API keys**

Set the required credentials using Google Colab Secrets:

- `SARVAM_API_KEY`
- `GROQ_API_KEY`

**4. Run the notebook**

Open `AI Smart Router.ipynb` in Google Colab and execute the cells sequentially.

**5. Access the interface**

Launch the Gradio application and start interacting with the AI Smart Router.

## Future Enhancements

- Advanced NLP-based prompt classification.
- Integration with additional AI providers.
- Context-aware model selection.
- Cost and performance optimization.
- Model response comparison and evaluation.

## Developer

**S. Sarvesh**

B.Tech Information Technology | AI & Technology Enthusiast

GitHub: [sarveshhhhh12](https://github.com/sarveshhhhh12)

---

If you find this project useful, consider starring the repository.
