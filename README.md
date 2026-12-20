# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The starter runs as it is, without learning anything. It prints the score of
`INITIAL_INSTRUCTIONS` on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

### Loop figure and description

```mermaid
flowchart LR
    A[INITIAL_INSTRUCTIONS] --&gt; B[score on learn.json]
    B --&gt; C[balanced mistakes by question kind]
    C --&gt; D[optimizer llm_creative rewrites instructions]
    D --&gt; E[score candidate on check.json]
    E --&gt; F{candidate_check &gt; best_check + 0.75?}
    F -- yes --&gt; G[keep candidate as best]
    F -- no --&gt; H[reject candidate]
    G --&gt; I[rescore learn.json with best]
    H --&gt; I
    I --&gt; J{rounds left and not stale twice?}
    J -- yes --&gt; C
    J -- no --&gt; K[return best instructions]
```

My loop is hill climbing with a small keep margin. It starts from neutral instructions, scores them on `learn.json` and `check.json`, then each round shows the optimizer up to ten wrong rows balanced across the six question kinds (`change`, `growth`, `share`, `by how much`, `average`, `ratio`). The optimizer prompt asks for general formulas and sign/unit conventions, explicitly forbids company-specific memorization and early rounding, and caps the rewrite at about 220 words. A candidate is kept only when its full `check.json` score beats the incumbent by more than 0.75 percentage points; otherwise it is rejected. The loop stops after at most five rounds, after two consecutive rejected rounds, or before the shared call counter gets close to the 1,500-call cap. For answering, `answer()` first asks the analyst for a JSON formula and evaluates it with `calc()`; if the formula is missing or invalid, it falls back to a direct JSON numeric answer. This keeps long arithmetic exact while still allowing the learned instructions to choose the desk's convention.

### Scores

![Check score per round](check_score.png)

| Run item | Score |
| --- | ---: |
| initial `learn.json` | 40.0% |
| initial `check.json` | 36.0% |
| round 1 candidate `check.json` | 90.0%, kept |
| round 2 candidate `check.json` | 100.0%, kept |
| final `test.json` | **100/100 = 100.0%** |

The run used 542 model calls in `improve()` (428,444 input tokens and 72,860 output tokens), below the 1,500-call limit.

### What the loop learned

The final instructions are in `best_instructions.txt`. On the public Harbour desk the loop learned that `change` and multi-year `growth` are reported as percentages, with `growth` treated as CAGR over the year intervals; `share` means part/base times 100, while a change in share is a percentage-point difference; `by how much` is a positive magnitude in the direction named by the question, not a signed delta; `average` is the arithmetic mean; and `ratio` is a unitless decimal rather than a percentage. One rule is still slightly risky: the learned edge-case rule says to report CAGR or a ratio as undefined when the base is nonpositive rather than changing signs. That convention worked on this desk, but a different desk may define those edge cases differently, so the loop has to relearn them from the private desk's `learn.json` rather than trusting this wording.

There is no remaining wrong row in `results.csv` on the public test set. The closest remaining weakness is therefore not a visible test error but a robustness risk: several ratio/share rows passed only because they were within the 0.01 absolute tolerance (for example T010, T035, T076, T032). If a row label is ambiguous or appears mainly in the notes, formula-first answering can still pick the wrong row; the loop reduces that risk by making the optimizer state row/year identification rules, but it does not eliminate it.
