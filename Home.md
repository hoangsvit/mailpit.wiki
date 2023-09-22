Welcome to the mailpit wiki!
```shell
sudo vim /etc/systemd/system/mailpit.service
```

```
Description=Job that runs your user script

[Service]
ExecStart=mailpit
Type=oneshot
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload

sudo systemctl enable mailpit.service
```

# mailpit --listen 8080
