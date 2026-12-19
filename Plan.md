Airdrums plan
Turn stick with mention sensor into USB drum controller
Swing, stop sharply, and computer plays drum sound

Once finished should show register-level sensor code, rea;time hit detection, hit to sound latency

Using C, ESP-IDF. ESP-IDF is Espressif's official framework for the ESP32. Runs on FreeRTOS, an OS used in industry. 

Each part
- Adafruit QT Py ESP32-S3
- Adafruit LSM6DSOX (STEMMA QT)
- JST SH 4-pin cable
- USB-C cable

ESP32 is the mirocontroller. Runs C code and is USB device. LSM6DSOX is a 6-axis IMU (accelerometer/linear motion) and gyroscope(rotation). The 4-pin cable connects IMU to LSM6DSOX. USB-C for power

Milestonesssss
1. Setup with ESP-IDF. If COM port disappears, hold boot, tap Rst, release boot, then flash
2. Learn I2C basics, ESP-IDF I2C master driver. Write imu_read_reg, imu_write_reg. Learn address, WHO_AM_I register basics.
3. Turn on sensor and read motion. 
4. Sample at steady rate and log swings
5. Hit detection
6. USB MIDI, send MIDI once detect hit
7. Measure latency

