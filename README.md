# People Flow Detection

This project tracks people across video frames using YOLOv8 and ByteTrack, counts movement across two reference lines, and generates a heatmap of movement intensity.

## Method
- Object detection is done with YOLOv8 (`person` class).
- Object tracking uses ByteTrack (`persist=True`) so each detected person keeps a track ID across frames.
- Movement positions are accumulated and plotted as a heatmap from green (low activity) to red (high activity).

## Line Coordinates
- Upper line (IN): `[(10, 400), (1910, 400)]`
- Lower line (OUT): `[(10, 660), (1910, 660)]`

## Counting Logic
- **IN:** Counted once per track ID when moving downward across the upper line (`prev_y < upper_y <= curr_y`).
- **OUT:** Counted once per track ID when moving upward across the lower line (`prev_y > lower_y >= curr_y`).


Output video
https://drive.google.com/file/d/1RgeQMWEMPpqL-vgY6QK_-nIpLVpY5_wS/view?usp=sharing
