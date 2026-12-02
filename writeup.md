## Design decisions

**Plain Python loop, no framework.** I wrote the agent loop myself instead of using LangGraph or CrewAI. The control flow is short enough to read in one sitting, and I wanted to understand and be able to explain every step: plan, act, observe, repeat.

**Separate planning step.** Before any tool runs, one LLM call turns the goal into a numbered plan, and the plan is printed as a visible trace. The same plan is then given to the agent loop as context. Keeping planning separate from execution makes the agent's intent easy to inspect.

**The LLM decides, the code only executes.** There are no hard-coded rules or fixed workflows. The LLM chooses which tool to call, with what input, and when it is finished. The code runs the tool and returns the result.

**Errors are observations, not crashes.** If a tool raises an exception, the error text is sent back to the LLM as the tool result. The agent can then retry, rephrase a query or switch tools. LLM calls themselves are retried with a growing delay, because the free tier has rate limits.

**Failure injection for testing.** Setting `INJECT_FAILURE=<tool>` makes that tool fail once with a simulated timeout. This lets me show recovery deliberately instead of waiting for a real failure. See `examples/run3_failure.log`.

**Free, keyless tooling.** Gemini free tier for the LLM and DuckDuckGo for search, so anyone can run the project without paying. Keys live in `.env` (or Colab Secrets) and never in the repo.

**Structured report.** The system prompt requires fixed sections (Goal, Plan, Steps Taken, Findings, Failures and Recovery, Sources), and each report is saved to `outputs/`.

## Limitations

- **Snippet-based evidence.** In my runs the agent often relied on search snippets and rarely opened pages with `fetch_page`, so figures like prices can be approximate or out of date.
- **Reflection is prompt-driven.** The agent is asked to check whether the goal is met before finishing, but there is no separate verification step in code.
- **Memory is minimal.** `write_note` saves notes in memory for one run, and the agent cannot read them back with a tool.
- **Tool robustness.** `fetch_page` returns plain text only, truncated to 4000 characters, and can fail on JavaScript-heavy or bot-blocking sites. Search has no tool-level retry beyond what the LLM decides to do.
- **Model availability changes.** Google retired `gemini-2.5-flash` for new users while I was building this, so the model name is configurable through `MODEL`.
- **Light testing.** Unit tests cover the tools and need no API key. There is no automated evaluation of the agent's answer quality.
- **Free-tier limits** can slow or interrupt long runs.
