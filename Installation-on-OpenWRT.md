# Installation on OpenWRT

## Download

Download the proper binary from the [releases](https://github.com/jedisct1/dnscrypt-proxy/releases) page. Get the right binary for your architecture. If you get a strange `parse error` later when trying to run the executable file, chances are that you didn't pick the right file for the CPU of your router.

## Optional: compress the executable

The `dnscrypt-proxy` file is quite large, but can be compressed for a massive reduction of its size, from ~12 Mb down to ~2 Mb.

In order to do so, use [UPX](https://upx.github.io/) on any platform (Windows, Linux, macOS...) with the following command:

```sh
upx --lzma dnscrypt-proxy
```

## Tweak the example file

Rename `example-dnscrypt-proxy.toml` to `dnscrypt-proxy.toml`, and change at least the following line:

```toml
listen_addresses = ['127.0.0.1:53', '[::1]:53']
```

to (notice the IP address change):

```toml
listen_addresses = ['127.0.0.53:53']
```

In order to prevent leakage of queries from [these local zones](https://github.com/DNSCrypt/dnscrypt-proxy/blob/master/dnscrypt-proxy/plugin_block_undelegated.go) (such as `.lan`) to upstream resolvers, ensure that you're running version 2.0.36 or later with this line present:

```toml
block_undelegated = true
```

## Install the files on the router

Use `scp` to copy:

* `dnscrypt-proxy` to `/usr/sbin/`
* The modified `dnscrypt-proxy.toml` file to `/etc/config/`
* [This `init.d` file](https://raw.githubusercontent.com/etam/DNS-over-HTTPS-for-OpenWRT/master/dnscrypt-proxy) by @etam saved as `/etc/init.d/dnscrypt-proxy`.
* Optionally, if your local domain is not `.lan`, and is not already present in [this file of blocked local zones](https://github.com/DNSCrypt/dnscrypt-proxy/blob/master/dnscrypt-proxy/plugin_block_undelegated.go) then in the config set `blacklist_file = '/etc/config/blacklist.txt'` and create `/etc/config/blacklist.txt`, and add your zone(s) here, one per line, in the format `*.domain` (this is just in case some process other than `dnsmasq` connects to DNSCrypt directly, or when the built-in [DoH server](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Local-DoH) is queried).

Then use `ssh` to log on the router and type:

```sh
chmod +x /usr/sbin/dnscrypt-proxy
chmod +x /etc/init.d/dnscrypt-proxy
```

## Install the ca-bundle package on the router

The ca-bundle package is not installed by default in OpenWRT, which will cause issues if not installed. 

Type:

```sh
opkg update
opkg install ca-bundle
```

## Check that the proxy is properly installed

Type:

```sh
dnscrypt-proxy -config /etc/config/dnscrypt-proxy.toml -check
```

And watch for possible errors. 

Looks good? Start it for real:

```sh
/etc/init.d/dnscrypt-proxy enable
/etc/init.d/dnscrypt-proxy start
```

## Configure `dnsmasq` to forget about ISP's DNS and only use DNSCrypt

If you're using an OpenWRT version built before 23 February 2019, you need to update `dnsmasq`, since its option `localuse` was added on [23 Feb 2019](https://git.openwrt.org/?p=openwrt/openwrt.git;a=commit;h=c17a68cc61a0f8a28e19c7f60b24beaf1a1a402d):

```sh
opkg update; opkg upgrade dnsmasq
```

Edit `/etc/config/dhcp` to disable `resolv.conf` and only use dedicated DNSCrypt server, and block some local zones from reaching upstream resolvers. 

```dhcp
config dnsmasq
    ...
    # Ignore ISP's DNS:
    option noresolv '1'
    # Change /etc/resolv.conf to direct local router processes to use local dnsmasq:
    option localuse '1'
    # Don't forward RFC 1918 private addresses and RFC 6761 top level domains
    option boguspriv '1'
    # Also don't forward these local zones to the upstream resolver:
    # The local domain (e.g. /lan/) is already automatically added
    list server '/internal/'
    list server '/intranet/'
    list server '/private/'
    list server '/workgroup/'
    list server '/10.in-addr.arpa/'
    list server '/16.172.in-addr.arpa/'
    list server '/168.192.in-addr.arpa/'
    list server '/254.169.in-addr.arpa/'
    list server '/d.f.ip6.arpa/'
    # Upstream dnscrypt-proxy resolver to use for queries:
    list server '127.0.0.53'
```

**Note:** dnscrypt-proxy 2.0.36+ with option `block_undelegated = true` already blocks a [larger number of local zones](https://github.com/DNSCrypt/dnscrypt-proxy/blob/master/dnscrypt-proxy/plugin_block_undelegated.go) from reaching upstream resolvers but adding zones here as well is probably more efficient as it allows dnsmasq to handle it before it even reaches dnscrypt-proxy.

Restart `dnsmasq` to switch to the new configuration:
```sh
/etc/init.d/dnsmasq restart
```

Check system log for any errors reported by `dnsmasq`:
```sh
logread -l 100 | grep 127.0.0.53#53
```
It should report this: `daemon.info dnsmasq[PID]: using nameserver 127.0.0.53#53`

## Prevent clients on the local network from using external DNS servers

Create firewall rules for redirecting all requests from `lan` zone clients to the local resolver by adding the following rules into `/etc/config/firewall`:
```firewall
config redirect
    option name 'Divert-DNS, port 53'
    option src 'lan'
    option proto 'tcp'
    option proto 'udp'
    option src_dport '53'
    option dest_port '53'
    option target 'DNAT'

config redirect
    option name 'Divert-DNS, port 853'
    option src 'lan'
    option proto 'tcp'
    option proto 'udp'
    option src_dport '853'
    option dest_port '853'
    option target 'DNAT'

config redirect
    option name 'Divert-DNS, port 5353'
    option src 'lan'
    option proto 'tcp'
    option proto 'udp'
    option src_dport '5353'
    option dest_port '5353'
    option target 'DNAT'
```
And reload Firewall: `/etc/init.d/firewall reload`

**Note:** Alternatively, if you are using the [adblock](https://github.com/openwrt/packages/tree/master/net/adblock/files) package you can enable the `Force Local DNS` option which will create these rules automatically for you.

## Make sure that the files you added are backed up

### Using the LUCI web interface:

In the `System`/`Backup`/`Flash` page, click the `Configuration` tab and add the list of files you uploaded and the automatically generated rc.d symlink to restore its enabled status after a sysupgrade:

```text
/etc/init.d/dnscrypt-proxy
/usr/sbin/dnscrypt-proxy
/etc/rc.d/S18dnscrypt-proxy
```

Configuration files in `/etc/config` are automatically saved already.

### Using the command line:

Edit `/etc/sysupgrade.conf` to add files to be included in backups.

## Verifying the configuration

### Check that you are not using your ISP resolver any more:

```sh
openwrt > dnscrypt-proxy -resolve google.com
```

`Resolver IP` should not belong to your ISP. You can verify whoose network an IP address is on [IPtoASN](https://iptoasn.com).

### Check that processes on the router use `dnsmasq`:

```sh
openwrt > cat /etc/resolv.conf
search lan
nameserver 127.0.0.1
```
The above value for `nameserver` must be `127.0.0.1`, which is the `dnsmasq` server.

**Note**: These entries will only show when dhcp option `localuse` is enabled as instructed above.

### 3rd party DNS tests

The [DNS leak test](https://www.dnsleaktest.com/) and [DNS randomness test](https://www.dns-oarc.net/oarc/services/dnsentropy/) show the actual IP of your DNS server(s).

You should make sure that any reported name or IP is **NOT** associated with the ISP you are using.

If you see the ISP presence in the test results, something is wrong with the configuration, since it's bypassing your DNSCrypt service.

[DNSSEC resolver test](http://dnssec.vs.uni-due.de/) determines whether your DNS resolver validates DNSSEC signatures.

You can also use this site to test both your IPV4 & IPV6 & DNSSEC settings: https://en.internet.nl/connection/