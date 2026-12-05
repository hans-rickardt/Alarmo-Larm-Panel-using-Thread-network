# I have large Homeassistant configuration.

Have installed IKEA Smart Home products that supports Thread/Matter protocoll.

The Door/Window sensor, Water Leakage sensor , Motion sensor and smart powerplugs have hight quality and low price.

Therefor I connected to homassistent Nabu Casa ZBT-2 configured for Thread and configured all devices via Matter ( magic ). 

On to of this i installed Alarmo in Homeassistent.
I was able to find any standalone AlarmPanel the support Thread, therfore I decided to build one my self.

With cut & paste from https://esphome.io I ended up with this files/larmpanel.yaml


The `larmpanel.yaml` file, this is an **ESPHome configuration** for a custom device called "Larmpanel" built using an **ESP32-H2** microcontroller.

The primary functions of this device is to be:

### 1. NFC/RFID Tag Reading & Management
The file defines a significant amount of logic for interacting with NFC/RFID tags using a **PN532** board via I2C:
*   **Tag Recognition:** It identifies different types of tags, including:
    *   **Home Assistant tags** (parsing specific URLs).
    *   **Music tags** (Spotify, Apple Music, Sonos, Music Assistant, etc.).
    *   **Generic UIDs** for fallback.
*   **Tag Writing:** It includes buttons and actions to:
    *   **Write Tag Random:** Generates and writes a random Home Assistant tag URL.
    *   **Write Music Tag:** Writes a custom music URL and information to a tag.
    *   **Clean Tag:** Clears existing data from a tag.
    *   **Cancel Writing:** Aborts a write operation.
*   **Home Assistant Integration:** When a tag is scanned, it sends events to Home Assistant (`esphome.music_tag` or `esphome.tag_scanned`) with the source, URL, and information.

### 2. Visual and Audio Feedback
The device uses several components to provide user feedback:
*   **LED Strip:** It controls a WS2812 LED strip (4 LEDs) which is partitioned into 4 segments (`p1` to `p4`). These segments are used to visually indicate different states (e.g., a specific color for music, red for writing).
*   **Buzzer:** It uses a buzzer (via `ledc` on GPIO00) to play **RTTTL** melodies (beeps) to confirm actions like tag success, tag failure, or "writing" status.
*   **Status LED:** A dedicated LED (via `esp32_rmt_led_strip`) provides various effects, including a "fireworks" effect and a flashing status when connected to the API.

### 3. Input Handling
*   **Matrix Keypad:** It includes a `matrix_keypad` component to handle physical button presses, specifically looking for `*` and `#` keys.
*   **PIN Code:** There is a `key_collector` to capture entered PIN codes.

### 4. Connectivity and Remote Control
*   **OpenThread:** It is configured for OpenThread networking.
*   **API & OTA:** It exposes an API for remote control (encryption is enabled) and supports Over-The-Air (OTA) updates.
*   **Template Switches:** It provides several "Template Switches" to toggle features like "Buzzer Enabled" and "LED Enabled" from a dashboard (like Home Assistant).

### Summary of Operation
Essentially, this device acts as a **smart NFC tag reader and writer**. A user can tap different tags on it to trigger music playback, trigger Home Assistant automations, or write new tag data to physical NFC cards, with the device providing immediate audio and visual feedback for each interaction.


Components:
ESP32-H2-Zero-M
https://www.electrokit.com/utvecklingskort-esp32-h2-mini-4mb-ble/zigbee/thread-with-headers

AB104F-Arrow 
https://www.electrokit.com/knappsats-12-knappar-3x4-matris-metall

NFC RFID V3  PN532 via I2C

LED Strip: with 4 WS2812 

![App Screenshot](image/IMG_6602.jpeg)
![App Screenshot](image/IMG_6706.jpeg)

FreeCad and .stl files are avalible in cad/  

### Homeassistant automations example [files](files)

From LarmPanel activate Away with '*' Key [file](files/AlarmO_Away.yaml)	
    
From LarmPanel activate Home with '#' Key [file](files/AlarmO_Home_on.yaml)

Handeling of TAG's have hardcoded in Key-values [file](files/AlarmO_Tag_Scanner_Handler.yaml)



