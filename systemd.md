# Usage with systemd

`dnscrypt-proxy` can be started with systemd, and can also handle sockets created by systemd ("socket activation").

As a starting point, the source code contains a sample service file, as well as a socket configuration file: https://github.com/jedisct1/dnscrypt-proxy/tree/master/systemd

Packages from distribution repositories (e.g. Arch Linux) may also set up systemd sockets by default.

In order to use systemd sockets, and only these, the `listen_addresses` property in the `dnscrypt-proxy` configuration file should be empty:

```toml
listen_addresses = []
```

By default dnscrypt-proxy systemd service enables `DynamicUser` option for systemd 232+ which makes most of the filesystem viewed as read-only inside the service. That means all log and cache directories have to adjusted in `dnscrypt-proxy.toml` config file.

All log files should be put under `/var/log/dnscrypt-proxy/` directory, example:
```toml
log_file = '/var/log/dnscrypt-proxy/dnscrypt-proxy.log'
```
All cache files should be put under `/var/cache/dnscrypt-proxy/` directory, example:
```toml
cache_file = '/var/cache/dnscrypt-proxy/public-resolvers.md'
```

While using socket activation, following warnings are expected and can be safely ignored:

```
systemd[1]: dnscrypt-proxy.socket: TCP_NODELAY failed: Protocol not available
systemd[1]: dnscrypt-proxy.socket: TCP_DEFER_ACCEPT failed: Protocol not available
```

They happen because systemd tries to apply TCP only options for UDP socket. This shouldn't affect functionality.

--

Are you familiar with systemd? Please update this Wiki page with relevant information!
