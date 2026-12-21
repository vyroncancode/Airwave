# Airwave

Airwave needs a secure browser context to use the camera.

## Run locally

From this directory, start a local web server:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://localhost:8000/> in the browser. `0.0.0.0` is a server bind
address, not the address to open in the browser; Airwave redirects it to
`localhost` if used.

## Open online

Use <https://mrvyron.driflare.com/>. Airwave redirects HTTP visits to HTTPS
because browsers only allow camera access on secure pages (or localhost).
