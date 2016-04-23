## Discord Socket

The **Discord** socket is used to manage a connection with the Discord server and API. Currently, we're using [discord.js](https://github.com/hydrabolt/discord.js) to power this socket, though as we're building a wrapper around it anyway, it might be a bit high-level for our purposes.

- Incoming messages starting and ending with an underscore (`_`) are turned into `Socket.Action` messages.
- Discord mentions (both user and channel) are turned into `Socket.Mention` objects.
- Outgoing messages containing `Socket.Action` will be formatted back into action messages.
- `User` and `Channel` objects will be formatted in **bold**.

### `auth.json` Configuration

```json
"<socket-id>": {
  "socket": "Discord",
  "enabled": true,
  
  "token": null,
  "email": null,
  "password": null
}
```

You can either use the token or both email and password to log in.