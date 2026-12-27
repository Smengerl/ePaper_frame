# ePaper Picture Frame

[![3D Printing](https://img.shields.io/badge/3D_printing-STL-green)](#)
[![ESPhome](https://img.shields.io/badge/homeassistant-ESPhome-green)](#)
[![License](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue)](http://creativecommons.org/licenses/by-sa/4.0/)

<img src="./print/photos/example_usage.jpg" alt="ePaper picture frame showing an AI-generated picture"/>

A 3D printed ePaper picture frame that shows a new picture every day, built with ESP32 and ESPHome. Let an AI generate a new image each morning, or show any picture from the web: the frame itself is universal, and it is fully integrated into Home Assistant.

- A robust 3D printed structure fitting into a regular 13x18cm IKEA picture frame (e.g. RÖDALM)
- Can be hung in portrait or landscape mode (the firmware currently renders portrait only)
- Home Assistant integration for flexible usage
- Example code (e.g. AI image generator)
- Power saving due to ESP32 deep sleep support

## Table of Contents
- [Mechanics](#mechanics)
- [Electronics](#electronics)
- [Usage: ESP home integration](#esp-home-integration)
- [Usage: home assistant automation](#home-assistant-automation)
- [Usage: AI generated image](#ai-image-generator-script)
- [Usage: Lorem picsum random picture](#lorem-picsum-picture)
- [Usage: Wallhaven picture of the day](#wallhaven-picture-of-the-day)
- [Acknowledgements](#acknowledgements)
- [Development](#development)
- [License](#license)
- [Authors](#authors)

## Mechanics

A 3D Printed picture frame for ESP32 to be used e.g. with ESPhome for home assistant 

Renderings / Prototype:
| Front                                                | Back                                                 | Isometric |
| ---------------------------------------------------- | ---------------------------------------------------- | --------- |
| <img src="./print/front.png" alt="front"/> | <img src="./print/back.png" alt="back"/>   | <img src="./print/iso.png" alt="iso"/> |
| <img src="./print/photos/front.jpg" alt="front"/>    | <img src="./print/photos/back.jpg" alt="back"/>      | <img src="./print/photos/iso.jpg" alt="iso"/> |


### 3D-Printed Parts

| Filename       | Thumbnail                                                                       | Required |
| -------------- | ------------------------------------------------------------------------------- | -------- |
| frame_lower_clips | <img src="./print/png/frame_lower_clips.png" alt="frame"/>                         | 1 (for frames with lower clips)        |
| frame_higher_clips | <img src="./print/png/frame_higher_clips.png" alt="frame"/>                         | 1 (for frames with higher clips)      |
| display_backplate | <img src="./print/png/display_backplate.png" alt="display_backplate"/> | 1        |
| esp_box           | <img src="./print/png/esp_box.png" alt="esp_box"/>                     | 1        |
| display_cable_box | <img src="./print/png/display_cable_box.png" alt="display_cable_box"/> | 1        |
| short_grid        | <img src="./print/png/short_grid.png" alt="short_grid"/>               | optional, required for wall hanging in portrait mode |
| long_grid         | <img src="./print/png/long_grid.png" alt="long_grid"/>                 | option, required for wall hanging in landscape mode |


> **Note on IKEA picture frames:**  
> IKEA has changed the position of the wire clips on the back of their picture frames in newer batches ([see Issue #1](https://github.com/Smengerl/ePaper_frame/issues/1)).  
> Please check the position of the wire clips on your frame before printing.  
> Depending on the position, you should print either the `frame_lower_clips` **or** `frame_higher_clips` version.
> The difference seems to depend on the production year of the IKEA frame. These are the two variants I have come across; there may be others.

### Print time and material

**Slicer settings:** Bambu Studio, printer Bambu Lab H2D 0.4 mm nozzle, process *0.20mm Standard @BBL H2D* (2 walls, 5 top / 3 bottom layers), textured PEI plate, one part per plate. PETG, 15 % grid infill, supports (tree, auto) for `esp_box` and `display_backplate`.

The STL files are already turned into print orientation: load them as they are (the picture shows each part on the bed). Times and weights are slicer estimates, not measured prints.

**Frame with higher clips**

| Part | On the print bed | Qty | Orientation | Time each | Weight each |
| ---- | ---------------- | --- | ----------- | --------- | ----------- |
| `frame_higher_clips.stl` | <img src="print/png/frame_higher_clips.png" width="200"/> | 1 | as loaded | 1 h 17 min | 39 g |
| `display_backplate.stl` | <img src="print/png/display_backplate.png" width="200"/> | 1 | as loaded, enable supports | 1 h 26 min | 52 g |
| `esp_box.stl` | <img src="print/png/esp_box.png" width="200"/> | 1 | as loaded, enable supports | 30 min | 8.9 g |
| `display_cable_box.stl` | <img src="print/png/display_cable_box.png" width="200"/> | 1 | as loaded | 29 min | 2.7 g |
| **Total** | | | | **3 h 42 min** | **103 g** |

**Frame with lower clips (instead of frame_higher_clips)**

| Part | On the print bed | Qty | Orientation | Time each | Weight each |
| ---- | ---------------- | --- | ----------- | --------- | ----------- |
| `frame_lower_clips.stl` | <img src="print/png/frame_lower_clips.png" width="200"/> | 1 | as loaded | 1 h 14 min | 36 g |

**Optional, for wall hanging**

| Part | On the print bed | Qty | Orientation | Time each | Weight each |
| ---- | ---------------- | --- | ----------- | --------- | ----------- |
| `long_grid.stl` | <img src="print/png/long_grid.png" width="200"/> | 1 | as loaded | 25 min | 2.7 g |
| `short_grid.stl` | <img src="print/png/short_grid.png" width="200"/> | 1 | as loaded | 19 min | 1.5 g |

The four small parts (`esp_box`, `display_cable_box` and the two grids) fit on one plate. This saves about half an hour compared to printing them one by one (slicer estimate).

### Required screws

| Name      | Spec    | Required |
| --------- | ------- | -------- |
| Screw     | M2 6mm  | 4        |
| Screw     | M2 10mm | 14       |
| Cable ties | small  | a few, for the ESP board and the USB cable |

Where the screws go:

| Screws    | Joint |
| --------- | ----- |
| 8 × M2 10mm | `display_backplate` to the frame; 4 of them also pass through the grids if you use them (2 per grid) |
| 2 × M2 10mm | `display_cable_box` to the frame; they also pass through `long_grid` if you use it |
| 4 × M2 10mm | `esp_box` |
| 4 × M2 6mm  | display adapter board on `display_cable_box` |

### Assembly

![assembly](./print/assembly.gif)

The unit goes into the IKEA frame **with the glass and the passe-partout** left in.

#### Cable routing

<img src="./print/photos/back.jpg" alt="back side with cable routing" width="600"/>

1. The flat cable of the display (brown) leaves through the slot between the two arms of `display_cable_box`.
2. Plug it into the adapter board, which is screwed onto `display_cable_box` with the four M2 6mm screws.
3. Run the white extension cable from the adapter board straight across the backplate to the driver board in `esp_box`, printed side facing up. The cable is longer than needed: a rubber band takes up the spare length (a pragmatic fix).
4. Secure the driver board with a cable tie, lead the USB cable through the cable holder and fix it there with a second cable tie.

Note that you can insert the ESP in its mount facing upside down in case you want to access the GPIO pins that would otherwise be on the backside.
The USB-C connector of current driver boards fits through the cable holder.
Also you can mount the ESP box facing the cable holder in the other direction than shown in the assembly video if this allows you for better mounting of the cable in you home.  



## Electronics

### Part list

| Unit price | Quantity | Partname | Thumbnail | Note |
| ---------- | -------- | -------- | --------- | ---- |
| 5-10 USD | 1 | ESP32 Dev Module | <img src="https://www.waveshare.com/w/upload/7/77/E-Paper-ESP32-Driver-Board-01.jpg" alt="esp32" width="300"/> | Easiest way is to use pre-assembled display boards such as [this one](https://www.waveshare.com/wiki/E-Paper_ESP32_Driver_Board) |
| 50 USD | 1 | 7,5" ePaper panel | <img src="https://www.waveshare.com/w/upload/thumb/d/d9/7.5inch-e-paper-hat-b-4.jpg/450px-7.5inch-e-paper-hat-b-4.jpg" alt="ePaper" width="300"/> | There a dozens of different epaper displays available which require different configuration. I used [this one](https://www.waveshare.com/7.5inch-e-Paper-B.htm). Only the panel is mounted in the frame, no HAT board. |
| - | 1 | FFC adapter board | - | Connects the flat cable of the panel to the extension cable, screwed onto `display_cable_box` |
| - | 1 | FFC extension cable | - | Adapter board to driver board |
| - | 1 | USB cable and power supply | - | The board in the photos has Micro-USB; boards with USB-C fit the cable holder as well |

*Please note that this driver board has no PSRAM as most other ESP32 development boards and is therefore limited in terms of use for memory intesive graphic operations (downloading images from the web, decoding images at runtime etc) 

### Schematics

If you use the out-of-the-box solution from waveshare mentioned above, this is a working configuration and pinout for the display:
- Display model `7.50in-bV3` (B/W rendering; panels with the "V3" sticker on the back). Other tested settings are noted in [`device_basics.yaml`](./esphome_src/epaper_display_packages/device_basics.yaml)
- SPI CLK: GPIO13
- SPI MOSI: GPIO14
- CS: GPIO15
- DC: GPIO27
- RESET: GPIO26 (Reset duration 2ms)
- BUSY: GPIO25 (Inverted!)

DIP switches on the driver board:
- Switch 1 (display config): **B** (0.47 Ω, the setting for the 7.5inch e-Paper (B), see [Waveshare's wiki](https://www.waveshare.com/wiki/E-Paper_ESP32_Driver_Board))
- Switch 2 (interface): **ON**

If you use the driver board with its adapter as mentioned above, there is no need for any further wiring: see [Cable routing](#cable-routing).


## Usage

The following examples uses the epaper picture in conjunction with ESP home showing a different picture every day or on certain triggers via home assistant. 

The approach is based on integerating the ePaper frame as a device in ESPhome.
An automation and helper scripts are used in homeassistant to generate suitable images on a certain time interval or other triggers.
In the meanwhile the ESP is set to deep sleep mode to preserve energy.



### ESP home integration

This ESPHome project configures an ePaper display as a smart and energy-efficient solution for displaying dynamic content, such as images fetched from Home Assistant. It leverages deep sleep capabilities to optimize power usage and supports features like manual refresh, automatic updates, and offline fallback modes.

Features
- Dynamic Image Display: Displays images fetched from a given URL (default: from Home Assistant local directory). Supports resizing and rendering PNG images directly on the ePaper display.
- Support for automations: Exposes actions (e.g., reload image, render) that can be used in HA automations. Actions can be used asynchronously (default) and also synchronously via waiting for callback events, see example below   
- Deep Sleep Optimization: Offers deep sleep to reduce power consumption. Can be manually woken up via boot button. Event callback to trigger subsequent automations. 
- Automatic and Manual Refresh: Option for automatic display refresh of the ePaper display at specified intervals as well as full control via manual refresh
- Offline Fallback: Displays a local "offline" image when Wi-Fi or image download fails.
- HA GUI support: Debug and configuration entities are provided in device settings in HA


Source code is under `./esphome_src`

- `/epaper-display.yaml`: main file for ESP home configuration, contains the relevant source code, imports all following packages
- `/epaper_display_packages/device_basics.yaml`: Basic hardware related configuration for ESP and display, no logic
- `/shared_packages/debug_basics.yaml`: Adds debug releated entities (optional), generic - not limited to use in this project
- `/shared_packages/deep_sleep.yaml`: Contains all deep sleep related code (optional), generic - not limited to use in this project
- `/images/offline.png`: Fallback image
- `/secrets.yaml.example`: Template for the credentials the config expects

Before flashing, copy [`esphome_src/secrets.yaml.example`](./esphome_src/secrets.yaml.example) to `[homeassistant]/config/esphome/secrets.yaml` and fill in your own values (`wifi_ssid`, `wifi_password`, `epaper_api_key`, `epaper_ota_pw`, `epaper_fallback_pw`). `secrets.yaml` is git-ignored.

Copy the content of `esphome_src` to `[homeassistant]/config/esphome` and flash the device the usual way, see the ESPHome guide [Getting started with Home Assistant](https://esphome.io/guides/getting_started_hassio/).

### home assistant automation

You can use the ePaper ESP home device in automations in home assistant.

The following automation can serve as an example.
- Once a day at 6:00 it creates a new image and refreshes the ePaper display, then puts the frame back to deep sleep until the next day.
- As the automation is triggered by the frame coming online, waking it up manually via the boot button also triggers a fresh image.
- If image generation or rendering fails for any reason, it retries in an hour instead of leaving the frame stuck awake (draining the battery) or asleep for a full day.
- Every other wake-up (Wi-Fi reconnects outside the window, HA restarts, ...) still gets an explicit sleep command re-arming it until the next window, instead of relying on any device-side default - see the comment on `default:` in the automation below for why this matters.
- Such automation can use different image sources for which you will find some examples further below.

You also need an `input_datetime` helper (Settings → Devices & Services → Helpers → Create Helper → Date and/or time), e.g. named `epaper_last_render`. It is used to render at most once a day even if the frame reconnects to Wi-Fi several times during the morning window.

Source code for these scripts is under `./ha_scripts`

```yaml
alias: Create AI image
description: Create a fresh AI image once a day and put the frame to deep sleep until the next day.
triggers:
  # Primary path: the frame wakes ~06:00 and announces itself over the API.
  - trigger: state
    entity_id: binary_sensor.epaper_display_connection_state
    to: "on"
  - trigger: homeassistant
    event: start
  # Fallback: only matters if the frame was already awake before the time window
  # below opens (then there is no off->on edge on connection_state to trigger on).
  - trigger: time
    at: "06:00:00"
conditions:
  # Without a reachable frame, reload/sleep are pointless. Keep this the ONLY
  # automation-wide condition - see the comment on `default:` below for why
  # the render-window / once-a-day checks must NOT sit here as well.
  - condition: state
    entity_id: binary_sensor.epaper_display_connection_state
    state: "on"
actions:
  - choose:
      - conditions:
          - condition: time
            after: "05:30:00"
            before: "12:00:00"
          # Render at most once a day - guards against reconnect storms re-triggering this.
          - condition: template
            value_template: >-
              {{ state_attr('input_datetime.epaper_last_render', 'timestamp') is none
                 or state_attr('input_datetime.epaper_last_render', 'timestamp') < today_at('00:00') | as_timestamp }}
        sequence:
          # remote_command_line runs the script synchronously and only returns once it
          # exits (bounded by command_timeout below), so output.png is already fully
          # written by the time the next step runs - no extra delay needed here.
          # continue_on_error only guards against a script failure aborting the
          # automation, not against a long runtime - the script's own fallback to a
          # placeholder image (see generate_new_image.sh) is what keeps this fast on
          # AI-API failures.
          - action: remote_command_line.generate_ai_image
            data: {}
            continue_on_error: true
          # Explicitly triggers online_image.update() -> download -> render of the image
          # that was just generated above.
          - action: esphome.epaper_display_epaper_reload_image
            data: {}
            continue_on_error: true
          - wait_for_trigger:
              # IMPORTANT: do not add `attribute: event_type` + `to: render_complete` here.
              # This event entity only ever fires ONE event type (render_complete), so that
              # attribute value never actually *changes* between two triggers - and Home
              # Assistant's state trigger only fires on a real change. Add the filter and
              # this fires once (right after flashing) and then never again, silently
              # breaking the automation from then on. Watching the bare state is enough:
              # it is the event's timestamp, which is guaranteed to change on every render.
              - trigger: state
                entity_id: event.epaper_display_rendering
            continue_on_timeout: true
            timeout:
              minutes: 4
          - if: "{{ wait.completed }}"
            then:
              - action: input_datetime.set_datetime
                target:
                  entity_id: input_datetime.epaper_last_render
                data:
                  datetime: "{{ now() }}"
          - action: esphome.epaper_display_sleep_until
            data:
              # Absolute Unix epoch (UTC). HA does the timezone/DST math, the device only
              # computes target - now. Success -> sleep until 06:00 tomorrow. Timeout above
              # -> sleep only 1h so the frame retries soon instead of getting stuck.
              target: >-
                {% set base = today_at('06:00') if today_at('06:00') > now() else today_at('06:00') + timedelta(days=1) %}
                {{ (base if wait.completed else now() + timedelta(hours=1)) | as_timestamp | int }}
    default:
      # IMPORTANT: this branch is not optional. The frame wakes up (and this
      # automation fires) far more often than once a day - Wi-Fi reconnects,
      # manual boot-button presses, HA restarts. Every one of those wake-ups
      # must get an explicit sleep_until, even the ones where nothing above
      # runs because it's outside the window or already rendered today.
      #
      # If the window / once-a-day checks instead sit as automation-wide
      # `conditions:` (so the whole automation, sleep_until included, only
      # runs when they pass), the frame stops getting any sleep command at
      # all for the rest of the day once it has rendered. It then falls back
      # to ESPHome's own run_duration safety net and whatever sleep_duration
      # is compiled into the firmware - typically far shorter than a day - so
      # it keeps waking up roughly hourly around the clock instead of
      # sleeping until the next window. Always re-arm sleep_until here.
      - action: esphome.epaper_display_sleep_until
        data:
          target: >-
            {% set base = today_at('06:00') if today_at('06:00') > now() else today_at('06:00') + timedelta(days=1) %}
            {{ base | as_timestamp | int }}
mode: single
```

### Example Scripts

#### Notes on usage

- Make sure to have the scripts set to executable via chmod
- Adapt the parameters in the script as needed
- The scripts load their settings from `/config/esphome/epaper_display_packages/`: copy `ha_scripts/standard_config.sh` there. `generate_new_image.sh` also needs a file `hugging_face_bearer_token.sh` in the same folder, containing `BEARER_TOKEN=<your Hugging Face token>`
- Make the scripts usable as actions in HA automations via commandline, shell or remotecommandline addons. Note that HA command line commands must not take longer than 60s while the free tier of hugging face AI models might take longer to provide a result. You might want to use the remotecommandline addon (https://github.com/koying/ha-remote-command-line.git) instead, which allows to set a custom timeout - it runs the script synchronously and blocks the calling automation until it exits, so the timeout you configure is a hard ceiling on how long that automation (and therefore your device's wake time) can stall. `generate_new_image.sh`'s own primary API call is capped at 60s (`curl --max-time`), with a 90s-capped Picsum fallback on failure, so a `command_timeout` around 180s (60s + 90s + a buffer for ffmpeg/backup) covers the worst case without leaving it open-ended.
- Double check if your HA has ffmpeg installed. For this, you need to execute the command in the HA docker container, use `docker container exec homeassistant ls /usr/bin | less. Note that you need to disable protection mode in terminal to run this command. Also you might want to configure ffmpeg for homeassistant as well by adding a configuration entry in your configuration.yaml. See ffmpeg integration description.


#### AI image generator script

`ha_scripts/generate_new_image.sh`: Image Generation from Hugging Face API

This script uses a text-to-image AI to create an image for a given prompt to display this on the ePaper displays. 
It integrates with the Hugging Face Inference API to generate images based on a specified prompt, processes the resulting image, and organizes backups for future use.
- Sends a prompt to the Hugging Face model API to generate an image to display on the epaper screen a high-resolution .jpg image of the specified dimensions.
- Converts the generated .jpg image to a .png format using ffmpeg.
- Automatically creates a timestamped backup of the processed image in a designated backup directory.
- Captures detailed curl logs to trace the API call for debugging purposes
- Falls back automatically to a random grayscale photo from Lorem Picsum (see below) if the AI call fails for any reason, so the frame still gets a fresh image for the day.

> **⚠️ Update November 2026 — Hugging Face free tier is effectively gone:**
> The script's calls to the `hf-inference` provider (`https://router.huggingface.co/hf-inference/models/...`) have started failing in production with:
> `Error: Purchase pre-paid credits to continue using Inference Providers. Alternatively, subscribe to PRO to get monthly included credits.`
> The included free credit (officially under $0.10/month per HF's own pricing page) is no longer enough to run this script on a recurring schedule — expect it to silently fall back to the Lorem Picsum image below once that's used up. If you want reliable AI image generation you currently need a paid HF plan, or to point the script at a different provider with a usable free tier yourself (e.g. Cloudflare Workers AI had a free daily Neuron allowance covering SDXL/FLUX.1-schnell as of late 2026 — not integrated here).
>
> Earlier note, kept for reference: the script previously used `black-forest-labs/FLUX.1-schnell`, which was deprecated on `hf-inference` in August 2026. It now requests `stabilityai/stable-diffusion-3-medium-diffusers`, which is a *gated* model — you must accept its license at https://huggingface.co/stabilityai/stable-diffusion-3-medium-diffusers with the account matching your bearer token, or the API returns a 403 on top of the credits issue above.


#### Lorem Picsum picture

`ha_scripts/get_lorem_picsum_potd.sh`: Get random picture from Lorem Picsum API

This script automates the process of downloading a random grayscale image from Lorem Picsum, converting it to PNG format, and backing up both the original and processed images.

- Random Image Download: Fetches a grayscale image with specified dimensions (WIDTH x HEIGHT) from Lorem Picsum. Saves the image as a .jpg file.
- Image Processing: Converts the .jpg image to .png format using ffmpeg.
- Backup Management: Creates a timestamped backup of both the original .jpg and processed .png images.


#### Wallhaven picture of the day

`ha_scripts/get_wallhaven_potd.sh`: Get picture of the day from wallhaven API

This script fetches a random image from the Wallhaven API, processes it to meet the specified dimensions and transforms it to a black-and-white images suitable for ePaper displays.

- Image Fetching: Connects to the Wallhaven API to retrieve a random image URL. Downloads the selected image to a temporary .jpg file.
- Image Processing: Dynamically calculates cropping dimensions to preserve the largest possible portion of the image while maintaining the target aspect ratio. Converts the cropped image to .png format using ffmpeg.
- Backup Management: Automatically creates a timestamped backup of both the original and processed images.


## Acknowledgements
- home assistant 
- ESP home
- hugging face




## Development

Contributions are welcome.  
See `CONTRIBUTING.md` for details and follow the `CODE_OF_CONDUCT.md` when contributing.

All .stl, .png, and assembly pictures are automatically exported via my Fusion add-in, see [here](https://github.com/smengerl/fusion-exporter)

## License

This project is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0) — see `LICENSE.txt` for details or visit http://creativecommons.org/licenses/by-sa/4.0/

## Authors

- Simon Gerlach <https://github.com/Smenger>

---

If something in this README is missing or unclear, please open an issue in the repository so the instructions can be improved.
