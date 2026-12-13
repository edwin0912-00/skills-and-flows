---
name: github-readme-flow
description: Write a short GitHub README around a reproducible example, verified implementation details and explicit limits.
---

# Start with something a reader can try

Inspect a clean checkout of the exact revision you intend to describe. Read the entry point, build instructions, tests and latest release notes. Write down which features exist only on the development branch.

## Choose one example

Pick the smallest input that shows a difficult part of the project. Run it in a fresh directory. Record prerequisites, command, expected output and one failure case. Keep setup steps that were easy to overlook on your own machine.

For a visual tool, show the result directly below the introduction. Use shareable fixtures. Compare the same frame and crop on both sides. Inspect every exported frame for private data, clipping and error states. For a CLI, a short terminal transcript often works better.

## Write the page

1. Name the tool, who uses it and what comes out.
2. Show the example and link the fixture. Put the shortest working path beside it.
3. Follow the input through the code. Link the file where the important decision happens. Credit libraries for the work they do.
4. State one boundary the reader is likely to hit. Put long setup notes and measurements in linked documents.
5. For performance claims, include hardware, input, revision and method. Remove claims that cannot be reproduced.

## Example

> Rewrite the opening for a tool that checks subtitle timing. Use the included overlap fixture.

**Cuecheck** reports overlapping subtitle cues before export.

```text
$ cuecheck samples/overlap.srt
Cues 8 and 9 overlap by 120 ms
```

Cue 8 ends at 12.540 seconds. Cue 9 starts at 12.420. The checker reports the overlap and leaves both timestamps unchanged. It cannot tell whether two people were speaking at once.

## Before publishing

Repeat the command from a clean clone. Check relative links with case-sensitive paths, inspect the rendered page at phone width and confirm the release link points to the version shown. Review the staged files for secrets and rights to any media. Publish only to the approved remote and verify the live default branch.
