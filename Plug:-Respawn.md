The **Respawn** plug takes care of reconnecting sockets after they have been disconnected. Unfortunately, there's currently some issues resulting in multiple connections to one socket and crashing. As such, some manual maintenance may be required in the form of restarting cord.

### `config.json` Configuration

```js
"Respawn": {
  "enabled": true,
  "debug": false,
  
  "initial": 1,
  "factor": 2,
  "maximum": 64,
  "retries": null
}
```

- `initial`: Optional. Initial delay (in seconds) after disconnecting to attempt a reconnect.
- `factor`: Optional. Factor to multiply the current delay with after a failed attempt to reconnect.
- `maximum`: Optional. Maximum delay (in seconds) to wait before reconnecting.
- `retries`: Optional (default: infinite). Number of times to retry reconnecting before giving up.