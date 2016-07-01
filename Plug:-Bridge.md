The **Bridge** plug is responsible for cord's main function: Relaying messages between channels, usually from different sockets. After a bridge is set up, messages to one channel are mirrored to all other bridged channels. This includes messages sent by cord itself.

### `config.json` Configuration

```js
"Bridge": {
  "enabled": true,
  "debug": false,
  
  "ignore": [ ],
  "bridges": {
    "<bridge-name>": {
      "enabled": true,
      "channels": [ ],
      "ignore": [ ]
    },
    // ...
  }
}
```

- `<bridge-name>`: Name of the bridge. Currently not used anywhere.
- `enabled`: Optional (default: true). If false, disables the bridge.
- `channels`: Channels to bridge. For example `[ "irc:#channel", "discord:#general" ]`.
- `ignore`: Optional. Users to ignore. For example `[ "irc:Inumuta" ]`.