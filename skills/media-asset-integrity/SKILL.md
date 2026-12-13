---
name: media-asset-integrity
description: Check for duplicate footage, wrong speakers and mismatched dialogue before editing or rebuilding a cut.
---

# Check the takes before cutting

Ask for the approved shot list and a read-only source folder. Work from a copy. Give each expected shot a row, including missing shots.

## 1. Find byte-for-byte copies

On macOS, run this from the source folder. It prints each digest alongside its paths.

```sh
find . -type f \( -iname '*.mov' -o -iname '*.mp4' \) -exec shasum -a 256 {} + | sort
```

If the list is empty, stop and check the folder and extensions. Group matching hashes. A repeated cutaway may be intentional. Two different lines assigned the same full take need a timecode check. A re-encode changes the hash even when the picture is identical.

## 2. Compare the picture and words

- Sample the start, middle and end of each take. Arrange the frames by expected performer and compare them with the approved reference. Mark ambiguous matches for review.
- Play the exact interval used by the edit. Write down its first and last words and compare them with the script. Keep the time base and source path with each interval.
- For a bad ending, mark the last clean word and check the cut at playback speed. Keep the original intact.
- Check overlays against the visible subject at the tightest frame. Record the frame number and the measured gap in pixels.

## 3. Test the check

In a disposable copy, replace one take with a duplicate. The report must flag the pair. Compare against an independently approved reference. Record which tool produced each measurement and leave unmeasured checks open.

## Example

> Audit scene 4 without moving any files. Can I cut lines 7 and 8?

| File | Expected | Observed | Decision |
| --- | --- | --- | --- |
| 07.mov | “Take the stairs” | Correct through 00:03.200, then a camera bump | Use 00:00.400–00:03.200 |
| 08.mov | “Wait for me” | Same SHA-256 as 07.mov, line absent throughout | Request the missing take |

The editor can cut line 7. Line 8 stays open. Put any replacement in a new folder and rerun the comparison.
