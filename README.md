# docker-portainer

Portainer EE server for `portainer.gigabit.link`, deployed with Docker Compose
on the VPS that terminates its own TLS.

## What runs

| | |
|---|---|
| Image | `portainer/portainer-ee:latest` |
| Servers | HTTP `:9000`, HTTPS `:9443`, agent tunnel `:8000` |
| Published | `443 → 9443`, `8000 → 8000`, `9000 → 9000` |
| Data | `portainer_data` volume mounted at `/data` |
| TLS | host `/etc/letsencrypt`, read-only, certificate passed with `--sslcert` / `--sslkey` |
| Restart | `unless-stopped` |

Portainer manages its own Docker host through `/var/run/docker.sock`, so this
stack is deliberately not managed as a Portainer stack.

## Updating

The image tag is `latest` and Portainer's own auto-patch feature (Settings →
Auto patch, daily at 04:00) pulls the update and recreates the container. Do not
edit the `command` line: auto-patch reuses it to serve the renewed certificate.

## Notes

- **`name: portainer` matters.** It yields the `portainer_frontend` network and
  `portainer_data` volume. Changing it orphans both and re-creates the stack
  under new names.
- **Port 9000 is the plain-HTTP UI/API**, not an agent port. Edge agents use the
  tunnel on 8000; the UI is 443. With *Force secure cookies* enabled, logging in
  over HTTP at 9000 does not work, so the mapping can be dropped.
- **8000 only needs to be reachable by edge agents.** It is not required for
  direct (local socket) environments.
- The live host keeps a `docker-compose.override.yml` that this repository used
  to omit; the values from it are now part of `docker-compose.yml`. Remove the
  override before the next `docker compose up` to avoid duplicate port bindings.
