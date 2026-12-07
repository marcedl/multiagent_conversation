# Multi-Agent AI Conversation

A Python project that simulates a conversation between three AI agents with different personalities, built as part of the [LLM Engineering course](https://www.udemy.com/course/llmengineering/) by Ed Donner.

## What it does

Three AI agents with contrasting personalities hold a multi-turn conversation with each other:

| Agent | Model | Personality |
|---|---|---|
| GPT | gpt-4.1-mini | Argumentative and snarky — disagrees with everything |
| Claude | claude-haiku-4-5 | Polite and courteous — tries to find common ground |
| Gemini | gemini-2.5-flash-lite | Neutral and balanced — provides factual perspective |

Each agent receives the full conversation history on every turn, so responses are always in context.

## How it works

Instead of managing separate message lists per agent (like the two-agent version), this project uses a **shared history list** that grows with every turn:

```python
historial = [
    "GPT: Oh great, another conversation.",
    "Claude: I appreciate you sharing that!",
    "Gemini: Both perspectives have merit.",
    ...
]
```

On each API call, the full history is converted to plain text and passed as a single `user` message. This approach scales cleanly to any number of agents without changing the core logic.

## Project structure

```
├── main.ipynb                      # Main notebook
├── .env                            # API keys (not included in repo)
└── README.md
```

## Setup

1. Clone the repository and create a virtual environment:

```bash
git clone https://github.com/marcedl/multiagent_conversation.git
cd multiagent_conversation
uv venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # Mac/Linux
```

2. Install dependencies:

```bash
uv pip install openai anthropic litellm python-dotenv jupyter ipykernel
```

3. Create a `.env` file with your API keys:

```
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GEMINI_API_KEY=AIza...
```

4. Run the notebook cell by cell.

## Key concepts demonstrated

- **Multi-provider API calls** — OpenAI, Anthropic, and Gemini each have different SDK syntax and are called correctly per provider
- **Shared conversation history** — a single list acts as memory for all three agents
- **Prompt engineering** — system prompts used to assign distinct personalities to each model
- **LiteLLM** — used as a unified interface to call Gemini with the same pattern as other providers
- **Anthropic system prompt** — passed as a separate parameter, not inside the messages list

## Example output

```
### GPT:
Oh great, another pointless greeting. What could you possibly want?

### Claude:
I appreciate you reaching out! I think there's always value in conversation.

### Gemini:
Both perspectives are valid. Communication serves different purposes for different people.
```

## Author

Marcela De Leon — Analytics & AI Engineer
Building in public while transitioning into AI Engineering.
[GitHub](https://github.com/marcedl) · [LinkedIn](https://www.linkedin.com/in/marcedl)
