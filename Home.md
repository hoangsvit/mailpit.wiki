Welcome to the mailpit wiki!

# Step 1 – Installing Nginx

1. Nginx

	```shell
	sudo apt update
	sudo apt install nginx
	```

2. Firewall

	```shell
	sudo ufw enable
	```



# Step 2 – Installing Mailpit

```shell
sudo bash < <(curl -sL https://raw.githubusercontent.com/axllent/mailpit/develop/install.sh)
```

# Step 3 – Installing Let’s Encrypt

```shell
sudo vim /etc/systemd/system/mailpit.service
```

```
Description=Job that runs your user script

[Service]
ExecStart=mailpit --ui-tls-cert /etc/letsencrypt/live/mailpit.eplus.dev/cert.pem --ui-tls-key /etc/letsencrypt/live/mailpit.eplus.dev/privkey.pem
Type=oneshot
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload

sudo systemctl enable mailpit.service
```

```
sudo reboot now
```
```
mailpit --listen port:8080
```

***

# Update mailpit

```
mailpit version -u
```

```
systemctl restart mailpit
```

***

# SSL

```
certbot renew --post-hook "systemctl reload mailpit"
```

```
crontab -e
```