# Installation

## How do I install DNSCrypt?

You can't. Because [DNSCrypt](https://github.com/DNSCrypt/dnscrypt-protocol/blob/master/DNSCRYPT-V2-PROTOCOL.txt) is just a specification.

That specification has been implemented in software such as [unbound](https://www.unbound.net/), [dnsdist](https://dnsdist.org/), [dnscrypt-wrapper](https://github.com/cofyc/dnscrypt-wrapper) and [dnscrypt-proxy](https://github.com/jedisct1/dnscrypt-proxy).

dnscrypt-proxy is a flexible DNS proxy. It runs on your computer or router, and can locally block unwanted content, reveal where your devices are silently sending data to, make applications feel faster by caching DNS responses, and improve security and confidentiality by communicating to upstream DNS servers over secure channels.

### Setting up dnscrypt-proxy

1. Save a copy of the [`example-dnscrypt-proxy.toml`](https://raw.githubusercontent.com/jedisct1/dnscrypt-proxy/master/dnscrypt-proxy/example-dnscrypt-proxy.toml) configuration file adjusted to your needs as `dnscrypt-proxy.toml`.
2. Make sure that nothing else is already listening to port 53 on your system and run (in a console with elevated privileges on Windows) the `dnscrypt-proxy` application. Change your DNS settings to the configured IP address and check that everything works as expected. A DNS query for `resolver.dnscrypt.info` should return one of the chosen DNS servers instead of your ISP's resolver.

3. Register as a system service (see below).

## Installing as a system service (Windows, Linux, MacOS)

With administrator privileges, type `dnscrypt-proxy -service install` to register dnscrypt-proxy as a system service, and `dnscrypt-proxy -service start` to start it.

On Windows, this is not even required: you can just double-click on `server-install.bat` to install the service.

Done. It will automatically start at boot.

This setup procedure is compatible with Windows, Linux (systemd, Upstart, SysV), and macOS (launchd).

Other commands include `stop`, `restart` (useful after a configuration change) and `uninstall`.

### Installing dnscrypt-proxy on Arch linux as a system service

Arch Linux has a package for v2 in its AUR repository:

1. Install it with : 
```
yaourt -S dnscrypt-proxy-go
```
2. Activate & Start the service:
```
systemctl enable dnscrypt-proxy.service
systemctl start dnscrypt-proxy.service
```
3. Check succesfull service start:
```
systemctl status dnscrypt-proxy.service
```
And look for the Log Line 
```
dnscrypt-proxy is ready - live servers:
```
dnscrypt-proxy is now listening on 127.0.0.1:53

## Installation on pi-hole

Pi-hole has a documentation page on how to set up dnscrypt-proxy 2: https://github.com/pi-hole/pi-hole/wiki/DNSCrypt-2.0

## Running it as a non-root user on Linux (manual installation)

The following command adds the required attributes to the dnscrypt-proxy file so that it can run as a non-root user:

```sh
sudo setcap cap_net_bind_service=+pe dnscrypt-proxy
```