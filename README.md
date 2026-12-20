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

## License

MIT, see [LICENSE](LICENSE).
