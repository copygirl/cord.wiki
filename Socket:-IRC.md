## IRC Socket

The **IRC** socket manages a connection to a single IRC server.

- Incoming action messages will contain `Socket.Action`.
- Incoming notice messages will contain `IRCSocket.Notice`.
- Outgoing messages containing `Socket.Action` will be formatted as action messages.
- `User` and `Channel` objects will be formatted in **bold**.
- `User` objects will have a zero-width space inserted to prevent pinging.

### `auth.json` Configuration

```json
"<socket-id>": {
  "socket": "IRC",
  "enabled": true,
  
  "server": "<address>",
  "port": 6667,
  "serverName": null,
  "channels": [ ],
  
  "nick": "<nickname>",
  "password": null,
  "userName": null,
  "realName": null
}
```

- `server`: Address of the server.
- `port`: Optional (default: 6667). Hopefully self-explanatory.
- `serverName`: Optional (default: same as **server**). Fancy display name, such as "Esper.NET".
- `channel`: Recommended. Default channels to join after connecting.
- `nick`: Desired nickname to use.
- `password`: Optional. Password used to identify with NickServ.
- `userName`: Optional (default: same as **nick**).
- `realName`: Optional (default: same as **nick**).