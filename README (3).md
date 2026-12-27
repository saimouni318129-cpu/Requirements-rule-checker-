# Requirements Rule Checker

A single-page tool for business analysts. Paste a client meeting transcript, an email thread or a BRD, click **Check**, and fixed rules list what is unclear or missing. It uses no AI and makes no network calls, so everything runs in the browser.

**Personal project. All sample text in the tool is made up. No company or client data is used.**

## The problem
Requirements discussions often leave gaps (vague wording, missing numbers, no owner) and hidden disagreements. These are found late and cause rework.

## What it finds
| Tab | What it shows |
|---|---|
| Gaps | Vague words, missing numbers, missing owners, open decisions, missing edge cases, and missing BRD sections |
| Conflicts | Different numbers for the same thing, and replies that push back on the previous speaker |
| Questions to send | Follow-up questions for the person who said it |
| Requirements | Requirement-like sentences tagged Functional, Non-functional or Business rule |
| Draft stories | "As a ..., I want ..." stories with acceptance criteria, when a role can be found |

## How to use it
1. Open `index.html` in a browser, or the GitHub Pages link below.
2. Paste a transcript, email thread or BRD, or click one of the sample buttons.
3. Read the tabs. Use "Copy report as Markdown" to take the report with you.

## How it works
All rules are plain lists at the top of the script in `index.html` (vague words, number triggers, BRD sections, edge cases). Edit a list to change what it finds. The "How it checks" panel in the page shows them.

## Limits
- It matches words, not meaning, so it can flag things that are fine and miss subtle problems. Review every finding.
- Conflict detection is a guess based on numbers and pushback phrases.
- Draft stories are templates. The "so that" benefit is left for the analyst to confirm.

## Live demo
Try it here: https://saimouni318129-cpu.github.io/Requirements-rule-checker-/
