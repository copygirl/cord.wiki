The **Logging** plug is in charge of logging things to the console.

### `config.json` Configuration

```js
"Logging": {
  "enabled": true,
  "debug": false,
  
  "format": {
    "general": "($time) ($source|$level)",
    "message": "($time) [$source|$target]"
  },
  "names": { }
}
```

- `format`: Optional.
- `general`: Formatted text preceding general messages (info/warning/error/debug).
- `message`: Formatted text preceding channel messages.
- `names`: Optional. Sockets' display names to use in place of their IDs for logging. For example, for two sockets `irc` and `discord`, this will log messages nicely due to both strings having the same length: `{ "irc": "= IRC =", "discord": "Discord" }`.