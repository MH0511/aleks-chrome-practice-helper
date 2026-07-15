# ALEKS Chrome Practice Helper

[![Codex skill](https://img.shields.io/badge/Codex-skill-10a37f?style=flat-square)](https://github.com/MH0511/aleks-chrome-practice-helper)
[![License: MIT](https://img.shields.io/badge/License-MIT-1f883d?style=flat-square)](LICENSE)

An opinionated Codex skill for helping a learner work through ALEKS practice or homework **inside their own logged-in Chrome session**. It reads the active question, solves it, enters the answer, clicks `Check`, and explains the key math idea along the way.

It is built for the awkward parts of ALEKS: custom math fields, graph canvases, geometry proof tables, and continuing question-by-question without losing the session.

## What It Does

- Works from the learner's existing ALEKS Chrome tab.
- Solves one question at a time and verifies it with `Check` or `Validate`.
- Handles regular inputs, multiple choice, tables, graphing widgets, and common geometry-proof flows.
- Gives short, useful explanations in the learner's language, including Chinese prompts.
- Recovers carefully from common Chrome-extension connection problems.

## Guardrails That Matter

This skill is deliberately constrained. It will:

- **never click `Submit Assignment`** or a final-submit control unless the user explicitly asks for that exact action at the time;
- never bypass a login, CAPTCHA, paywall, or browser warning;
- stop to diagnose a wrong answer instead of repeatedly guessing; and
- keep the work in the user's authenticated Chrome session rather than searching for unrelated answer keys.

## Install

Ask Codex to install this public skill from:

```text
https://github.com/MH0511/aleks-chrome-practice-helper/tree/main/aleks-chrome-practice-helper
```

For example:

```text
Install the Codex skill from https://github.com/MH0511/aleks-chrome-practice-helper/tree/main/aleks-chrome-practice-helper
```

After installation, start a new Codex turn so the skill is available.

## Use It

Open ALEKS in Chrome, navigate to the question where you want help, then ask Codex:

```text
Use $aleks-chrome-practice-helper to continue the ALEKS questions in my current Chrome tab, fill each answer, click Check, and continue without submitting the assignment.
```

Chinese examples:

```text
用 $aleks-chrome-practice-helper 继续做我 Chrome 里的 ALEKS 题，逐题填答案并点 Check，不要 Submit Assignment。
```

```text
我不知道这一题怎么填。用 $aleks-chrome-practice-helper 帮我填上、点 Check，并用中文简短解释。
```

## How The Session Flows

```text
Read question -> Solve -> Fill answer -> Check / Validate -> Confirm -> Continue
                                      |
                                      +-> Wrong? Read feedback and diagnose first
```

The skill uses ordinary page controls whenever possible. When ALEKS renders a canvas graph or an older proof editor that normal browser automation cannot address reliably, it switches to the more suitable Chrome interaction method and verifies the visible result before checking.

## Requirements

- Codex with Chrome control available.
- An ALEKS page already open in the user's signed-in Chrome profile.
- Clear authorization from the learner to enter answers and click `Check`.

The skill does not create an ALEKS account, sign in on someone else's behalf, or make a final submission.

## Repository Layout

```text
aleks-chrome-practice-helper/
├── aleks-chrome-practice-helper/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/aleks-chrome-playbook.md
├── LICENSE
└── README.md
```

`SKILL.md` contains the concise operating rules. The playbook keeps the detailed ALEKS interaction patterns separate so Codex only loads them when needed.

## Contributing

Useful contributions include compatibility notes for ALEKS input types, clearer recovery steps, and improvements that make the workflow safer or easier to learn from. Please keep the central rule intact: no automatic final submission and no access-control bypasses.

If this skill helps your study workflow, a GitHub star makes it easier for other Codex users to discover.

## License And Trademark Notice

Released under the [MIT License](LICENSE). ALEKS is a trademark of its respective owner. This project is independent and is not affiliated with or endorsed by ALEKS.
