# Unified Video Annotation Player

A standalone browser player for reviewing video annotations. Play a local video with synchronized labels, temporal intervals, bounding boxes, and relations, entirely offline.

## Usage

Open `unified_player.html` in a browser. Browse for the files or drop them anywhere in the player.

1. A local video file.
2. An annotation file in JSON, JSONL, CSV, or TSV format.

The player infers common field names and converts them into a shared representation. It supports temporal intervals, timestamps, frame indices with FPS, action and step labels, narration, dialogue, `bbox`/`xywh` boxes, and common hand-object relations. If one annotation file contains records for multiple videos, the player first matches the selected video by the basename in `source_media`.

Use the zoomable **Timeline** to see concurrent intervals in separate lanes. Drag the ruler to scrub, or select a bar to jump to that record. The transport offers single-frame and one-second steps, playback speed, and an overlay toggle. Open **Shortcuts** for the keyboard controls.

For machine-draft files, switch among **Actions**, **Timeline**, and **Deferred** in **Records**. Search and status filter pills narrow the list, timeline, and playback overlay together. Evidence frame buttons jump to their recorded timestamps. Switch between **Light Studio** and **Cinema Dark** in the header.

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

The conversion is heuristic. For a custom nested format, see the detected fields in the header status and the original JSON in **Raw Record**. Add a dedicated mapping rule when exact semantics are required.

## Files

- `unified_player.html`: the standalone player.
- `USAGE.md`: supported formats and the input schema.
- `example_annotations.json`: minimal sample annotation file.

