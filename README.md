# Relationship Decision Support Tool

A private, browser-based tool that turns messy relationship details into a structured, explainable read. It answers one small question (should I send this text right now?) and one bigger one (how well does this person fit my life and goals?).

## What it does

- **Text check:** weighs your reason for texting, unanswered messages, mood and draft, then shows the points behind the answer.
- **Receipts:** log specific moments as green or red flags. Things someone did count more than things they said, and personal theories are saved but never scored.
- **Fit score:** compares age, education, social life, career, family, distance and values, weighted by how much each one matters to you.
- **Between us:** sets your feelings beside what the other person has shown, with space for moments and unsaid thoughts. Feelings are kept separate from the scores.
- **Gaps and unknowns:** ranks the biggest mismatches and turns blank answers into questions to ask.

## Design choices

- **The answer comes last:** seven short panels build from facts to feelings to the final prediction, so a score does not color the answers.
- **Explainable:** the scoring is plain arithmetic, and the reasons are shown beside the result.
- **Honest about uncertainty:** every fit score says how many answers it is based on.
- **Safety first:** pressure, monitoring or fear overrides the scores instead of being averaged away.
- **Private by default:** no accounts, tracking or network requests. Data stays in your browser.

## Run it

Download `index.html` and open it in a browser. There is nothing to install.

## Limits

The weights are judgment calls, not validated research. The tool helps organize what you know. It can't tell you what someone else feels.

Built with HTML, CSS and vanilla JavaScript.
