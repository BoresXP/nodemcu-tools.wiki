# Cross compiling

[Russian version](https://github.com/BoresXP/nodemcu-tools/wiki/Кросс-компиляция)

## English version (in progress)

In short.

To cross-compile on the host and upload the lfs.img file to the device, the user must create a configuration file ".nodemcutools" in the root folder of the workspace.

Parameters in _.nodemcutools_ are:

- **"compilerExecutable"**: Mandatory. Specifies the path to luac.cross executable. (e.g. \*\"/opt/lua/esp8266/5.3/luac.cross\"\* or \*\"C:\\Temp\\luac.cross.exe\"\*)

Some versions of luac.cross.exe for Windows you can find in [github repo](https://github.com/serg3295/luac-cross.git)

- **"include"**: Mandatory. Specifies an array of filenames or patterns to include in the LFS image. (e.g. ./lfs/*.lua)
- **"outDir"**: Optional. Specifies an output folder for all emitted files. Default is **./out**
- **"outFile"**: Optional. Specifies an output LFS image file name. Default is **lfs.img**
- **"resourceDir"**: Optional. Specifies the folder containing the files to be included in resource.lua. (e.g. ./resource). The files under the folder will be collected in "resource.lua" recursively.
"resource.lua" will be emitted in _outDir_ folder and included in LFS image automatically. Folder's name under _resourceDir_ will be prepended to file name.

### ResourceDir

This option is relevant to [File LFS module](https://nodemcu.readthedocs.io/en/release/lua-modules/file_lfs/).

An example. If resource folder structure is as follows:

```bash
📂 resource/
    ├── 📂 http/
    │    ├── 📜 index.html
    │    └── 📜 favicon.ico
    └── 📂 css/
         ├── 📜 main.css
```

File names in 'resource.lua' will are:

- http/index.html
- http/favicon.ico
- css/main.css

Although the program does not limit the nesting level of folders with resources, it is recommended to avoid too deep a nesting level.

### Examples of _.nodemcutools_

```js
// For Linux
{
  "compilerExecutable": "/opt/lua/esp8266/5.3/luac.cross",
  "include": [
    "lfs/*.lua",
    "/home/serg/Projects/lua/lib8266/ntp/ntp.lua"
  ],
  "outDir": "./tmp",
  "outFile": "luac.out",
  "resourceDir": "./resource"
}

// For Windows
{
  "compilerExecutable": "c:\\temp\\luac.cross.exe",
  "include": [
    "f.lua"
  ]
}
```

Minimal configuration file.

```js
{
   "compilerExecutable": "/opt/lua/esp8266/5.3/luac.cross",
     "include": [
    "<folder's name>/*.lua"
    ]
}
// or
{
   "compilerExecutable": "c:\\temp\\luac.cross.exe"
     "include": [
    "<folder's name>\\*.lua"
    ]
}
```
