# Usage with systemd

`dnscrypt-proxy` can be started with systemd, and can also handle sockets created by systemd ("socket activation").

As a starting point, the source code contains a sample service file, as well as a socket configuration file: https://github.com/jedisct1/dnscrypt-proxy/tree/master/systemd

Packages from distribution repositories (e.g. Arch Linux) may also set up systemd sockets by default.

In order to use systemd sockets, and only these, the `listen_addresses` property in the `dnscrypt-proxy` configuration file can be empty:

```toml
listen_addresses = []
```

If you get this message:

```
systemd[1]: dnscrypt-proxy.socket: TCP_NODELAY failed: Protocol not available
```

do not use system socket activation. Edit the `dnscrypt-proxy.service` unit, remove the `.socket` dependency and put IP addresses back in the `listen_addresses` property of the configuration file.

--

Are you familiar with systemd? Please update this Wiki page with relevant information!
