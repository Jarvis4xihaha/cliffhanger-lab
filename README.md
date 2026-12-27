# Cliffhanger Lab 🧪

**A hook & paywall analyzer for serial-fiction and paywalled short-story authors.**

Paste a chapter — English or Chinese — and Cliffhanger Lab instantly maps where your story grips, where it sags, and exactly where to cut the paywall so free readers convert.

## Why I built it

I write paywalled short fiction, where income lives or dies on three invisible decisions: does the first screen hook, where does the free preview end, and are the reversal/payoff beats spaced so readers never get a quiet place to quit? Editors judge these by feel. Cliffhanger Lab makes them visible — a beat map and a suspense curve you can revise against, in seconds, before you submit.

## What it does

- **Opening hook score** — grades the first 500 characters for suspense signals, questions and punch.
- **Beat map** — a 24-segment heat strip colour-coded by hook / reversal / payoff intensity, with hover detail per segment.
- **Suspense curve** — pacing across the whole chapter, payoff beats marked, recommended paywall cut drawn as a dashed line.
- **Paywall cut recommendation** — finds the strongest suspense peak inside the ideal 25–40% free-preview window, snaps it to a paragraph break, and quotes the exact line readers will hit the wall on.
- **Scores** — hook, suspense density, pacing rhythm, payoff rhythm (0–100).
- **Revision suggestions** — concrete, rule-based fixes: flat stretches, missing pre-paywall payoff, monotonous paragraph rhythm, weak openings, and more.
- **Bilingual** — English/Chinese UI toggle; analysis lexicons cover both languages. Two built-in sample chapters (one EN, one ZH) for one-click demo.

## How it works (honestly)

100% client-side, transparent heuristics — no backend, no API key, no text ever leaves the browser. Signals include suspense/reversal/payoff keyword lexicons (EN + ZH), exclamation/question punctuation, dialogue ratio, and paragraph-length variance. It is a revision compass, not an oracle: it shows authors the *shape* of their chapter so their own judgement can work faster.

## Run it

It's a single self-contained `index.html`. Open it in any browser:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
# or serve it:
python3 -m http.server 8000
```

## Deployment on AWS Amplify

Cliffhanger Lab is a static single-page app, purpose-built for **AWS Amplify Hosting**'s free tier:

1. Push this repo to GitHub.
2. In the Amplify console, connect the repo — no build step needed (static `index.html` at repo root / publish directory `.`).
3. Amplify provisions HTTPS and a public URL automatically; every push redeploys.

<!-- TODO: replace with the live Amplify URL after deployment -->
**Live demo:** TODO_AMPLIFY_URL

Built for the **AWS Amplify Your Ideas** hackathon (#personal-expression), using the AWS Agent Toolkit's Amplify skill for deployment guidance.

## Roadmap

- Per-paragraph inline annotations in the editor
- Genre presets (suspense, romance, revenge爽文, rules-horror) with tuned lexicons
- Chapter-over-chapter comparison for serials
- Optional Amazon Bedrock-powered deep critique for authors who want LLM feedback on top of the local heuristics

## License

MIT
