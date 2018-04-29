# Installation on Arch Linux

Install dnscrypt-proxy:

```sh
pacman -S dnscrypt-proxy
```

Activate & start the systemd socket (defaults to port 53 for ipv4), which will automatically start the service:

```sh
systemctl enable --now dnscrypt-proxy.socket
```

Check that it successfully started:

```sh
systemctl status dnscrypt-proxy.socket
systemctl status dnscrypt-proxy.service
```

Doesn't work? Remove the package and following the [generic instructions](Installation-linux) instead.
