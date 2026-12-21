# esphome-p4-video

Video playback for [ESPHome](https://esphome.io) on the **ESP32-P4**, shown on an LVGL display.

> Status: early development. Tested on the Elecrow CrowPanel 9" (ESP32-P4).

## Goal

| Source | Status |
|---|---|
| MJPEG file on the SD card | works (pause, frame rate, timing log) |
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
  pages:
    - id: page_video
      widgets:
        - obj:
            id: video_area        # the video is drawn centered inside this object
            x: 160
            y: 100
            width: 704
            height: 396
            bg_color: 0x000000
            on_click:
              - p4_video.stop: player

p4_video:
  id: player
  container: video_area
  fps: 24                         # playback speed of the file
  # base_path: /sdcard            # for relative file names
  max_width: 704                  # largest picture, sets the PSRAM buffers (default 1024)
  max_height: 396                 # (default 600)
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

The container stays as you place it; `p4_video` only adds a picture inside it and hides that picture again
when the video ends. Put the container on its own page or inside your layout, and show that page from `on_start`
if you like.

More from a lambda:

```yaml
- lambda: |-
    id(player).toggle_pause();               // also pause() and resume()
    ESP_LOGI("video", "%s, paused: %d, %.1f fps", id(player).get_file(),
             id(player).is_paused(), id(player).get_fps());
```

At the end of a video the log shows the frame rate and the time per frame for reading, decoding and showing.
That tells you whether the card or the decoder limits the speed.

The file system must be mounted by another component (for example an SD card component).
`p4_video` only opens the path.

### Preparing a video

MJPEG is a series of JPEG pictures. Convert with ffmpeg, at most the configured size:

```
ffmpeg -i film.mp4 -vf "scale=704:396:force_original_aspect_ratio=decrease,pad=704:396:(ow-iw)/2:(oh-ih)/2,fps=24" -q:v 5 -an -f mjpeg film.mjpeg
```

Use the same frame rate as `fps:`. Sound is not played yet.

Measured on the Elecrow CrowPanel 9" (SD card in 1-bit mode at 10 MHz):

| Picture | Frame rate | Read per frame | Decode per frame |
|---|---|---|---|
| 704 × 396 | 24 fps | 25 ms | 4 ms |
| 640 × 360 | 24 fps | 22 ms | — |
| 1024 × 600 | 16 fps | 46 ms | 7 ms |

Reading from the card limits the speed, not the decoder. A card with 4 data lines should do more.

## Requirements

- ESP32-P4 with PSRAM, ESP-IDF framework, ESPHome 2026.12 or newer (CI: 2026.12.2)
- LVGL with 16-bit colour

## License

MIT, see [LICENSE](LICENSE).
