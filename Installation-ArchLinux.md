# Installation on Arch Linux

The generic [instructions for Linux](Installation-linux) should work fine on Arch Linux.

If you are using AUR, there is a package you can install instead. Its name is `dnscrypt-proxy-go`.

```sh
yaourt -S dnscrypt-proxy-go
```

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

Doesn't work? Remove the package and following the generic instructions instead.

--

Are these instructions not clear? Wrong? Insufficient? This documentation page is a Wiki, so feel free to improve it!
