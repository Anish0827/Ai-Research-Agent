
# Autonomous Research Agent

An AI agent that takes a goal in plain English, writes a visible plan, executes it
step by step with tools, recovers from failures, and produces a structured
markdown report. There are no hard-coded responses or fixed workflows: the LLM
plans, chooses tools and decides when it is done.

## Features

- **Visible planning trace:** a numbered plan is generated and printed before any tool is used.
- **Tool use:** `web_search`, `fetch_page`, `write_note`.
- **Self-correction:** tool errors are returned to the LLM as observations, so it can retry or switch tools instead of crashing.
- **Failure injection:** set `INJECT_FAILURE=<tool_name>` to make that tool fail once, to demonstrate recovery.
- **Structured output:** the final report is saved to `outputs/` with fixed sections.
- **Retries:** LLM calls retry with a delay (useful for free-tier rate limits).

## Architecture

## Architecture

```
    A[User goal via CLI] --> B[Planner: LLM writes numbered plan]
    B --> C[Plan printed as planning trace]
    C --> D[Agent loop: LLM picks next action]
    D -->|tool call| E{Tools}
    E --> E1[web_search]
    E --> E2[fetch_page]
    E --> E3[write_note]
    E1 --> F[Result or error]
    E2 --> F
    E3 --> F
    F -->|observation sent back to LLM| D
    D -->|no more tool calls| G[Final structured report]
    G --> H[Saved to outputs/report.md]
```

```
Goal -> Planner (LLM writes plan) -> Agent loop (LLM picks tool) <-> Tools
                                          |
                                          v
                              Final report -> outputs/
```

Loop (max 12 steps):

1. **Plan:** the LLM breaks the goal into numbered steps and names the tool for each.
2. **Reason:** the LLM decides the next action from the plan and previous results.
3. **Act:** the chosen tool runs.
4. **Observe:** the result or error goes back to the LLM.
5. **Finish:** when the LLM makes no more tool calls, its answer is the final report.

## Tools

| Tool | What it does |
|------|--------------|
| `web_search(query)` | DuckDuckGo search, returns the top 5 results |
| `fetch_page(url)` | Fetches a page and returns the first ~4000 characters of text |
| `write_note(note)` | Saves a key finding to the agent's scratchpad |

## Project structure

```
.
├── main.py            # CLI entry point, saves the report
├── agent.py           # planner + agent loop
├── tools.py           # tool functions + failure injection
├── requirements.txt
├── .env.example
├── tests/             # unit tests (no API key or internet needed)
├── docs/              # architecture diagram, write-up
├── examples/          # sample run logs
└── outputs/           # generated reports
```

## Installation

Requires Python 3.10+ and a free Gemini API key from https://aistudio.google.com/apikey

```bash
git clone 
cd Ai-Research-Agent
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # Windows: copy .env.example .env
```

Open `.env` and set `GEMINI_API_KEY`. Never commit this file.

## Usage

```bash
python main.py "Compare top 3 electric scooters in India under 1.5 lakh"
```

The agent prints the plan, each tool call, and the final report, and saves the
report to `outputs/report_<timestamp>.md`.

### Demonstrating failure recovery

```bash
# Linux / Mac
INJECT_FAILURE=web_search python main.py "Compare top 3 electric scooters in India under 1.5 lakh"

# Windows (PowerShell)
$env:INJECT_FAILURE="web_search"; python main.py "Compare top 3 electric scooters in India under 1.5 lakh"
```

The first `web_search` call raises a simulated timeout. The error is shown to the
agent, which should retry or adapt its plan. A sample is in `examples/run3_failure.log`.

## Tests

```bash
pip install pytest
pytest -q
```

## Sample runs

- `examples/run1.log`: normal run
- `examples/run2.log`: normal run, different goal
- `examples/run3_failure.log`: run with an induced tool failure

## Configuration

- `GEMINI_API_KEY`: your API key (required)
- `MODEL`: model name, default `gemini-2.5-flash`. If you get "model not found", set it to a model available in your AI Studio account.
- `INJECT_FAILURE`: optional, name of a tool to fail once for testing

## Assumptions

- No dataset is provided. All data is fetched live through web search at run time.
- The LLM is the Gemini API free tier; web search uses DuckDuckGo (no key needed).

## Limitations

- Free-tier API limits can slow runs.
- `fetch_page` returns plain text only and may fail on JavaScript-heavy or bot-blocking sites.
- Notes saved with `write_note` live in memory for one run only.
- Report quality depends on search results and the LLM.

## Write-up

Design decisions, limitations and next steps: [docs/writeup.md](docs/writeup.md)
