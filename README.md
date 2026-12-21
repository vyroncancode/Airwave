# Airwave

Airwave needs a secure browser context to use the camera.

## Run locally

From this directory, start a local web server:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://localhost:8000/> for the project library or
<http://localhost:8000/airwave/> for Airwave. `0.0.0.0` is a server bind
address, not the address to open in the browser; Airwave redirects it to
`localhost` if used.

## Open online

The project library is at <https://mrvyron.driflare.com/>. Airwave is at
<https://mrvyron.driflare.com/airwave/> and AirSocialLogo is at
<https://mrvyron.driflare.com/AirSocialLogo/>. Camera access requires HTTPS
(or localhost). Enable **Enforce HTTPS** in the repository's **Settings →
Pages** after GitHub has issued a valid certificate; until then, use localhost
for Airwave's camera.
