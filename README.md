# esphome-p4-video

Video playback for [ESPHome](https://esphome.io) on the **ESP32-P4**, shown on an LVGL display.

> Status: early development. Tested on the Elecrow CrowPanel 9" (ESP32-P4).

## Goal

| Source | Status |
|---|---|
| MJPEG file on the SD card | in progress |
| MJPEG stream over HTTP (go2rtc, cameras, 3D printers) | planned |
| AVI / MP4 with sound (via Espressif `esp_player`) | planned |
| P4 camera (MIPI-CSI) | idea |

Pictures are decoded by the hardware JPEG decoder of the ESP32-P4, in a background task.
The main loop only hands the finished picture to LVGL.

## Usage

```yaml
external_components:
  - source: github://ChristophCaina/esphome-p4-video@main
    components: [p4_video]

lvgl:
  top_layer:
    widgets:
      - obj:
          id: video_area          # the video is drawn centered inside this object
          width: 1024
          height: 600
          bg_color: 0x000000
          hidden: true            # p4_video shows it while playing and hides it again
          on_click:
            - p4_video.stop: player

p4_video:
  id: player
  container: video_area
  fps: 15                         # playback speed of the file
  # base_path: /sdcard            # for relative file names
  # max_width: 1024               # largest picture, sets the PSRAM buffers
  # max_height: 600
  # max_frame_size: 262144        # largest single JPEG picture in bytes
  # rgb_order: BGR                # set RGB if red and blue are swapped
  on_start:
    - logger.log: started
  on_end:
    - logger.log: ended
```

Actions and condition:

```yaml
- p4_video.play:
    id: player
    file: file:///sdcard/video/test.mjpeg   # or relative: /video/test.mjpeg
    repeat: false
- p4_video.stop: player
- if:
    condition: p4_video.is_playing
```

The file system must be mounted by another component (for example an SD card component).
`p4_video` only opens the path.

### Preparing a video

MJPEG is a series of JPEG pictures. Convert with ffmpeg, at most the configured size:

```
ffmpeg -i film.mp4 -vf "scale=1024:-2,fps=15" -q:v 5 -an -f mjpeg film.mjpeg
```

Use the same frame rate as `fps:`. Sound is not played yet.

## Requirements

- ESP32-P4 with PSRAM, ESP-IDF framework, ESPHome 2026.12 or newer (CI: 2026.12.2)
- LVGL with 16-bit colour

## License

MIT, see [LICENSE](LICENSE).
