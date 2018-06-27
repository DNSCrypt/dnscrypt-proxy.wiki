# Installation on Debian and Ubuntu

Debian and Ubuntu ship with old and unsupported `dnscrypt-proxy` package (1.9.x).
Use the procedure below to install a current version instead.

## Installation

### Ubuntu PPA with DNSCrypt-proxy 2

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
dnsmasq performs caching, as does dnscrypt-proxy v2. As such, dnsmasq can effectively be disabled. To disable `dnsmasq` for NetworkManager, make the `/etc/NetworkManager/NetworkManager.conf` file look like this: 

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

### Other config
<!--* Go to network configuration applet. Click `Wifi Icon` > Edit Connections > `Click on Wired Connection 1` (if you use wired) or the Wifi name that you currently used and click `Edit`. In the `Editing...` window, click IPv4 settings, choose `Automatic (DHCP) address only` on the method. Finally add `127.0.0.1` in the `DNS servers`-->
* Using `sudo nano /etc/resolvconf/resolv.conf.d/head`, append `nameserver 127.0.0.1`. Next, run `sudo resolvconf -u`.  
* Restart network manager `sudo service network-manager restart` or `sudo systemctl restart NetworkManager`
* Finally test with `./dnscrypt-proxy -resolve reddit.com`
* If everything looks good `sudo ./dnscrypt-proxy -service install && sudo ./dnscrypt-proxy -service start`
