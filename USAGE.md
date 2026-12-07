# Usage Guide

Open `unified_player.html`, choose one video file and one JSON, JSONL, CSV, or TSV annotation file, and press **Play**. The player detects the file type and common field names before converting each record to a shared structure. If an annotation file contains multiple videos, records are filtered by the selected video's basename and `source_media` when possible.

The player runs entirely in the browser. Annotation files are read locally and no server is required.

For a `machine-draft` action discovery JSON, the player opens **Actions** by default. Use **Dataset View** in **Records** to inspect **Timeline segments** or **Deferred observations**, when available. The player uses the draft's video path and frame rate as fallbacks for records missing that metadata.

Use the read-only **Search records** and status filters to narrow the list, timeline markers, and playback overlay. Select a record to jump to its start or timestamp. **Current annotation** displays available status, review details, and evidence timestamps. Select an evidence timestamp to seek to that frame.

## Supported fields

- Temporal intervals: `time.start_sec` and `time.end_sec`, `start_s` and `end_s`, or `source_start_s` and `source_end_s`. The start is inclusive and the end is exclusive.
- Frame indices with `fps` or `source_fps`.
- Sparse timestamps: `timestamp_sec`, `timestamp_s`, `timestamp`, or `frame_index`. Deferred observations can use their first evidence frame's `timestamp_s`.
- Text labels: `labels.action`, `labels.step`, `labels.narration`, and `labels.dialogue`.
- Boxes: `xywh`, `bbox`, or `x`, `y`, `width`, and `height`.
- Relations: `hand`/`obj`, `from`/`to`, or `subject`/`object`.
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

Records without a reliable time interval are displayed as video-level annotations. Unknown custom nested structures remain visible in the raw-record panel and are reported as partially converted; the player does not invent temporal semantics.
