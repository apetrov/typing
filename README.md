# CopyType Trainer

A one-page touch-typing trainer. Paste a paragraph or some code (Ruby,
Python, JavaScript...) in the right panel, then retype it in the left panel.
The keyboard and hand diagrams at the bottom show which finger presses each
key, including Shift for capitals and symbols.

Run locally with `make run`, then open http://127.0.0.1:8000.

## Docker deployment

This uses Caddy behind the existing Traefik proxy, like `apetrov.io` and
`llama_number_quest`.
Traefik must be connected to the external `shared_net` network, with `web`
and `websecure` entrypoints and the `myresolver` certificate resolver.
Point `typing.apetrov.io` DNS at that server.

```sh
docker compose up -d
```

View logs with `docker compose logs -f`; stop with `docker compose down`.
`index.html` is mounted into the web root. Caddy logs go to stdout.
