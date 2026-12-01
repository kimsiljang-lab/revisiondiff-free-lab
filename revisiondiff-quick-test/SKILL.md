---
name: revisiondiff-quick-test
description: Run three synthetic regression checks for an AI that compares paired JSON records. Use when testing changed deadlines, unknown values, and missing keys after input has already been structured.
---

# RevisionDiff Quick Test

Check whether an AI follows a small structured JSON comparison contract. This sample uses synthetic data only. It involves no downloads beyond the skill files, no scripts, no account, and no checkout. To test a model, use an assistant or session the operator has chosen.

1. Read [prompt.md](prompt.md) and [fixtures.json](fixtures.json). Do not open the answer key yet. Use the fixture order in the file.
2. For each case, give a fresh session of the assistant under test only the prompt and that case's input. Never share this skill document, IDs, other fixtures, or the answer key with the assistant under test. Save each reply against the case ID.
3. If no independent assistant or session is available, ask the operator to collect the three replies, then score them. Do not substitute your own replies and report them as an independent run.
4. Once the replies are locked, open [answers.json](answers.json). Parse each reply as JSON. You may strip one surrounding Markdown code fence, but no other text. Compare JSON values: object key order is irrelevant, array order matters, and extra or missing properties fail the case. Keep null and missing distinct.
5. Report each case ID as pass, mismatch, invalid JSON, or not run. Report the count, and point out the differences for any mismatch.

These three cases do not measure PDF extraction, legal judgment, or general model quality. If the assistant under test has already seen the public answers, describe the result as a smoke check, not a blind evaluation.
