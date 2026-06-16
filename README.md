# Python AI Agent From Scratch

This is a learning project where I cloned and studied [techwithtim/PythonAIAgentFromScratch](https://github.com/techwithtim/PythonAIAgentFromScratch) to understand how a basic AI research agent works under the hood.

## What This Project Does

You ask the agent a question. The agent uses an LLM (OpenAI, Anthropic, or Gemini, depending on what you configure) along with external tools to research the answer, then saves the structured result to a local text file.

## How It Works

1. **You type a question** into the command line.
2. **The LLM decides which tool(s) to use** — it can search the web (DuckDuckGo), look up a quick summary on Wikipedia, or both.
3. **The agent gathers information** from those tools and reasons over it.
4. **The final answer is structured** (topic, summary, sources, tools used) using Pydantic, instead of just a plain block of text.
5. **The result is saved** to a `research_output.txt` file, so every research session you run gets logged with a timestamp.

## Project Structure

```
.
├── main.py            # Entry point — runs the agent and handles user input
├── tools.py            # Defines the tools: web search, Wikipedia lookup, save-to-file
├── requirements.txt    # Python dependencies
├── sample.env          # Example environment file (rename to .env and add your keys)
└── README.md
```

## Tools Used by the Agent

- **Search Tool** — Searches the web using DuckDuckGo for current information.
- **Wikipedia Tool** — Pulls a short summary from Wikipedia for factual lookups.
- **Save Tool** — Writes the agent's final structured answer to `research_output.txt`, appending a timestamp so past research isn't overwritten.

## Tech Stack

- Python
- [LangChain](https://www.langchain.com/) — agent orchestration and tool-calling
- Pydantic — for parsing the LLM's response into a structured format
- An LLM provider — OpenAI, Anthropic, or Google Gemini (whichever API key you provide)

## Setup

1. Clone the repo:
   ```bash
   git clone https://github.com/techwithtim/PythonAIAgentFromScratch.git
   cd PythonAIAgentFromScratch
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up your environment variables:
   ```bash
   cp sample.env .env
   ```
   Then open `.env` and add your API key(s), for example:
   ```
   OPENAI_API_KEY=your-openai-api-key
   ANTHROPIC_API_KEY=your-anthropic-api-key
   GEMINI_API_KEY=your-gemini-api-key
   ```

5. Run the agent:
   ```bash
   python main.py
   ```

## Example

```
What can I help you research? What is quantum computing?

Agent: [searches the web and Wikipedia, then summarizes]
Data successfully saved to research_output.txt
```

The output file will contain a structured, timestamped entry with the topic, summary, and sources used.

## What I Learned

Going through this project helped me understand:
- How an LLM-based agent decides which tool to call based on the user's question.
- How to combine multiple data sources (live web search + Wikipedia) in one agent.
- How to use Pydantic to force an LLM's response into a clean, structured format instead of raw text.
- How to persist agent output to a file so research isn't lost between runs.

## Credit

This project is based on [techwithtim's](https://github.com/techwithtim) tutorial and repository. I cloned it to learn how AI agents are built from scratch using LangChain.