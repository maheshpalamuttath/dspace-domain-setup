# DSpace 8.0 – Apache2 Reverse Proxy Configuration

Configure DSpace 8.0 to serve the Angular frontend and REST API through a single HTTPS domain using Apache2 as a reverse proxy.

## 1. Architecture

| Component | Internal address | Public access |
|---|---|---|
| DSpace Angular UI | `http://[::1]:4000` | `https://dspace.opensio.co.in/` |
| DSpace REST API (Tomcat) | `http://127.0.0.1:8080/server` | `https://dspace.opensio.co.in/server` |
| Apache2 | Ports 80 and 443 | Public entry point |
| PM2 | Manages Angular UI | Internal |
| Solr | Port 8983 | Internal only |

**Domain:** `dspace.opensio.co.in`

**Important:** This configuration assumes the Angular UI is running under PM2 and listening on IPv6 loopback `[::1]:4000`, as verified using `ss -tulpn`.

## 2. Prerequisites

- Ubuntu/Debian server
- DSpace 8.0 installed and configured
- Angular UI built for production and running through PM2
- DSpace REST API running through Tomcat
- Domain DNS A record pointing to the server's public IP
- Ports 80 and 443 open in the firewall

Check DNS:

```bash
dig +short dspace.opensio.co.in
```

Check running services:

```bash
pm2 list
```

```bash
sudo ss -tulpn | grep -E ':4000|:8080|:80|:443'
```

## 3. Install Apache2

```bash
sudo apt update
sudo apt install apache2 -y
```

Enable the required Apache modules:

```bash
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod headers
sudo a2enmod ssl
sudo a2enmod rewrite
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

## 4. Configure HTTP VirtualHost

Create the Apache configuration file:

```bash
sudo nano /etc/apache2/sites-available/dspace.opensio.co.in.conf
```

Add:

```apache
<VirtualHost *:80>

    ServerName dspace.opensio.co.in

    RewriteEngine On
    RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]

    ErrorLog ${APACHE_LOG_DIR}/dspace_error.log
    CustomLog ${APACHE_LOG_DIR}/dspace_access.log combined

</VirtualHost>
```

Enable the site:

```bash
sudo a2ensite dspace.opensio.co.in.conf
```

## 5. Configure SSL Certificate

Install Certbot:

```bash
sudo apt install certbot python3-certbot-apache -y
```

Request an SSL certificate:

```bash
sudo certbot --apache -d dspace.opensio.co.in
```

Certbot will obtain the certificate and configure an HTTPS VirtualHost.

Verify certificate renewal:

```bash
sudo certbot renew --dry-run
```

## 6. Configure Apache2 Reverse Proxy

Open the SSL VirtualHost created by Certbot:

```bash
sudo nano /etc/apache2/sites-available/dspace.opensio.co.in-le-ssl.conf
```

Inside the existing `<VirtualHost *:443>` block, add the following directives. Preserve the existing SSL certificate and Certbot configuration.

```apache
# Preserve the original hostname
ProxyPreserveHost On

# Forward HTTPS information to the backend
RequestHeader set X-Forwarded-Proto "https"
RequestHeader set X-Forwarded-Host "dspace.opensio.co.in"

# DSpace REST API - Tomcat
ProxyPass /server http://127.0.0.1:8080/server
ProxyPassReverse /server http://127.0.0.1:8080/server

# DSpace Angular UI - PM2
ProxyPass / http://[::1]:4000/
ProxyPassReverse / http://[::1]:4000/
```

**Important:** Keep the `/server` proxy directives before the `/` directives. Otherwise, REST API requests may be forwarded to the Angular frontend.

The IPv6 loopback address `[::1]` is used because the PM2 frontend listener is bound to IPv6 loopback rather than IPv4 `127.0.0.1`.

## 7. Validate and Reload Apache

Check the configuration:

```bash
sudo apachectl configtest
```

Expected:

```text
Syntax OK
```

Reload Apache:

```bash
sudo systemctl reload apache2
```

Check service status:

```bash
sudo systemctl status apache2 --no-pager
```

## 8. Configure DSpace Backend URLs

Open the DSpace backend configuration:

```bash
sudo nano /home/dspace/config/local.cfg
```

Ensure the public URLs are configured as follows:

```properties
dspace.server.url = https://dspace.opensio.co.in/server
dspace.ui.url = https://dspace.opensio.co.in
```

These URLs tell DSpace which public addresses to use for its REST API and frontend.

Restart the backend if you changed its configuration. Use the actual Tomcat service name on your installation:

```bash
sudo systemctl restart tomcat
```

If the service is named differently, identify it with:

```bash
systemctl list-units --type=service | grep -i tomcat
```

## 9. Configure Angular UI

Open the production configuration file:

```bash
cd /home/dspace/dspace-angular-dspace-8.0
nano config/config.prod.yml
```

Check that the UI and REST API settings point to the appropriate addresses:

```yaml
ui:
  ssl: false
  host: localhost
  port: 4000
  nameSpace: /

rest:
  ssl: true
  host: dspace.opensio.co.in
  port: 443
  nameSpace: /server
```

The UI uses HTTP internally because Apache handles public HTTPS. The REST API uses the public HTTPS domain.

**Note:** If you modify the Angular production configuration, rebuild the UI and restart the PM2 application according to your existing DSpace deployment procedure.

## 10. Verify the Configuration

Check the frontend:

```bash
curl -I https://dspace.opensio.co.in/
```

Expected:

```text
HTTP/1.1 200 OK
```

Check the REST API:

```bash
curl -I https://dspace.opensio.co.in/server
```

A redirect to `/server/` is normal.

Check the REST API response:

```bash
curl -s https://dspace.opensio.co.in/server/api | head -c 1500
```

Check the internal Angular UI:

```bash
curl -I 'http://[::1]:4000/'
```

Check the internal REST API:

```bash
curl -I http://127.0.0.1:8080/server
```

## 11. Production Security Recommendations

### Restrict Tomcat to localhost

Tomcat should not be publicly accessible on port 8080 when Apache is the public reverse proxy.

Check its listening address:

```bash
sudo ss -tulpn | grep ':8080'
```

If Tomcat listens on `0.0.0.0:8080` or `*:8080`, configure its HTTP Connector to bind to loopback, using the appropriate Tomcat configuration file and Connector settings for your installation.

For example:

```xml
<Connector
    address="127.0.0.1"
    port="8080"
    protocol="HTTP/1.1"
    connectionTimeout="20000"
    redirectPort="8443"
/>
```

Restart Tomcat and verify:

```bash
sudo ss -tulpn | grep ':8080'
```

Expected listening address:

```text
127.0.0.1:8080
```

Do this only after confirming Apache can reach the backend.

### Protect internal services

- Do not expose Solr port `8983` publicly.
- Do not expose PostgreSQL publicly.
- Keep the Angular UI bound to loopback.
- Allow public HTTP and HTTPS only where required.
- Use a firewall to restrict unnecessary ports.

Example UFW rules:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

Adjust SSH access and existing firewall rules before enabling UFW to avoid locking yourself out.

## 12. Troubleshooting

### 502 Bad Gateway

Check whether PM2 is running:

```bash
pm2 list
```

Check the UI listener:

```bash
sudo ss -tulpn | grep ':4000'
```

Test the UI directly:

```bash
curl -I 'http://[::1]:4000/'
```

Check Tomcat:

```bash
sudo ss -tulpn | grep ':8080'
```

Test the REST API internally:

```bash
curl -I http://127.0.0.1:8080/server
```

### Apache configuration error

```bash
sudo apachectl configtest
```

View Apache logs:

```bash
sudo tail -f /var/log/apache2/dspace_error.log
```

### PM2 logs

```bash
pm2 logs dspace-ui --lines 100
```

### Tomcat logs

```bash
sudo journalctl -u tomcat -n 100 --no-pager
```

Replace `tomcat` with the actual service name if different.

### Check Apache proxy configuration

```bash
sudo apachectl -S
```

```bash
sudo apachectl -M | grep -E 'proxy|headers|ssl|rewrite'
```

## 13. Useful Commands

| Task | Command |
|---|---|
| Apache status | `sudo systemctl status apache2` |
| Apache restart | `sudo systemctl restart apache2` |
| Apache reload | `sudo systemctl reload apache2` |
| Apache configuration test | `sudo apachectl configtest` |
| PM2 status | `pm2 list` |
| PM2 logs | `pm2 logs dspace-ui` |
| Tomcat status | `sudo systemctl status tomcat` |
| SSL renewal test | `sudo certbot renew --dry-run` |
| Check listening ports | `sudo ss -tulpn` |

---

## Final Architecture

```text
                 Internet
                     |
                     |
          dspace.opensio.co.in
                     |
                 HTTPS :443
                     |
                 Apache2
               Reverse Proxy
                     |
          +----------+----------+
          |                     |
          |                     |
     / (Frontend)          /server (REST API)
          |                     |
    [::1]:4000             127.0.0.1:8080
          |                     |
       PM2 / Node.js          Tomcat
          |                     |
    DSpace Angular UI       DSpace Backend
                                |
                              Solr
                           (Internal)
```

**Result:** DSpace 8.0 frontend and REST API are accessible through one domain with HTTPS, while PM2 and Tomcat remain behind Apache2.

Public URLs:

- Frontend: https://dspace.opensio.co.in/
- REST API: https://dspace.opensio.co.in/server/
- REST API discovery: https://dspace.opensio.co.in/server/api
