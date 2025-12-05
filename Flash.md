# Flash device and Erase flash

There are `Flash device` and `Erase flash` commands to work with chip using 'esptool'.

To run the `Flash ESP` and `Erase flash` commands, you can use the icons in the lower-left corner of the Status Bar. Or `Ctrl+Shift+P` -> NodeMCU: Flash device or Erase flash

## Options

Before, you need to add the [nodemcu-tools.flash](https://github.com/BoresXP/nodemcu-tools/wiki/Settings#flash) setting to `./vscode/settings.json` file in the workspace.

**"nodemcu-tools.flash"** is an object, with following properties:

- "esptool": command line to run esptool.py (Default is "esptool").
- "firmwareDir": the directory in workspace where the binary files of the firmware are located. (Default is "bin").
- "chipModel": the ESP model. Required.
- "target": Sets the flash size. This option is required only for esp8266.
- "baud": speed "115200" for ESP8266, "460800" for ESP32XX.
- "legacy": set `true` if version of esptool is < 5.0 (Default is `false`)

> In version 5.0 of esptool, all commands / options names have replaced underscores (_) with dashes (-) (e.g., flash_id -> flash-id). Old names will print deprecation warnings\
The `legacy` option can be set to `true` in order to use esptool versions < 5.0.\
If "legacy"=`true`, arguments with underscores will be used on the command line. If "legacy"=`false` (default), then hyphenated arguments will be used on the command line.

- "firmware": file name of an aggregated binary as is produced for example by the cloud build service. This option is relevant only for esp8266 and aggregated binary.

> If you build your firmware with the cloud builder or the Docker image, or any other method that produces a combined binary, then you can specify firmware file name (e.g nodemcu-release-11-modules-2025-12-05-06-25-08-float.bin) and that file will be flashed directly to address 0x00000.

## Files

Copy following files to 'firmwareDir':

- for esp32xx:

| _file_ | _from nodemcu-firmware_ |
| :----------- | :---------------- |
| nodemcu.bin | build/nodemcu.bin |
| bootloader.bin | build/bootloader/bootloader.bin |
| partition-table.bin | build/partition_table/partition-table.bin |
| flasher_args.json | build/flasher_args.json |

The extension gets arguments for flashing ESP32xx from the 'flasher_args' file.json' because they differ for different models of esp32 chips.

- for esp8266:

If you build your firmware with the cloud builder or the Docker image, or any other method that produces a combined binary, then you can use that file (e.g nodemcu-release-11-modules-2025-12-05-06-25-08-float.bin) or rename it.

Otherwise, if you built your own firmware from source code:

| _file_ | _from nodemcu-firmware_ |
| :----- | :----- |
| 0x00000.bin| bin/0x00000.bin |
| 0x10000.bin| bin/0x10000.bin |

## Examples

```json
// example for esp8266
"nodemcu-tools.flash": {
  "esptool": "python.exe -m esptool", // optional. "esptool" is default
  "firmwareDir": "bin", // optional. Directory firmwareDir:"bin" is default.
  "chipModel": "esp8266",
  "target": "flash4m", // this option is required only for esp8266
  "baud": "115200",
  "legacy": true, // optional. Default false
  "firmware": "nodemcu-release-11-modules-2025-12-05-06-25-08-float.bin" // an aggregated binary as is produced for example by the cloud build service
}

// example for esp32xx.
"nodemcu-tools.flash": {
  "esptool": "/home/serg/.espressif/python_env/idf5.3_py3.12_env/bin/esptool.py",
  "chipModel": "esp32s3",
  "baud": "460800"
}

// minimal example. All other values are default.
"nodemcu-tools.flash": {
  "chipModel": "esp32",
  "baud": "460800"
}
```
