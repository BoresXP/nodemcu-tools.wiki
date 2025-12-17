# Commands

[Russian version](https://github.com/BoresXP/nodemcu-tools/wiki/Команды)

ALT commands are available by pressing ALT key when opening menu. On some versions of Linux, you need to use SHIFT key instead of ALT.

## Explorer context menu

> ⚠️ Note! The user's program should not be executed on ESP when file is being uploaded. Since print() from the program to the console may interfere.

- **Upload File(s) to device:** upload selected file (or multiple files) on device. If you have more than one device connected you will be presented with QuickPick UI to select device to upload file to.\
It is also possible to upload multiple selected files to the device at once. To do this, you need to select multiple files or/and directories.\
Any files and directories can be included in the selection, including files located in subdirectories, will be uploaded to the device.\
It is necessary to make sure that after selecting  of files and directories, the cursor at the time of pressing the right mouse button is on the file, and not on the directory. Otherwise, the _Upload File(s) to device_ command will be inactive in the context menu.

- [ALT] **Upload to device...** upload selected file on device (see above) but lets you change name under which file will be saved.

- **Upload Folder to device** upload all files under folder on device. “Folder_name/” will be prepended to the file_names uploaded to the device.

>Strictly speaking, there is no concept of a "folder" in the spiffs file system. There is only a file name, with a maximum length of 32 bytes.
>That is, 'foldername/filename.ext' is the file name, not the file structure. What we see in the explorer tree is just an imitation.

for example:

| Folder on Host | ESP file name |
| :--- | :--- |
| 📂 http<br>!── 📜 main.css | http/main.css |

- [ALT] **Upload files under folder to device** upload all files under folder on device without adding path to the file names.

- **Upload to device and set as LFS:** upload selected file on device (see above) and reloads LFS with it.

- [ALT] **Upload to device and set as LFS...** upload selected file on device with LFS refresh (see above) but lets you change name under which file will be saved.

- **Upload to device and compile:** upload file to device (see above), compile it and remove source.

- [ALT] **Run on device:** upload selected file to device, execute it with dofile command and immediately delete it from device. Usefull for executing long configuration scripts (for example, to reconfigure LFS and SSPIF sizes).

- **Upload File as 'folder/file.ext'** the selected file will be written as 'upper_folder_name/file_name.ext' to ESP. Only one nesting level is allowed.

> ⚠️ Note! To execute the following commands, a cross-compiler _luac.cross_ is required.\
> See [Cross compiling](https://github.com/BoresXP/nodemcu-tools/wiki/Cross-compiling)

- **Compile and upload to device:** compile Lua file on the host machine and upload _.lc_ to device.\
Compiled file is placed in the folder defined in 'OutDir' parameter. (see [Cross compiling](https://github.com/BoresXP/nodemcu-tools/wiki/Cross-compiling)). If the compilation was successful, the _.lc_ file will be uploaded to the device.

- [ALT] **Compile:** compile Lua file on the host machine without uploading it to device. (see above)

## Device context menu

- **Connect:** connect to this device. This will also open main window for this device.

- **Disconnect:** disconnect from device. This will also close main window for device. By the way, closing main window will disconnect device too.

## File on device context menu

- **Compile**: compile selected file on device and remove source. On _.lua_ files only.

- **Delete:** delete selected file on device. No recovery possible.

- **Download:** download file from device to host machine. File will be saved in the root of workspace.

> ⚠️ Note! The user's program should not be executed on ESP when file is being downloaded. Since print() from the program to the console may interfere.

- [ALT] **Download as...:** download file to host machine (see above) but lets you change name under which file will be saved.

- **Run:** run _.lua_ or _.lc_ file on device. It just executes `dofile` command which you will see in terminal. Also, the file can be runned on device by pressing on popup ▷ icon.

- **Delete folder** delete all files under "folder". Since the "folder" is part of file_name it will also be deleted.

- **Rename** command renames a file on device.

## Active editor window

These commands are active only when the connection to the device is established and the focus is on the editor window with the _.lua_ file open. The command can be executed either by clicking on the icon in the upper right corner of the active editor window, or from the context menu that drops down by pressing the right mouse button. Also, hotkeys can be assigned to these commands.

- **Send line:** Send current line to device. String length must not exceed 254 bytes.

- **Send block:** Send selected code snippet from editor window to device. The fragment size can exceed 254 bytes.

## Custom Tasks

> ⚠️ Note! To execute the following commands, a cross-compiler _luac.cross_ is required.\
> See [Cross compiling](https://github.com/BoresXP/nodemcu-tools/wiki/Cross-compiling)

You can build an LFS image on host machine and upload it on device. Pressing `Ctrl+Shift+B` or running **Run Build Task** from the global **Terminal** menu show the picker with **NodeMCU** item.

**NodeMCU** item includes following commands:

- **NodeMCU: Build LFS on host machine:** builds _lfs.img_ on host machine without uploading it on device. The _lfs.img_ will be placed in folder, defined in 'OutDir' parameter.

- **NodeMCU: Builds LFS and upload to device via serial port:** builds _lfs.img_ on host machine and upload it on device with reloading LFS.

## Service commands

- **NodeMCU: Convert the selected block into a snippet** this command helps the user to create a [snippet](https://github.com/BoresXP/nodemcu-tools/wiki/Snippets) to insert it into the`settings.json`.

The maximum snippet length is 254 characters. When creating large snippets, compression of the source code is required to meet the specified size.

To execute the command select a code chunk, then press `Ctrl+Shift+P -> NodeMCU: Convert the selected block into a snippet`

- **NodeMCU: Flash device** see [Flash](https://github.com/BoresXP/nodemcu-tools/wiki/Flash)

- **NodeMCU: Erase flash**  see [Flash](https://github.com/BoresXP/nodemcu-tools/wiki/Flash)
