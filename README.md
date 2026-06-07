# baltic-llm-eval

Evaluation harness for the Baltic-9 multilingual LLM benchmark (Phase 1: Polish,
Finnish, Swedish, Estonian, Latvian, Lithuanian, Danish, German, Ukrainian).

This is a skeleton: it loads prompt sets, runs them against models behind a
common interface, and exports a grading sheet for native-speaker scoring. The
Anthropic provider is wired; the other six models in the roster are stubs with a
clear place to add them. Automated metrics (BLEU / METEOR / BERTScore, the 30%
component) are deferred until the human grading loop works end to end.

## Layout

```
prompts/polish.yaml          first 5 prompts (1 per rubric category)
src/baltic_eval/
  models.py                  Prompt, PromptSet, RunResult (pydantic)
  prompts.py                 YAML loader
  providers/base.py          ModelClient ABC + registry
  providers/anthropic.py     the one wired provider
  providers/_example_openai.py  template for the next provider
  roster.py                  full 7-model target list
  runner.py                  run prompts x models, capture errors per call
  export.py                  run records -> grading CSV (optional blinding)
  metrics.py                 BLEU / METEOR / BERTScore stubs
  cli.py                     validate / models / run / export
```

## Setup

```bash
uv sync
cp .env.example .env        # then add ANTHROPIC_API_KEY
```

## Use

```bash
# 1. check the prompt set — no API calls, no key needed
uv run baltic-eval validate prompts/polish.yaml

# 2. see what is wired vs. planned
uv run baltic-eval models

# 3. run against the wired model(s)
uv run baltic-eval run prompts/polish.yaml

# 4. build a grading sheet from the run
uv run baltic-eval export outputs/run.jsonl
```

`run.jsonl` is the raw record (one line per prompt x model, including errors).
`grading.csv` is one row per gradeable output with blank score columns matching
the five rubric categories — paste into Google Sheets and build the Form, or
grade in place.

## Adding a provider

Copy `providers/_example_openai.py`, implement `complete()`, add `@register("<key>")`,
import it in `providers/__init__.py`, and add the key to `.env.example` and `roster.py`.
Nothing else changes — `runner` and `cli` discover models through the registry.

## Scope notes

- Five categories x 20 prompts = 100 per language. The committed seed here is 5.
- Scoring is 70% native-speaker rubric + 30% automated metrics. Only the 70% is
  scaffolded; metrics.py is a stub on purpose.
- Russian is excluded by design (Baltic Sea framing); other Cyrillic languages
  (Ukrainian, later Bulgarian) are included.
- Grading rubric: see `rubric-v0.md` in the project knowledge base.

License: MIT.
