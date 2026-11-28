# Deploying to the Oracle server

The API runs on the Oracle Cloud VM as the `budget-api` systemd service on
127.0.0.1:8081. nginx (from the simple_budget-ui repo) serves the site and
passes `/api` here. A Cloudflare tunnel exposes nginx to the internet.

One-time setup on the server:

1. Copy `env.example` to `/opt/budget/.env` and fill in the values.
2. Copy `budget-api.service` to `/etc/systemd/system/` and run
   `sudo systemctl enable --now budget-api`.

After that, every push to `main` deploys through `.github/workflows/deploy.yml`.
It needs the repo secrets `ORACLE_HOST` and `ORACLE_SSH_KEY`.
