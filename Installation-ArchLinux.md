# Installation on Arch Linux

Install dnscrypt-proxy:
```sh
pacman -S dnscrypt-proxy
```

Activate & start the systemd socket (defaults to port 53 for ipv4/ipv6), which will automatically start the service:

```sh
systemctl enable dnscrypt-proxy.socket
systemctl start dnscrypt-proxy.socket
```

Check that it successfully started:

```sh
systemctl status dnscrypt-proxy.service
```

by looking at a line similar to:

```text
dnscrypt-proxy is ready - live servers:
dnscrypt-proxy is now listening on 127.0.0.1:53
```

Doesn't work? Remove the package and following the [generic instructions](Installation-linux) instead.
