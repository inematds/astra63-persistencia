# Worth waiting 13 hours? · GPT-6.3 Astra’s persistent mode

[![Worth waiting 13 hours? More time improved accuracy. Does it fit your deadline?](guia/assets/banner-en.jpg)](https://inematds.github.io/astra63-persistencia/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

This calculator helps you decide whether you have time to let your AI work longer. GPT-6.3 Astra, OpenAI’s AI, now has a persistent mode that can work on the same problem for hours. On a math test, it scored 78.5% versus 67.3%, with reported average times of 13 hours versus 44 minutes. Enter how many hours you have to see which mode fits. There’s also a ready-to-use prompt to help you decide with your AI. All you need is a browser.

## 📖 User guide

Full guide: **https://inematds.github.io/astra63-persistencia/guia/en/**

Open the calculator in your browser (in Portuguese) at https://inematds.github.io/astra63-persistencia/kit/

<!-- VIDEO: astra63-persistencia -->

## Start by pasting this prompt into your AI

```text
I want to decide whether to let an AI work on my task for hours or use the shorter mode. Help me decide before you start the task.

Published results for GPT-6.3 Astra, for reference:
- Math research: 67.3% correct in Maximum mode (reported average of 44 minutes) and 78.5% in Persistent mode (780 minutes).
- KernelGen 1P, a highly specialized coding test: 60.8% in Maximum mode (39 minutes) and 76.5% in Persistent mode (1164 minutes).
The scores come from OpenAI. The times are reported averages and may vary.

1. Ask what the task is, when it’s due, and how much time I need to review the answer. Wait for my reply.
2. Subtract review time from the time I have until the deadline. Tell me which mode’s average runtime fits and show the math.
3. Tell me whether my task is similar to these tests. If it isn’t, tell me the numbers don’t apply to my task.
4. Set up a test. Run the same task in both short and long modes. Repeat the short run if time allows. Say what counts as a good answer.
5. Give me a log to fill out with the start time, when I got the first usable answer, how many minutes I spent fixing it, and what errors remained.
6. Tell me when to stop waiting and submit what I have.
Use plain language.
```

## Limitations

- The accuracy rates come from OpenAI’s internal evaluations on difficult problems.
- The average times come from analysis of the launch. The announcement didn’t include these figures, and INEMA didn’t measure them.
- An average doesn’t guarantee when you’ll get a response.
- We didn’t measure cost or subscription usage.

## How much it costs

The guide, the calculator, and the ready-to-use prompt are free, with no API key. To decide, use the AI chatbot you already have. To try persistent mode, you need Codex, and hours of work use more of your subscription. Check the price on the official website.

- **🧠 AI:** It helps you decide, sets up the test, and does your task in short and long modes. All of this uses your plan's limit.
- **⚙️ Software, no AI:** The calculator runs in your browser, even on your phone. It only runs the numbers already saved on the page and doesn't talk to any AI.

## What’s in the kit

This kit helps you decide before you start whether Persistent mode fits your deadline or Maximum mode is the better choice. Here’s what you get:

**What’s in the kit**

- **[Deadline calculator](kit/index.html)**: compares the hours you enter with each mode’s average time and tells you whether both modes fit, only Maximum fits, or neither fits.
- **[Accuracy and wait time comparison](kit/index.html)**: shows how many percentage points Persistent gains and how many times as long it takes on two hard tests.
- **[Ready-to-use prompt](README.en.md)**: tells your AI to ask for your deadline, show the math, set up a test with a task of your own, and set a time to stop.

**What else is included**

- **[Guide to building it from scratch](PLAYBOOK.en.md)**: walks you through rebuilding the calculator in an empty folder, with the complete code and a prompt for your coding AI.
- **[Examples to check the math](README.en.md)**: gives you 8-hour and 14-hour deadlines with the expected results so you can check that the calculator works.
- **[English and Spanish versions](PLAYBOOK.en.md)**: includes the overview and build guide in both languages so you can share them with people who don’t read Portuguese.

---

## Technical setup

You’ll need a browser. To run it locally, you’ll also need `git` and Python 3. No API key is required.

```sh
git clone https://github.com/inematds/astra63-persistencia.git
cd astra63-persistencia
python3 -m http.server 8091 --bind 127.0.0.1
```

Open http://127.0.0.1:8091/kit/

| File | What it is |
|---|---|
| `kit/index.html` | The calculator (in Portuguese), with a test selector, a deadline field, accuracy rates, and average times |
| `guia/` | This explanation in three languages |

To try it, choose a test, enter your deadline, and compare the modes. The test and mode names below match the Portuguese interface.

| Test | Deadline | Expected result |
|---|---|---|
| Pesquisa matemática | 8 h | Only `máximo` fits |
| Pesquisa matemática | 14 h | Both modes fit |
| Programação muito especializada (KernelGen 1P) | 14 h | Only `máximo` fits |

## The process from start to finish

1. 🧠 Record the published accuracy rates and reported average times · `kit/index.html`
2. ⚙️ Compare the deadline you entered with each average · same page
3. 🤖 Decide with your AI and set up the test · prompt above
4. 🤖 Run the shorter mode first, then the longer one
5. 🧠 Record when you got the first usable answer and submit your work by the deadline

Build from scratch with the [PLAYBOOK](PLAYBOOK.en.md) · Find the accuracy rates in the [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
