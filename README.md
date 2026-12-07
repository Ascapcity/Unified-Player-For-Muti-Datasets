# Unified Video Annotation Player

A standalone browser player for synchronized video annotations. It requires no backend, database, or frontend framework. Select a video and an annotation file, and the player displays labels, temporal segments, bounding boxes, and relations during playback.

## Usage

Open `unified_player.html` and select:

1. A local video file.
2. An annotation file in JSON, JSONL, CSV, or TSV format.

The player infers common field names and converts them into a shared representation. It supports temporal intervals, timestamps, frame indices with FPS, action and step labels, narration, dialogue, `bbox`/`xywh` boxes, and common hand-object relations. If one annotation file contains records for multiple videos, the player first matches the selected video by the basename in `source_media`.

Open a `machine-draft` action discovery JSON directly to inspect its actions, timeline segments, and deferred observations using **Dataset View**. The **Records** panel offers read-only keyword and status filters that also apply to the timeline and playback overlay. Evidence timestamp buttons seek to the corresponding video frames.

## Example input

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

## Automatic format detection

The player recognizes common aliases such as `start/end`, `start_s/end_s`, `onset/offset`, `timestamp`, `frame_id`, `fps`, `action`, `step`, `label`, `video_path`, `bbox`, `xywh`, `relations`, and `interactions`. It also parses CSV/TSV files whose first row contains column names.

The conversion is heuristic. For a fully custom nested format, the player keeps the original record visible and reports a partial conversion instead of guessing the meaning of unknown fields. Add a dedicated mapping rule when exact semantics are required.

## Files

- `unified_player.html`: the standalone player.
- `USAGE.md`: supported formats and the input schema.
- `example_annotations.json`: minimal sample annotation file.

