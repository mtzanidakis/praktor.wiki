# Hot Config Reload

The gateway watches `praktor.yaml` for changes and applies them automatically within seconds. No restart required.

| Reloads live | Requires restart |
|---|---|
| Agent definitions, default model/image/max_running/idle_timeout, default router agent, scheduler poll interval, main_chat_id | Telegram token, web port, NATS config, vault passphrase |

When an agent's config changes, its running container is stopped and lazily restarted on the next message. You can also trigger a reload manually:

```sh
docker compose kill -s HUP praktor
```
