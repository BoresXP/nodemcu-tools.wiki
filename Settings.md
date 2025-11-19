# Settings

[Russian version](https://github.com/BoresXP/nodemcu-tools/wiki/Параметры)

## Scrollback Size

**"nodemcu-tools.terminal.scrollbackSize":**  how many lines of scrollback will terminal (1) have. Min - 10, max - 1000, default - 300.\
See [Terminal](https://github.com/BoresXP/nodemcu-tools/wiki/Main-window#Terminal)

## Command History Size

**"nodemcu-tools.terminal.commandHistorySize":** how many commands will be held in history. You can navigate command history by pressing up and down arrow keys in command input box (2). Min - 0, max - 100, default - 30.\
See [Command Input](https://github.com/BoresXP/nodemcu-tools/wiki/Main-window#Command-Input)

## Snippets

**"nodemcu-tools.snippets":** snippets are buttons at the bottom of main window (3) to run predefined commands on device on press.\
See [Snippets](https://github.com/BoresXP/nodemcu-tools/wiki/Snippets)

## Overwrite Snippets

**"nodemcu-tools.overwriteSnippets":** Controls whether snippets in workspace should overwrite ones in user settings and defaults. Default - _true_.\
See [Snippets](https://github.com/BoresXP/nodemcu-tools/wiki/Snippets)

## Device Filter

**"nodemcu-tools.deviceFilterActive":** Controls whether device filter is active - only known NodeMCU devices (USB vendor-id) will be listed. Default - _true_.

A devices that not is NodeMCU type, for example, Arduino, can be connected to the user's computer via serial port. The extension will not be able to connect to them, so by default only devices with known vendorID will be listed.

Set the **deviceFilterActive** option to _false_ to display _all_ connected devices, even with unknown VendorID.

To add new vendorID to list of known ones, you can open an [issue](https://github.com/BoresXP/nodemcu-tools/issues ) and specify value of the vendorID. VendorID is rendered in tooltip on hover port name.

## Minify Lua

**"nodemcu-tools.minifyLua.enabled":** Controls whether the Lua code should be minified before upload with 'sendLine' and 'sendBlock' commands. Default - _false_.

Set **minifyLua.enabled** option to _true_ to minify Lua code to be sent to device by **sendline** and **sendblock** commands. Lua code will be squeezed to one string by [luamin](https://github.com/mathiasbynens/luamin )

If there is a syntax error in the code fragment being sent, the code will not be sent, and a warning pop-up window will appear with a brief description of the error found.

It is recommended to set this option in workspace settings, this will make it possible to change the parameter without disconnecting with device.

## Minify JSON

**"nodemcu-tools.minifyJSON.enabled":** Controls whether a JSON file should be minified before uploading to the device. Default - _false_.

If there is a syntax error in the JSON file being sent, the file will not be sent, and a warning pop-up window will appear with a brief description of the error found.

This option may be useful if you store the configuration of user programs in a JSON file.

## Connection Delay

**"nodemcu-tools.connectionDelay":** Connection delay between opening the serial device and starting the communication (in milliseconds).

This parameter is intended to fix Reset-on-Connect Issue. See [Fixing Reset-on-Connect Issue](https://github.com/AndiDittrich/NodeMCU-Tool/blob/master/docs/Reset_on_Connect.md)

After opening the serial port, the connection setup procedure will be performed.

Additional auxiliary commands will be sent with an interval equal to connection delay in order to perform an dummy read from the serial port, collecting garbage that some ESPs outputs to the port.

A value between 100...500ms has been approved as best option. In most cases, 100 ms is enough.

## Upload Baud rate

**"nodemcu-tools.uploadBaudrate"** baudrate in bps at which files will be uploaded via the serial port.

The default value of 115200 is equivalent to the absence of the parameter and the extension will not attempt to change the file upload speed.

This option is only applicable for the ESP8266 and for ESP32 with firmware based on esp-idf3, esp-idf4. ESP32 with firmware based on esp-idf5, containing the `console` module, do not support dynamic baud rate change on the serial port.

Moreover, for an ESP with built-in USB-serial-JTAG, or USB-CDC, there is no such thing as a baudrate. Any baudrate set by the host (=your computer) is ignored; the peripheral device will always send and receive data at the maximum speed allowed by the USB connection.

The extension will attempt to set the increased baud rate only for files larger than 5K. For smaller files, the overhead of switching the speed may negate the increased transfer rate.

> ⚠️ Note! the _uploadBaudrate_ setting is common for **all** connected ESPs.

## Flash

**"nodemcu-tools.flash"** is an object, with following properties:

- "chipModel": the ESP model. Required.
- "target": Sets the flash size. This option is required only for esp8266.
- "esptool": command line to run esptool.py (Default is "esptool").
- "firmwareDir": the directory in workspace where the binary files of the firmware are located. (Default is "bin").
- "baud": speed "115200" for ESP8266, "460800" for ESP32XX.
- "legacy": set `true` if version of esptool is < 5.0 (Default is `false`)

See [Flash](https://github.com/BoresXP/nodemcu-tools/wiki/Flash) for more info.
