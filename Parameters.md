# Parameters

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

connection-delay N which waits N milliseconds after establishing the connection and sends additional requests in order to
- perform an dummy read from the serial port, collecting garbage that some ESPs outputs to the port, or
- trigger the auto-baudrate detection for ESP firmware that supports it.


The connection delay is applied 3 times, between each step. A value between 100...500ms has been approved as best option.
