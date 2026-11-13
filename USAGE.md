# Usage Guide

Open `unified_player.html`, choose one video file and one JSON, JSONL, CSV, or TSV annotation file, and press **Play**. The player detects the file type and common field names before converting each record to a shared structure. If an annotation file contains multiple videos, records are filtered by the selected video's basename and `source_media` when possible.

The player runs entirely in the browser. Annotation files are read locally and no server is required.

## Supported fields

- Temporal intervals: `time.start_sec` and `time.end_sec`.
- Frame indices with `fps` or `source_fps`.
- Sparse timestamps: `timestamp_sec`, `timestamp`, or `frame_index`.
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
