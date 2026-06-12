Here's your guide, cleaned up and restructured:

---

# Setting Up Pterodactyl Panel Behind Nginx Proxy Manager (NPM)

> **Note on `<npm_container_ip>`:** This IP can change on container restart. Consider using a Docker subnet range (e.g. `172.17.0.0/16`) instead of a specific IP in firewall rules and `TRUSTED_PROXIES` var in Pterodactyl's `.env` file.

---

## Overview

[Pterodactyl Installer](https://github.com/pterodactyl-installer/pterodactyl-installer) and [Wiki Guide](https://pterodactyl.io/panel/1.0/getting_started.html) sets up its own Nginx instance separate from NPM. This guide configures that Nginx to run Pterodactyl Panel on port `8080`, then routes HTTPS traffic through NPM in front of it on port `80`.

---

## Step 1 — Install Pterodactyl

Use the [Pterodactyl Installer](https://github.com/pterodactyl-installer/pterodactyl-installer) or follow the [official wiki](https://pterodactyl.io/panel/1.0/getting_started.html).

When using **Pterodactyl Installer**:
- **UFW configuration:** No
- **SSL:** Yes *(the cert retrieval will fail — that's expected; we just need the correct `pterodactyl.conf` to be generated)*

---

## Step 2 — Disable Default Nginx Sites

Remove the default Nginx server configs if they exist (skip any that don't):

```bash
sudo rm -f /etc/nginx/sites-enabled/default
sudo mv /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/default.conf.bak
sudo systemctl restart nginx
```

---

## Step 3 — Fix `nginx.conf` to Load Site Configs

```bash
sudo nano /etc/nginx/nginx.conf
```

Inside the `http { }` block, add this line just before the closing `}`:

```nginx
include /etc/nginx/sites-enabled/*;
```

Test and reload:

```bash
sudo nginx -t && sudo systemctl restart nginx
```

---

## Step 4 — Edit `pterodactyl.conf`

```bash
sudo nano /etc/nginx/sites-available/pterodactyl.conf
```

Make these changes:

1. **Delete the entire top `server` block** (the one listening on port `80`)
2. In the remaining `server` block `(SSL/443)`:
   - Remove the entire `# SSL Configuration` section (the ~6 lines beginning with `ssl_`) - NPM will handle SSL
   - Change the listen port from `443` to `8080` (since NPM already holds `443`):

```nginx
# /etc/nginx/sites-available/pterodactyl.conf

server_tokens off;

server {
    listen 8080;
    server_name <domain>;

    root /var/www/pterodactyl/public;
    index index.php;

    access_log /var/log/nginx/pterodactyl.app-access.log;
    error_log  /var/log/nginx/pterodactyl.app-error.log error;

    # allow larger file uploads and longer script runtimes
    client_max_body_size 100m;
    client_body_timeout 120s;

    sendfile off;

    # See https://hstspreload.org/ before uncommenting the line below.
    # add_header Strict-Transport-Security "max-age=15768000; preload;";
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Robots-Tag none;
    add_header Content-Security-Policy "frame-ancestors 'self'";
    add_header X-Frame-Options DENY;
    add_header Referrer-Policy same-origin;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param PHP_VALUE "upload_max_filesize = 100M \n post_max_size=100M";
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param HTTP_PROXY "";
        fastcgi_intercept_errors off;
        fastcgi_buffer_size 16k;
        fastcgi_buffers 4 16k;
        fastcgi_connect_timeout 300;
        fastcgi_send_timeout 300;
        fastcgi_read_timeout 300;
        include /etc/nginx/fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}

```

Test and reload:

```bash
sudo nginx -t && sudo systemctl restart nginx
```

Confirm **Pterodactyl Panel** is listening on the new port:

```bash
ss -tulpn | grep :8080
```

---

## Step 5 — Create a Proxy Host in NPM

In the NPM dashboard, add a new **Proxy Host**:

| Setting | Value |
|---|---|
| Domain Name | Your panel's FQDN |
| Scheme | `http` |
| Forward Hostname/IP | Local IP of the machine running Pterodactyl |
| Forward Port | `8080` |
| Websockets Support | ✅ Enabled |
| Block Common Exploits | ✅ Enabled |

Under the **SSL tab**:
- Request a new certificate for your panel domain
- Enable **Force SSL**, **HTTP/2 Support**, and **HSTS**

---

## Step 6 — Fix Nginx User Permissions (if installed from nginx.org)

First, check how Nginx was installed:

```bash
apt-cache policy nginx
```

If the output references `nginx.org`, run:

```bash
sudo usermod -aG www-data nginx
sudo systemctl restart nginx
```

If it was installed via `apt`, skip this step.

---

## Step 7 — Allow NPM Through UFW (if NPM runs in Docker)

Get the NPM container's IP:

```bash
# List running containers
sudo docker ps

# Get the IP — replace <npm_container_name> with the actual name
sudo docker inspect <npm_container_name> | grep '"IPAddress"'
```

Allow that IP through to port 8080:

```bash
sudo ufw allow from <npm_container_ip> to any port 8080
```

> **Tip:** To avoid re-doing this when the container restarts, use the Docker subnet instead:
> ```bash
> sudo ufw allow from <npm_container_ip>/16 to any port 8080
> ```

---

## Step 8 — Set Trusted Proxy in Pterodactyl

Edit Pterodactyl's `.env` file and add:

```env
TRUSTED_PROXIES=<npm_container_ip>
```

Again, consider using the Docker subnet here instead of the specific IP.

---

## Done

Your panel should now be accessible over HTTPS at the domain you configured in NPM and `pterodactyl.conf`.