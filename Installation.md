# Installation

## How do I install DNSCrypt?

You can't. Because [DNSCrypt](https://github.com/DNSCrypt/dnscrypt-protocol/blob/master/DNSCRYPT-V2-PROTOCOL.txt) is just a specification.

That specification has been implemented in software such as [unbound](https://www.unbound.net/), [dnsdist](https://dnsdist.org/), [dnscrypt-wrapper](https://github.com/cofyc/dnscrypt-wrapper) and [dnscrypt-proxy](https://github.com/jedisct1/dnscrypt-proxy).

dnscrypt-proxy is a flexible DNS proxy. It runs on your computer or router, and can locally block unwanted content, reveal where your devices are silently sending data to, make applications feel faster by caching DNS responses, and improve security and confidentiality by communicating to upstream DNS servers over secure channels.

### Setting up dnscrypt-proxy

1. Extract and adjust the configuration file `dnscrypt-proxy.toml` to your needs. In case you started fresh, ensure you backup your modified [dnscrypt-proxy.toml](https://github.com/jedisct1/dnscrypt-proxy/blob/master/dnscrypt-proxy/example-dnscrypt-proxy.toml) file.

Note: You can choose a preferred server for DNSCrypt in the [dnscrypt-proxy.toml](https://github.com/jedisct1/dnscrypt-proxy/blob/547e444afda34536a2520d7d770149efe266f2ee/dnscrypt-proxy/example-dnscrypt-proxy.toml#L25) look for:

```
# server_names = ['scaleway-fr', 'google', 'yandex']
```
Change to the server you would like to use and remove "#" Example:
```
server_names =['cisco']
```

2. Make sure that nothing else is already listening to port 53 on your system and run (in a console with elevated privileges on Windows) the `dnscrypt-proxy` application. Change your DNS settings to the configured IP address and check that everything works as expected. A DNS query for `resolver.dnscrypt.info` should return one of the chosen DNS servers instead of your ISP's resolver.

3. Register as a system service (see below).

## Installing as a system service (Windows, Linux, MacOS)

With administrator privileges, type `dnscrypt-proxy -service install` to register dnscrypt-proxy as a system service, and `dnscrypt-proxy -service start` to start it.

If the file is in the current directory and not where other executable files are, use `./dnscrypt-proxy` instead of just `dnscrypt-proxy`.

On Windows, this is not even required: you can just double-click on `server-install.bat` to install the service.

Done. It will automatically start at boot.

This setup procedure is compatible with Windows, Linux (systemd, Upstart, SysV), and macOS (launchd).

Other commands include `stop`, `restart` (useful after a configuration change) and `uninstall`.

Note that on Linux, kernel 2.6.23 or later is required.

## Installing dnscrypt-proxy on Arch Linux as a system service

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

## Installing dnscrypt-proxy on Gentoo Linux as a system service

Gentoo Linux has a package for v2 in its main repository:

1. Install it with : 
```
emerge dnscrypt-proxy -av
```
2. Activate & Start the service:

    * With OpenRC

    ```
    rc-update add dnscrypt-proxy default
    rc-service dnscrypt-proxy start
    ```
    * With systemd
    ```
    sed -i 's|\['\''127\.0\.0\.1:53'\'', '\''\[::1\]:53'\''\]|\[\]|g' /etc/dnscrypt-proxy/dnscrypt-proxy.toml
    systemctl enable dnscrypt-proxy.service --now

    ```
3. Check succesfull service start:

    * With OpenRC

    ```
    rc-service dnscrypt-proxy status
     * status: started
    ```
    * With systemd
    ```
    systemctl status dnscrypt-proxy.service
    ```
4. Adjust your /etc/resolv.conf to query dnscrypt-proxy

```
nameserver 127.0.0.1
```


## Installation on pi-hole

Pi-hole has a documentation page on how to set up dnscrypt-proxy 2: https://github.com/pi-hole/pi-hole/wiki/DNSCrypt-2.0

## Running it as a non-root user on Linux (manual installation)

The following command adds the required attributes to the dnscrypt-proxy file so that it can run as a non-root user:

```sh
sudo setcap cap_net_bind_service=+pe dnscrypt-proxy
```


## Installing dnscrypt-proxy on MacOS as a system service
```
Download the dnscrypt-proxy-macos-2.x.x.tar.gz
```
1. Unzip the tar.gz move it to a location you would like to put it in. You can also rename the folder.
```
Example: Put it in the home directory and rename the folder to "Dnscrypt". 
It will look like this for the Terminal "/User/YourUserName/Dnscrypt"
```
2. Start dnscrypt-proxy and install as a service by opening Terminal type:
```
sudo /User/YourUserName/Dnscrypt/dnscrypt-proxy start

sudo /User/YourUserName/Dnscrypt/Dnscrypt/dnscrypt-proxy -service install

sudo /User/YourUserName/Dnscrypt/Dnscrypt/dnscrypt-proxy -service start
```
3. Now open Network Preferences and change the DNS server under Advanced and DNS tab.

```
Change it to 127.0.0.1 or ::1
```


## Installing dnscrypt-proxy on Ubuntu 16.04.3 LTS as a system service
```
Download the dnscrypt-proxy-linux_x86_64-2.x.x.tar.gz
```
1. Unzip the tar.gz move it to a location you would like to put it in. You can also rename the folder.
```
Example: Put it in the home directory and rename the folder to "Dnscrypt". 
It will look like this for the Terminal "/home/YourUserName/Dnscrypt"
```
2. Start dnscrypt-proxy and install as a service by opening Terminal type:
```
sudo /home/YourUserName/Dnscrypt/dnscrypt-proxy start

sudo /home/YourUserName/Dnscrypt/dnscrypt-proxy -service install

sudo /home/YourUserName/Dnscrypt/dnscrypt-proxy -service start
```
3. Now open Network Preferences and change the DNS server to 127.0.0.1 and you also need to add it to "/etc/network/interfaces" with the Terminal Type:
```
sudoedit /etc/network/interfaces
```
add dns-nameservers 127.0.0.1
```
Should look something like this:
"#" interfaces(5) file used by ifup(8) and ifdown(8)
auto lo
iface lo inet loopback
dns-nameservers 127.0.0.1
```

Save it and reboot
