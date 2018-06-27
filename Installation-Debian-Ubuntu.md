# Installation on Debian and Ubuntu

Debian and Ubuntu ship with old and unsupported `dnscrypt-proxy` package (1.9.x).
Use the procedure below to install a current version instead.

## Installation

### Ubuntu PPA installation

```sh
sudo add-apt-repository ppa:shevchuk/dnscrypt-proxy && \
sudo apt update && \
sudo apt install dnscrypt-proxy
```

Do not upgrade from v1.x on Ubuntu Xenial. Instead first backup your systemd units (service and socket) then remove the old version and delete the systemd service file (keep the socket), then upgrade (replace artful with xenial in ppa sources.list). If you don't remove the old systemd unit service, the upgrade will not replace it and the new version will attempt to be started using the old systemd unit, which will fail.

Package also configures dnsmasq to use dnscrypt-proxy (see `/etc/dnsmasq.d/dnscrypt-proxy`).

The same package should also work fine on Debian.

### Manual installation

If you  want to install manually, generic [instructions for Linux](Installation-linux) should work fine on Debian and Ubuntu. Or just download dnscrypt-proxy from the releases page, extract, and `cp example-dnscrypt-proxy.toml dnscrypt-proxy.toml`

## Configuration

### Configure dnsmasq

#### Proceeding without dnsmasq
dnsmasq performs caching, as does dnscrypt-proxy v2. As such, the redundant caching is unnecessary, and dnsmasq can effectively be disabled. To disable `dnsmasq` for NetworkManager, make the `/etc/NetworkManager/NetworkManager.conf` file look like this: 

```text
[main]
plugins=ifupdown,keyfile,ofono
#dns=dnsmasq

[ifupdown]
managed=false
```

#### Proceeding with dnsmasq
If you want to continue to use dnsmasq (default on Ubuntu), some configuration is needed:
- dnsmasq listens on `127.0.0.1:53`, so configure dnscrypt-proxy to use something different (e.g. `127.0.2.1:53`, see `dnscrypt-proxy.socket` or `listen_addresses` in `dnscrypt-proxy.toml`)
- configure dnsmasq to use dnscrypt-proxy if file not already configured:

 ```sh
sudo tee /etc/dnsmasq.d/dnscrypt-proxy << EOF
# Redirect everything to dnscrypt-proxy
server=127.0.2.1
no-resolv
proxy-dnssec
EOF
```

### Configure dnscrypt-proxy.toml

```sh
$ cd /etc/dnscrypt-proxy
$ sudo cp dnscrypt-proxy.toml dnscrypt-proxy.toml.original  # non-idempotent
```

Depending on your requirements, configure as in the diff below. At a minimum, consider configuring `listen_addresses`. Suitable values for `server_names` can be selected from `public-resolvers.md`. Note that a selection of 'cisco' for `server_names` corresponds to OpenDNS.

```sh
$ sudo nano dnscrypt-proxy.toml

$ diff dnscrypt-proxy.toml.original dnscrypt-proxy.toml
1a2
>
30,31c31
< # server_names = ['scaleway-fr', 'google', 'yandex', 'cloudflare']
<
---
> server_names = ['cisco']
36c36
< listen_addresses = []
---
> listen_addresses = ['127.0.0.1:53']
56c56
< doh_servers = true
---
> doh_servers = false
65c65
< fallback_resolver = '9.9.9.9:53'
---
> # fallback_resolver = '9.9.9.9:53'
171c171
< ignore_system_dns = false
---
> ignore_system_dns = true
```

### Configure resolv.conf

#### Using cmdline
This is just one way to get the nameserver persistently added to `resolv.conf`.

Create a file `resolv.conf.override` as below. Match the permissions and owner. Here, 127.0.0.1 comes from `listen_addresses` in `dnscrypt-proxy.toml`.

```sh
$ cd /etc
$ ll resolv.conf.override
-rwxrwxrwx 1 root root 172 Jun 26 20:38 resolv.conf.override*
$ cat resolv.conf.override
nameserver 127.0.0.1
```

Create a script `20-resolv-conf-override` as below. Match the permissions and owner.

```sh
$ cd /etc/NetworkManager/dispatcher.d
$ ll 20-resolv-conf-override
-rwxr-xr-x 1 root root 101 Jun 26 20:45 20-resolv-conf-override*
$ cat 20-resolv-conf-override
#!/bin/sh

if [ "$2" = "up" ]; then
  cp -f /etc/resolv.conf.override /run/resolvconf/resolv.conf
fi
```

#### Using GUI
* Go to network configuration applet. Click `Wifi Icon` > Edit Connections > `Click on Wired Connection 1` (if you use wired) or the Wifi name that you currently used and click `Edit`.
* In the `Editing...` window, click IPv4 settings, choose `Automatic (DHCP) address only` on the method. Finally add `127.0.0.1` in the `DNS servers`

### Start services
If the PPA installer was used, restart the services:
```sh
$ sudo systemctl restart NetworkManager
$ sudo systemctl restart dnscrypt-proxy
```
The older commands for the same are:
```sh
$ sudo service network-manager restart
$ sudo service dnscrypt-proxy restart
```

If instead the installation was done manually:
```sh
$ sudo ./dnscrypt-proxy -service install
$ sudo ./dnscrypt-proxy -service start
```

## Test
```sh
$ dnscrypt-proxy -resolve github.com
$ nslookup dnscrypt.info  # Should show Server matching nameserver, e.g. 127.0.0.1, in resolv.conf
$ nslookup -type=txt debug.opendns.com.  # If using 'cisco', this should shows `text` "dnscrypt enabled".
$ dig txt debug.opendns.com  # If using 'cisco', this should show `TXT` "dnscrypt enabled".
$ sudo tcpdump  # Should show resolver, e.g. resolver2.opendns.com.https
```