# Snippets

[Russian version](https://github.com/BoresXP/nodemcu-tools/wiki/Сниппеты)

English version (in progress)

Buttons to run predefined commands on press. You can customize predefined commands in [Settings](https://github.com/BoresXP/nodemcu-tools/wiki/Settings/#Snippets). Extension comes with some predefined snippets. You can see command text in tooltip by holding the cursor over the button for 2 seconds.

The **nodemcu-tools.snippets** is an object, each of the properties of which is a single snippet in the format:

`"Text rendered on button": "command"`

For example:

```json
"nodemcu-tools.snippets": {
   "Restart": "node.restart()",
   "workspace snippet": "print'workspace snippet'"
}
```

The length of the command is limited to 254 characters.

There are three levels of snippets: _Default -> User -> Workspace_

- _Default_ snippets (Restart, Heap, and Globals) are defined in 'package.json' and can not be redefined.
- _User_ snippets are defined by user in VSCode User settings
- _Workspace_ snippets are defined by user in VSCode Workspace settings

It's recommended to set the [Overwrite Snippets](https://github.com/BoresXP/nodemcu-tools/wiki/Settings#overwrite-snippets) setting to `false` to merge _Workspace_ settings with _Default_ and _User_ ones.

Here are some real snippets. Remove comments before using.

Note the double backslash before the line feed characters `\n`. For `\t` you will also need to prefix it with `\`.

```json
// User settins: settings.json
   "nodemcu-tools.snippets": {
     // Get LFS state
     "LFS state": "local s,p={},node.LFS.config;for _,k in ipairs{'lfs_base','lfs_mapped','lfs_size','lfs_used'}do s[#s+1]='%s = 0x%06x'%{k,p[k]}end;print('> LFS config:\\n{ %s }\\n> LFS list:'%table.concat(s,', '))for k,v in pairs(node.LFS.list())do print(k,v)end"
   }

// Workspace settings: settings.json
   "nodemcu-tools.snippets": {
     // Get ESP8266 WiFi state
    "WiFi state": "print('ip: %s\\tmask: %s\\tgw: %s'%{wifi.sta.getip()}..'\\thostname: %s'%wifi.sta.gethostname())"
   }
```

There is a convinient [command](https://github.com/BoresXP/nodemcu-tools/wiki/Commands#Service-commands) to create snippet from a code chunk.
