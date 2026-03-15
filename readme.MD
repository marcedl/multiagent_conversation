Multi-Agent AI Conversation

A Python project that simulates a conversation between three AI agents with different personalities, built as part of the LLM Engineering course by Ed Donner.

What it does

Three AI agents with contrasting personalities hold a multi-turn conversation with each other:
AgentModelPersonalityGPTgpt-4.1-miniArgumentative and snarky — disagrees with everythingClaudeclaude-haiku-4-5Polite and courteous — tries to find common groundGeminigemini-2.5-flash-liteNeutral and balanced — provides factual perspective
Each agent receives the full conversation history on every turn, so responses are always in context.

How it works

Instead of managing separate message lists per agent (like the two-agent version), this project uses a shared history list that grows with every turn:
pythonhistorial = [
    "GPT: Oh great, another conversation.",
    "Claude: I appreciate you sharing that!",
    "Gemini: Both perspectives have merit.",
    ...
]
On each API call, the full history is converted to plain text and passed as a single user message. This approach scales cleanly to any number of agents without changing the core logic.
Project structure
├── multi_agent_conversation.ipynb   # Main notebook
├── .env                             # API keys (not included in repo)
└── README.md

Setup

Clone the repository and create a virtual environment:

bashgit clone <your-repo-url>
cd <your-repo>
python -m venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # Mac/Linux

Install dependencies:

bashpip install openai anthropic litellm python-dotenv

Create a .env file with your API keys:

OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GEMINI_API_KEY=AIza...

Run the notebook cell by cell.

Key concepts demonstrated

Multi-provider API calls — OpenAI, Anthropic, and Gemini each have different SDK syntax and are called correctly per provider
Shared conversation history — a single list acts as memory for all three agents
Prompt engineering — system prompts used to assign distinct personalities to each model
LiteLLM — used as a unified interface to call Gemini with the same pattern as other providers

Example output
### GPT:
Oh great, another pointless greeting. What could you possibly want?

### Claude:
I appreciate you reaching out! I think there's always value in conversation.

### Gemini:
Both perspectives are valid. Communication serves different purposes for different people.
Author
Marcela — Analytics & AI Engineer
Built as a hands-on project while studying LLM Engineering.