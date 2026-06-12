# Pterodactyl Wings Behind NPM

## Overview

Instead of letting Wings handle its own SSL, you put it behind Nginx Proxy Manager (NPM) — same pattern as the panel. NPM terminates SSL and proxies traffic to Wings on a plain HTTP port internally.

---

## 1. Install Wings

Follow the [official Wings installation guide](https://pterodactyl.io/wings/1.0/installing.html) first.

---

## 2. Configure Wings

Edit `/etc/pterodactyl/config.yml` and disable Wings' built-in SSL - NPM will handle it:

```yaml
port: 8080
ssl:
  enabled: false
```

---

## 3. Configure the Node in the Panel

In your **Pterodactyl Panel**, go to **Admin → Nodes → [Your Node] → Configuration** and set:

| Setting | Value |
|---|---|
| FQDN | Your node's domain name |
| SSL Connection | ✅ Enabled |
| Behind Proxy | ✅ Enabled |
| Daemon Port | `443` |

> **Why "Behind Proxy"?** This tells Wings to trust NPM's SSL termination rather than trying to handle it itself.

---

## 4. Create a Proxy Host in NPM

In NPM, create a new **Proxy Host** with these settings:

**Details tab:**

| Setting | Value |
|---|---|
| Domain Names | Your node FQDN |
| Scheme | `http` |
| Forward Hostname / IP | IP of the machine running Wings |
| Forward Port | `8080` |
| Websockets Support | ✅ Enabled |
| Block Common Exploits | ✅ Enabled |

**SSL tab:**
- Request a new certificate for the node domain
- Enable **Force SSL**, **HTTP/2 Support**, and **HSTS**

> **Why WebSockets?** Wings uses a persistent WebSocket connection to stream console output and file operations. Without this, the panel console will not work.

---

## 5. Firewall Rule

Allow traffic from NPM to Wings, and block everything else on port 8080:

```bash
# Allow NPM to reach Wings
sudo ufw allow from <npm_machine_ip> to any port 8080

# If NPM and Wings are on different machines, also deny public access
sudo ufw deny 8080
```

> If NPM and Wings run on the **same machine**, you can skip the UFW rule — localhost traffic doesn't go through the firewall.

---

## 6. Test

Run Wings in debug mode to confirm it starts cleanly and connects to the panel:

```bash
sudo wings --debug
```

Look for a line like `Listening for connections on 0.0.0.0:8080` and no SSL errors. Then check your panel - the node should show as **Online**.