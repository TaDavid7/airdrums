# Airdrums Learning Roadmap

Language: **C** with **ESP-IDF v5.5** (FreeRTOS underneath) on the Adafruit QT Py ESP32-S3 + LSM6DSOX IMU.

**FreeRTOS** is the small real-time OS under ESP-IDF. It runs multiple "tasks" at once (e.g. one reads the sensor, another sends MIDI) with precise timing.

## 1. Setup with ESP-IDF 
- [ESP-IDF Get Started (ESP32-S3)](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32s3/get-started/index.html)
- [Adafruit QT Py ESP32-S3 guide](https://learn.adafruit.com/adafruit-qt-py-esp32-s3) (pinouts)

## 2. C refresher
- [Beej's Guide to C](https://beej.us/guide/bgc/): pointers, structs, bit operations (`&`, `|`, `<<`)

## 3. I2C basics + WHO_AM_I
- [I2C primer (Analog Devices)](https://www.analog.com/en/resources/technical-articles/i2c-primer-what-is-i2c-part-1.html)
- [ESP-IDF I2C driver docs](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32s3/api-reference/peripherals/i2c.html)
- [LSM6DSOX datasheet](https://www.st.com/resource/en/datasheet/lsm6dsox.pdf): register map section
- Checkpoint: read register `0x0F` at address `0x6A` (SDA=GPIO41, SCL=GPIO40) and get `0x6C`

## 4. FreeRTOS tasks and timing
- [ESP-IDF FreeRTOS overview](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32s3/api-reference/system/freertos.html)
- DigiKey "Introduction to RTOS" video series (search YouTube: `DigiKey Introduction to RTOS`)

## 5. Read motion (accel + gyro)
- LSM6DSOX datasheet: `CTRL1_XL`, `CTRL2_G`, and the output registers
- [Adafruit LSM6DSOX guide](https://learn.adafruit.com/lsm6dsox-and-ism330dhc-6-dof-imu)

## 6. Hit detection (threshold, debounce, filtering)
- [Complementary filter explained](https://www.pieter-jan.com/node/11)
- Search: "peak detection threshold hysteresis"

## 7. USB MIDI
- [ESP-IDF USB device docs](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32s3/api-reference/peripherals/usb_device.html)
- [TinyUSB MIDI example](https://github.com/hathach/tinyusb/tree/master/examples/device/midi_test)
- [MIDI message summary](https://midi.org/summary-of-midi-1-0-messages)

## 8. Latency test + README
- Phone slow-mo + [Audacity](https://www.audacityteam.org/) to measure tap-to-sound gap (~50 hits, report median and worst case)
- [Make a README](https://www.makeareadme.com/)

## Using AI while learning
- Paste a datasheet section: "explain this register and which bits I need."
- Write code first, then ask for a review and explanation, not a rewrite.
- On errors, ask what the error means, not for the fix.
- OK to have AI write boilerplate: CMake, USB descriptors, README drafts.
- After each milestone, ask it to quiz you with interview questions.
