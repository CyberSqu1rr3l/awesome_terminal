# arduino-cli

```
sudo snap install arduino-cli
```

- view connected boards: `/snap/arduino-cli/19/usr/bin/arduino-cli board list`
- compile: `/snap/arduino-cli/19/usr/bin/arduino-cli compile -b arduino:avr:uno <path_to_sketch>`
- upload: `/snap/arduino-cli/19/usr/bin/arduino-cli upload -p /dev/ttyACM0`
- install library: `/snap/arduino-cli/19/usr/bin/arduino-cli lib install LiquidCrystal`
