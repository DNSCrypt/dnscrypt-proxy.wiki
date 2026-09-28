The following instructions were tested on an ERLite-3 running EdgeOS 1.10.x.

# Prerequisites

Install `dnsutils`. Consult the EdgeOS documentation if you encounter problems with the installation.

```sh
sudo apt-get install -y dnsutils
sudo ntpdate -b 216.239.35.0
``` 

Remove the `dnssec` option from `/etc/dnsmasq.conf`.

It's safe to set system DNS for the router, even if it will be ignored by dnsmasq. This can prevent problems while the router boots and dnscrypt-proxy is not yet available. Call:

```text
show dns forwarding nameservers
```
If there are no nameservers provided by the system, or there is only one nameserver from your ISP, configure one:

```text
configure
set system name-server 1.1.1.1
commit
save
```

# Download pre-compiled package

Log in to your router with SSH. Download the MIPS64 binary from the [releases](https://github.com/DNSCrypt/dnscrypt-proxy/releases/latest) page (update the version number):

```sh
curl -L -o dnscrypt-proxy.tar.gz https://github.com/DNSCrypt/dnscrypt-proxy/releases/download/2.1.17/dnscrypt-proxy-linux_mips64-2.1.17.tar.gz
```

Unpack the content of this archive:

```sh
tar xzf dnscrypt-proxy.tar.gz
```

This will create the `linux-mips64` folder.
Check whether the downloaded binary is compatible with your processor:

```sh
linux-mips64/dnscrypt-proxy -version
```

If you see a version, it's all good. Otherwise, try a different binary. Maybe you have an ER-X, so try the MIPSLE binary.

# Configure router

Now is a good moment to create and edit the configuration file:

```sh
cp linux-mips64/example-dnscrypt-proxy.toml linux-mips64/dnscrypt-proxy.toml
vi linux-mips64/dnscrypt-proxy.toml
```

The most important part is to edit `listen_addresses`. I propose the following change:

```toml
listen_addresses = ['127.0.0.1:5353']
```

Optionally, improve performance by enabling this entry:

```toml
tls_cipher_suite = [52392, 49199]
```

When done, move the whole folder to `/config/` under a new name:

```sh
sudo mv linux-mips64 /config/dnscrypt-proxy
```

Create an executable script that will reinstall and start dnscrypt-proxy after a system upgrade:

```sh
echo '#!/bin/sh' | sudo tee /config/scripts/post-config.d/dnscrypt.sh
echo '/config/dnscrypt-proxy/dnscrypt-proxy -service install' | sudo tee -a /config/scripts/post-config.d/dnscrypt.sh
echo '/config/dnscrypt-proxy/dnscrypt-proxy -service start' | sudo tee -a /config/scripts/post-config.d/dnscrypt.sh

sudo chmod +x /config/scripts/post-config.d/dnscrypt.sh
```

Now you can try to start dnscrypt-proxy. Use the freshly created script:

```sh
sudo /config/scripts/post-config.d/dnscrypt.sh
```
If no error is thrown, see which nameservers dnscrypt-proxy is using:

```sh
/config/dnscrypt-proxy/dnscrypt-proxy -list
```

Check whether the proxy is able to resolve names:

```sh
/config/dnscrypt-proxy/dnscrypt-proxy -resolve dnscrypt.info

dig @localhost -p 5353 google.com
```

You should get an answer. Refer to `/var/log/messages` for debugging.

If all went well, configure the router settings:

```text
configure
```

Redirect DNS requests to dnscrypt-proxy:

```text
set service dns forwarding options 'server=127.0.0.1#5353'
set service dns forwarding options proxy-dnssec
```

Prevent dnsmasq from using your ISP's DNS (`eth0` is the WAN port):

```text
set interfaces ethernet eth0 dhcp-options name-server no-update
```

Make sure dnsmasq is not using the system nameserver:

```text
delete service dns forwarding system 
```

Remove the dnsmasq cache because dnscrypt-proxy caches internally, and it's unnecessary to double-cache queries:

```text
set service dns forwarding cache-size 0
```

Make sure dnsmasq is not using the content of `/etc/resolv.conf`:

```text
set service dns forwarding options no-resolv
```

Commit changes and activate redirection to proxy:

```text
commit
```

# Test

Check the connection. Initially, it can take a while until all your devices react correctly.

Test whether there are no queries sent in "plain text":

```sh
sudo tcpdump -i eth0 dst port 53 or src port 53 -n -x -X -v
```

**Important**: perform tests while using the internet from devices within your local network. For comparison, run this from another session on the router:

```sh
sudo nslookup dnscrypt.info
ping github.com
```

This will produce a large amount of plain-text output, as locally run requests travel through the system nameserver and are not encrypted.

If nothing works, check the logs in `/var/log/messages`. Revert the router DNS redirect with:

```text
load; commit
```

When DNS works as expected, save configuration and make it permanent:

```text
save
```
