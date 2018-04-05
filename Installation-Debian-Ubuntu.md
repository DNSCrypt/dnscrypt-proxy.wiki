# Installation on Debian and Ubuntu

The generic [instructions for Linux](Installation-linux) should work fine on Debian and Ubuntu. Easier alternative on Ubuntu 16.04 LTS: 

* Download dnscrypt from the release page, extract, and `cp example-dnscrypt-proxy.toml dnscrypt-proxy.toml`
* `./dnscrypt-proxy`
* dissable `dnsmasq` on NetworkManager. The configuration are in `/etc/NetworkManager/NetworkManager.conf`. Make the config look like this: 

```
[main]
plugins=ifupdown,keyfile,ofono
#dns=dnsmasq

[ifupdown]
managed=false
```

* Go to network configuration applet. Click `Wifi Icon` > Edit Connections > `Click on Wired Connection 1` (if you use wired) or the Wifi name that you currently used and click `Edit`.  
* In the `Editing...` window, click IPv4 settings, choose `Automatic (DHCP) address only` on the method. Finally add `127.0.0.1` in the `DNS servers`
* restart network manager `sudo service network-manager restart`
* finally test with `./dnscrypt-proxy -resolve reddit.com`
* if everything looks good `sudo ./dnscrypt-proxy -service install && sudo ./dnscrypt-proxy -service start`

Do not install the `dnscrypt-proxy` distribution package, as it is old, and unsupported.
