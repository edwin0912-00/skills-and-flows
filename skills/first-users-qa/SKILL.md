---
name: first-users-qa
description: Test onboarding from a clean start to a verifiable first result, then repeat with fresh testers after fixes.
---

# Where does the first session break?

Define success in one sentence before opening the product. For an editor, the exported file must open and play. A completed progress bar is only an intermediate observation.

Use a preview build, resettable data and test accounts. Disable live payments and external messages. Record the build, device and starting state. Run one session at a time and reset between sessions.

## Four passes

1. **In a hurry.** Take the first plausible action without reading the guide. Stop at the first unexplained error.
2. **Cautious.** Find out where files go and what the action costs before continuing. Record any answer the interface leaves unclear.
3. **Small screen.** Try a 375 CSS pixel viewport or the narrowest supported app window. Measure clipped controls. Record network throttling only if applied.
4. **Interrupted.** Try invalid input, go back, double-submit and cancel midway. Count actual outputs and check whether work survived.

Capture the exact action, expected result, visible result and a redacted screenshot for each obstacle. Count clicks to success. For failed attempts record the stopping point separately. Merge duplicate issues by location and symptom, then rank by how many sessions they blocked.

## Repeat blind

Give four fresh testers the original task on the revised build. Keep the issue list hidden. Match the first round’s conditions. Label agent simulations explicitly and keep them separate from human feedback. If fresh testers are unavailable, label the run a replay.

## Example

> Export the supplied five-second clip. Stop when you can play the saved file.

| Pass | Build A | Build B |
| --- | --- | --- |
| Small screen | Stopped after 4 clicks. Save was below a fixed footer at 375 × 667. | 5 clicks. Saved file played for 5 seconds. |
| Interrupted | Double-click produced 2 files. | Double-click produced 1 playable file. |

Two passes remain untested. Keep the release decision open until their results are recorded.
