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

The custom domain is `mrvyron.driflare.com`. Camera access requires HTTPS
(or localhost). GitHub Pages currently has HTTPS enforcement disabled, so do
not bypass a browser certificate warning. Enable **Enforce HTTPS** in the
repository's **Settings → Pages** after GitHub has issued a valid certificate.
Until then, use localhost for the camera.
