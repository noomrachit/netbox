# Single-Host Production Deployment

This guide describes a small, single-host NetBox deployment on Ubuntu 24.04 LTS. It uses the example systemd and nginx configurations in `contrib/` and follows the [official installation guide](../../docs/installation/index.md).

No server or cloud resources are created by following this guide. The sizing below is a starting estimate, not an official NetBox minimum; monitor actual usage and scale as needed.

## Suggested starting point

- 4 vCPU, 8 GB RAM, and 100 GB SSD
- Ubuntu 24.04 LTS
- A fixed hostname and a trusted TLS certificate
- PostgreSQL and Redis on the same host for a small deployment

For larger installations, separate the database and application services and size them from measured workload.

## Installation

1. Install NetBox's [PostgreSQL](../../docs/installation/1-postgresql.md) and [Redis](../../docs/installation/2-redis.md) dependencies.
2. Follow the [application installation guide](../../docs/installation/3-netbox.md) through the system package, release download, and system user steps. Choose a tagged, stable NetBox release; do not deploy the moving `main` branch.
3. Copy `configuration_example.py` to `netbox/netbox/configuration.py` and configure it. Set the exact hostname in `ALLOWED_HOSTS`, unique database credentials, Redis settings, a generated `SECRET_KEY`, and at least one generated `API_TOKEN_PEPPERS` value. Keep `DEBUG = False`. Restrict access to this file (for example, owner `root`, group `netbox`, mode `0640`). Do not commit it or share its secrets.
4. Run the NetBox upgrade script to install dependencies, apply migrations, and collect static files:

   ```shell
   sudo /opt/netbox/upgrade.sh
   ```

5. Create an administrator with a strong password:

   ```shell
   sudo /opt/netbox/venv/bin/python /opt/netbox/netbox/manage.py createsuperuser
   ```

6. Copy the Gunicorn configuration, then install the provided systemd services and enable them:

   ```shell
   sudo cp /opt/netbox/contrib/gunicorn.py /opt/netbox/gunicorn.py
   sudo cp /opt/netbox/contrib/netbox.service /etc/systemd/system/
   sudo cp /opt/netbox/contrib/netbox-rq.service /etc/systemd/system/
   sudo systemctl daemon-reload
   sudo systemctl enable --now netbox netbox-rq
   ```

   These examples assume NetBox is installed at `/opt/netbox`. If using another path, update the service files before installing them.

7. Configure nginx using [`contrib/nginx.conf`](../nginx.conf). Set `server_name` to the chosen hostname and point the certificate directives to a trusted TLS certificate and private key. Follow the [HTTP server guide](../../docs/installation/5-http-server.md); do not expose Gunicorn directly.
8. Allow inbound SSH only from trusted admin networks and HTTPS (TCP 443) to users. If HTTP (TCP 80) is open for redirect or certificate renewal, keep it limited to that purpose. Do not expose PostgreSQL, Redis, or Gunicorn ports publicly.

## Before production use

- Restrict access to `configuration.py` and its secrets; keep a protected copy of the configuration needed for recovery.
- Back up PostgreSQL and NetBox's uploaded media. Store backups separately from the server and perform a restore test before relying on them.
- Keep the operating system and NetBox on supported, patched releases. Review the [upgrade procedure](../../docs/installation/upgrading.md) before each update.
- Confirm services are healthy and the HTTPS endpoint is reachable:

  ```shell
  sudo systemctl status netbox netbox-rq nginx postgresql redis-server
  curl --fail --head https://netbox.example.com/
  ```

- Test that an administrator can log in, then create a least-privilege account for routine use.

This single-host setup is a starting point, not a high-availability design. Define recovery objectives, monitoring, and capacity requirements before using it for critical network operations.
