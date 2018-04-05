# Installation on Arch Linux

Simply enable the [testing repositories](https://wiki.archlinux.org/index.php/Official_repositories#community-testing) and install the dnscrypt-proxy package via the package manager.

Activate & start the service:

```sh
systemctl enable dnscrypt-proxy.service
systemctl start dnscrypt-proxy.service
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
