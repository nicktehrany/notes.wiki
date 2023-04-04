# Manual network setup

## Config for iwd

Configure to in file `/etc/iwd/main.conf`

```
[General]
EnableNetworkConfiguration=true

[Network]
NameResolvingService=systemd
```

## Start iwd systemd service

```bash
sudo systemctl start iwd
```

## check connection with iwctl

```bash
sudo iwctl
station wlan0 show
```

## Request IP address

```bash
sudo dhclient wlan0
```
