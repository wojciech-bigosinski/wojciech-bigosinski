# Wojciech Bigosiński

**Senior Research Engineer · Kraków, Poland** · [wbigosinski.com](https://wbigosinski.com/)

I started out building web interfaces, then moved on to the APIs behind them. These days I work on both sides of an API call, from the Python service handling a request to the AI agent deciding whether to send it.

I build and evaluate AI agents, with a focus on context engineering and tool orchestration. I’m particularly interested in where to draw the line between what the model decides and what the code guarantees.

I also build pipelines that use AI models to process large datasets. I measure how changes to the pipeline affect both throughput and the quality of the results.

My backend work has ranged from building services for online stores to optimizing FastAPI and PostgreSQL applications.

## Selected projects

### [Transformers Deep Dive](https://github.com/wojciech-bigosinski/transformers-deep-dive)

I built a small GPT-style language model in PyTorch so you can follow a single prediction from input to output. [Train it from scratch](https://github.com/wojciech-bigosinski/transformers-deep-dive/blob/main/tiny-py/transformer_training.ipynb) on a CPU, then [inspect the learned weights](https://github.com/wojciech-bigosinski/transformers-deep-dive/blob/main/tiny-py/transformer_deep_dive.ipynb) to see how each attention head uses earlier words.

### [Yunmiao](https://wbigosinski.com/#yunmiao)

I built Yunmiao to practice Mandarin. If I say 卖 (*mài*, sell) when the exercise expects 买 (*mǎi*, buy), a speech recognizer can silently correct my mistake. That led me to [test tone recognition separately from transcription](https://wbigosinski.com/writing/mandarin-tones).

### [Auto Prerequisites](https://github.com/wojciech-bigosinski/palworld-auto-prerequisites)

I built a Palworld mod that schedules crafting jobs in Lua. It resolves crafting dependencies, waits for materials and retries unconfirmed jobs up to a fixed limit. The [planner tests](https://github.com/wojciech-bigosinski/palworld-auto-prerequisites/blob/main/tests/test_planner.lua) show what happens when two recipes compete for the same resources.

## Writing

- [The tool timed out. Did it work?](https://wbigosinski.com/writing/agent-retries) — Testing whether an agent can retry a request without creating a duplicate ticket.
- [Where did the other 180 ms go?](https://wbigosinski.com/writing/data-performance) — Tracing a slow API request beyond the SQL query.
- [Can a transcript hear a tone?](https://wbigosinski.com/writing/mandarin-tones) — Evaluating Mandarin pronunciation when speech recognition masks a mistake.
