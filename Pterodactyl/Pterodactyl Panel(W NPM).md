Edit: in this guide when i refer to `<npm_container_ip>` the IP of the container may change when restarted so it may be best to use a sub net of docker IPs instead.

1. Use the [installer script](https://github.com/pterodactyl-installer/pterodactyl-installer) or use the [wiki guide](https://pterodactyl.io/panel/1.0/getting_started.html) *This will install another version of Nginx not connected to NPM, but we can make it work!*
2. Select Install panel option **(If using installer script if not go through the guide like normal first then continue)**
	1. Say no to configure UFW
	2. Say yes to SSL **Retrieving the cert will fail this is only to get the correct `pterodactyl.conf`**
3. Remove and Disable Default Nginx servers, `/etc/nginx/sites-enabled/default`, `/etc/nginx/conf.d/default.conf` **skip if these files don't exist**
```bash
	sudo rm /etc/nginx/sites-enabled/default
	sudo mv /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/default.conf.bak
	sudo systemctl restart nginx
```
4. Edit `/etc/nginx/nginx.conf` -> `sudo nano /etc/nginx/nginx.conf`
	1. Find the `http { }` block and add this line inside it (just before the closing `}`): `include /etc/nginx/sites-enabled/*;`
	2. Test and restart `nginx` -> `sudo nginx -t && sudo systemctl restart nginx`
5. Edit `pterodactyl.conf` -> `sudo nano /etc/nginx/sites-available/pterodactyl.conf`
	1. Remove the top `server` block the one with port `80`
	2. Edit the second `server` block (SSL) the one with port `443`. In the same `server` block remove the whole `# SSL Configuration` section (just the 6 lines that start with `ssl_`). **We will use NPM for SSL certificates instead**
```bash
	# Remove ssl http2, and change the port from 443 to 8080 *This must be done because NPM already uses 443 for SSL*
	listen 8080;
	listen [::]:8080;
```
6. 
```bash
	# Test and restart nginx
	sudo nginx -t && sudo systemctl restart nginx
	
	# Make sure the Pterodactyl server is running and listening
	ss -tulpn | grep :8080
```
7. On the NPM panel go ahead and create a new Proxy Host
	1. Domain Name: URL to you Pterodactyl panel
	2. Scheme: http
	3. Forward Hostname/IP: local IP of the machine the Pterodactyl panel is running on
	4. Forward Port: 8080
	5. Enable `Websockets Support`, and `Block common exploits`
	6. Hit the SSL tab
		1. Generate a new SSL certificate for your panel URL
		2. Enable `Force SSL`,`HTTP/2 Support`, and `HSTS Enabled`
8. If Nginx wasnt installed through `apt` but rather through `Nginx.org` then you need to change user permissions
	1. First check how Nginx was installed, run 
```bash
	# if you see `nginx.org` then it was installed from nginx.org if you dont then it was installed through apt
	apt-cache policy nginx
```

```bash
	# Change Nginx user permission and restart Nginx if Nginx was installed through nginx.org
	sudo usermod -aG www-data nginx 
	sudo systemctl restart nginx
```
9. If `NPM` is running through `Docker` then you need to add a `ufw` firewall rule
```bash
# Get npm container name
sudo docker ps
# Get NPM docker IP Address, replace <npm_container_name> with the correct name
sudo docker inspect <npm_container_name> | grep '"IPAddress"'
# Add ufw rule from NPM docker IP to port 8080, replace <npm_container_ip> with the correct ip
sudo ufw allow from <npm_container_ip> to any port 8080
```
10. Edit Pterodactyl's `.env`
```bash
# Add the following line, replace <npm_container_ip> with the correct ip
TRUSTED_PROXIES=<npm_container_ip>
```
11. Now you should be able to access the panel in HTTPS at the domain(FQDN) you setup in NPM and the Pterodactyl config.