# Usage with systemd

`dnscrypt-proxy` can be started with systemd.

Socket emulation from systemd ("socket activation") may work but this is not a well-tested configuration. Use native sockets (`listen_addresses` in the `dnscrypt-proxy.toml` configuration file) whenever possible.

Packages from distribution repositories (e.g. Arch Linux) may set up systemd sockets by default.

In order to use systemd sockets, and only these, the `listen_addresses` property in the `dnscrypt-proxy` configuration file should be empty:

```toml
listen_addresses = []
```

While using socket activation, following warnings are expected and can be safely ignored:

```
systemd[1]: dnscrypt-proxy.socket: TCP_NODELAY failed: Protocol not available
systemd[1]: dnscrypt-proxy.socket: TCP_DEFER_ACCEPT failed: Protocol not available
```

They happen because systemd tries to apply TCP only options for UDP socket. This shouldn't affect functionality.

If `DynamicUser=yes` option is enabled in systemd service then you may need to adjust log and cache files paths in `dnscrypt-proxy.toml`. Those should be put under `/var/log/dnscrypt-proxy/` and `/var/cache/dnscrypt-proxy/` accordingly.

--

Are you familiar with systemd? Please update this Wiki page with relevant information!
