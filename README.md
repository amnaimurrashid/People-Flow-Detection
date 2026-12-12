# People-Flow-Detection
People Flow Detection using YOLO, ByteTrack and Heatmap Visualization
## Detection & Tracking Method
- **Detection:** Uses **YOLOv8** (`person` class) to detect individuals in each video frame.
- **Tracking:** Uses **ByteTrack** with persistent track IDs (`persist=True`) to track each person across frames and compare their vertical (`y`) position across frames.
- **Heatmap Visualization:** Accumulates movement positions and maps intensity from **Green** (low flow) to **Red** (high flow).

## Line Coordinates
- **Upper Line (IN):** `[(10, 400), (1910, 400)]` (scaled to the video resolution)
- **Lower Line (OUT):** `[(10, 660), (1910, 660)]` (scaled to the video resolution)

## IN / OUT Counting Logic
- **IN:** Counted when a tracked person moves **downward** across the **Upper Line** (`prev_y < upper_y <= curr_y`), counted once per ID.
- **OUT:** Counted when a tracked person moves **upward** across the **Lower Line** (`prev_y > lower_y >= curr_y`), counted once per ID.

## Deliverables
- `Module_16_Assignment.ipynb`
- Compressed output video (`< 10 MB`)
- Final heatmap image (`Green` to `Red`)
- `README.md`
