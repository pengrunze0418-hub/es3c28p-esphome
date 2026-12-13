# ESP32-S3 Home Assistant Smart Speaker

Turn an ESP32-S3 alarm clock speaker into a fully functional Home Assistant voice satellite using ESPHome.

This project preserves the original clock display and physical buttons while adding local wake word detection, voice interaction, multilingual support, and network audio playback.

## Features

- **Local Wake Word Detection** — On-device wake word detection using ESPHome Micro Wake Word.
- **Home Assistant Voice Assistant** — Voice interaction through Home Assistant Assist.
- **Audio Playback** — ESPHome audio playback with support for additional integrations such as Sendspin. 
- **RGB Status Indicator** — The RGB LED turns solid blue while listening and turns off when the conversation ends.
- **Clock Display** — Retains the original LCD screen for displaying the time.

## Hardware

The code is design for a specific hardware called ES3C28P, this hardware integrated: 
1. ESP32-S3 with PSRAM. 
2. A 2.8' LCD screen. 
3. A Li-ion battery plug. 
4. ES8311 audio dac. 
5. RGB LED. 
6. SD Card reader. (Not Included in the Code) 
7. Capacitive touch screen. (Not Included in the Code) 

Hardware versions may differ. Some version like mine don't have a capacitive touch screen. 

## Prequests

- Home Assistant host with enough computing power. 
- TTS/STT Add-ons/APPs installed on your Home Assistant. 
- ESPHome Add-on/APP installed on your Home Assistant or another computer in the network. 

## Installation

1. Install ESPHome through Home Assistant.
2. Open `alarm-clock.yaml`.
3. Configure your Wi-Fi credentials and other required settings.
4. Check the GPIO assignments again on your hardware.
5. Compile and flash the firmware.

## Display

This project targets the non-touchscreen version of the alarm clock.

The original LCD is retained for clock and time display. It is not used as a touchscreen interface.

## Notes

- Wake word detection runs locally on the ESP32-S3.
- Speech recognition and response generation are handled by Home Assistant.
- Actual TTS/STT depend on your Home Assistant host.
- Install ESPHome AirPlay Bridge on your Home Assistant host to enable AirPlay on this device with delays. My repository link: https://github.com/pengrunze0418-hub/esphome-airplay-bridge
