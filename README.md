---
title: RevisionDiff Bench Quick Test
emoji: 🧪
colorFrom: green
colorTo: blue
sdk: static
app_file: index.html
---

# RevisionDiff Bench: free quick test

Three synthetic fixtures for checking whether an AI accurately compares structured JSON pairs. No account, external library, backend, API key, or downloads are needed to use the published demo. The code runs locally in the browser and stores no responses. The optional Gumroad link takes you away from the demo.

## Run locally

Open `index.html` in a modern browser. Choose a case, copy only its prompt and input into your AI, and paste its output back into the local checker. Reveal the expected answer separately. If direct clipboard access is unavailable, the button selects the prompt so you can copy it yourself. The checker compares JSON values (object key order doesn't matter); use synthetic data only.

## Host as a static demo

- **GitHub Pages:** put `index.html` and this README in the root folder selected for Pages.
- **Hugging Face Static Space:** use the Static SDK and place these two files at the repository root; the README front matter selects `index.html` as the entry point.

No deployment is needed to run the demo locally. It is not a PDF parser, legal decision tool, or production safety benchmark.

The optional [paid 24-case kit](https://siljang.gumroad.com/l/revisiondiff-bench) includes a downloadable JSONL set, full prompt, standalone expected responses, and a Python reference baseline.
