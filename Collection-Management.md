# Media Collection Management

Media collections are managed primarily via the DRES CLI. Admin users can also browse collections in the web UI.

## Getting Started

### Step 1 — Create the collection

```
DRES> collection create -n NAME -d DESCRIPTION -p PATH
```

| Argument | Description |
|----------|-------------|
| `NAME` | Human-readable name for the collection. Must be unique system-wide. |
| `DESCRIPTION` | Optional description of the collection. |
| `PATH` | Path to the root folder containing the media files. |

### Step 2 — Scan and import media items

```
DRES> collection scan -c NAME -vt mp4 -it jpg
```

This scans the collection's root folder for matching files:
- `-vt` specifies video file extensions (e.g. `mp4`)
- `-it` specifies image file extensions (e.g. `jpg`, `png`)

Both flags can be used together for mixed collections.

### Step 3 — Import video segments (videos only)

The submission system expects segment information for video items. Import segments from a CSV file:

```
DRES> collection importSegments -c NAME -f FILE
```

`FILE` is the path to a CSV file with the following format:

```csv
video,name,start,end
```

| Column | Description |
|--------|-------------|
| `video` | Filename of the video item as found during the scan |
| `name` | Name for this segment |
| `start` | Frame number at the beginning of the segment (0-based) |
| `end` | Frame number at the end of the segment (0-based) |

This step is not required for image-only collections.
