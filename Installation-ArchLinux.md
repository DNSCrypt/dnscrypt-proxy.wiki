# Installation on Arch Linux

Install dnscrypt-proxy:

```sh
pacman -S dnscrypt-proxy
```

Activate & start the systemd socket (defaults to port 53 for ipv4), which will automatically start the service:

```sh
systemctl enable --now dnscrypt-proxy.socket
```

Alternatively you can activate & start systemd service directly, without using socket:

```sh
systemctl enable --now dnscrypt-proxy.service
```

Check that it successfully started:

```sh
systemctl status dnscrypt-proxy.socket
systemctl status dnscrypt-proxy.service
```

Doesn't work? Remove the package and following the [generic instructions](Installation-linux) instead.

Using official Archlinux package is recommended and you may try opening a new bug against [dnscrypt-proxy](https://www.archlinux.org/packages/community/x86_64/dnscrypt-proxy/) package or ask on [Archlinux forums](https://bbs.archlinux.org/) about your issues.
