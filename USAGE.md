# Usage Guide

Open `unified_player.html` in a browser. Use **Browse** or drop a video and a JSON, JSONL, CSV, or TSV annotation file anywhere in the player. The header status shows the detected fields. When an annotation file contains several videos, the player uses the selected video's basename to match `source_media` when possible.

## Review a video

- Click the video or use **Play** to control playback. Use the scrubber, skip by a second, or step by a frame. Frame steps use the current annotation or media FPS when available and fall back to 30 FPS.
- Use **1x**, **2x**, **4x**, or **8x** to zoom the timeline. Concurrent intervals use up to four lanes. Hover over a bar for its range and status, select it to seek to the start, or drag the ruler to scrub. Hatching marks failed machine-draft windows.
- Use **Search records** and the status filter pills to narrow the list, timeline, and overlay. **Follow** highlights live records and scrolls the list during playback. Machine-draft files open in **Actions**, with **Timeline** and **Deferred** tabs when available.
- Select an **Evidence Frames** timestamp to seek to it. Open **Raw Record** to inspect or copy the source JSON.
- Switch between **Light Studio** and **Cinema Dark** from the header. The browser remembers the selected theme when local storage is available.

| Shortcut | Action |
| --- | --- |
| Space | Play or pause |
| Left / Right Arrow | Seek one second |
| Shift + Left / Right Arrow | Seek five seconds |
| Comma / Period | Step one frame |
| O / M / F | Toggle overlay, mute, or fullscreen |
| ? | Open or close shortcuts |

## Supported fields

- Temporal intervals: `time.start_sec` and `time.end_sec`, `start_s` and `end_s`, or `source_start_s` and `source_end_s`. The start is inclusive and the end is exclusive.
- Frame indices with `fps` or `source_fps`.
- Sparse timestamps: `timestamp_sec`, `timestamp_s`, `timestamp`, or `frame_index`. Deferred observations can use their first evidence frame's `timestamp_s`.
- Text labels: `labels.action`, `labels.step`, `labels.narration`, and `labels.dialogue`.
- Boxes: `xywh`, `bbox`, or `x`, `y`, `width`, and `height`.
- Relations: `hand`/`obj`, `from`/`to`, or `subject`/`object`.
- Supervision flags and machine-draft metadata, including the fallback video path and source frame rate.
- JSON arrays, `records`, `annotations`, `data`, `samples`, and JSONL.
- CSV/TSV files with a header row and common field names.

## Minimal input

```json
[
  {
    "id": "sample-001",
    "source_media": "demo.mp4",
    "time": {"start_sec": 2.0, "end_sec": 5.5},
    "labels": {"action": "pick up cup"},
    "boxes": [
      {"id": "hand-1", "label": "hand", "xywh": [120, 80, 180, 220]}
    ],
    "relations": []
  }
]
```

Records without a usable interval or timestamp are displayed as video-level annotations. For custom nested structures, check the header status for detected fields and open **Raw Record** for the original JSON.
