# Installation on OpenWrt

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

to:

```toml
listen_addresses = ['127.0.0.53:60053']
```

## Install the files on the router

Use `scp` to copy:

* `dnscrypt-proxy` to `/usr/sbin/`
* The modified `dnscrypt-proxy.toml` file to `/etc/config/`
* [This `init.d` file](https://github.com/etam/DNS-over-HTTPS-for-OpenWRT/blob/master/dnscrypt-proxy) by @etam saved as `/etc/init.d/dnscrypt-proxy`.

Then use `ssh` to log on the router and type:

```sh
chmod +x /usr/sbin/dnscrypt-proxy /etc/init.d/dnscrypt-proxy
```
## Install the ca-bundle package on the router

The ca-bundle package is not installed by default in OpenWRT/LEDE, which will cause issues if not installed. 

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

## Make the proxy the effective DNS resolver

### Using the command line:

Edit section `config dnsmasq` in file `/etc/config/dhcp` to remove the following line:

```text
option resolvfile '/tmp/resolv.conf.auto'
```

And replace it with the following line:

```text
list server '127.0.0.53#60053'
```

## Optional: Add fallback DNS servers

In addition to `127.0.0.53`, you may want to enter the IP address of a backup DNS server to be used when the proxy (or its secure upstream resolver) is unavailable. For example you can use `1.0.0.1` or `9.9.9.9` as fallback servers. To add additional servers you may add multiple `list server` lines under `config dnsmasq` in `/etc/config/dhcp` like so:
```text
list server '127.0.0.53#60053'
list server '1.0.0.1'
list server '9.9.9.9'
```

Warning: By default [dnsmasq](http://www.thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html) will query in parallel all DNS servers specified. To only query the fallback DNS servers when the preferred, secure DNS, is unreachable, make sure you set the `strictorder` option in the `config dnsmasq` section in `/etc/config/dhcp` like so: `option strictorder '1'`.

## Restart dnsmasq

```sh
/etc/init.d/dnsmasq restart
```

## Check that your queries are using the proxy:

```sh
dnscrypt-proxy -resolve google.com
```

## Make sure that the files you added are backuped

### Using the LUCI web interface:

In the `System`/`Backup/Flash` page, click the `Configuration` tab and add the files you uploaded to the list:

```text
/etc/init.d/dnscrypt-proxy
/usr/sbin/dnscrypt-proxy
```

Configuration files in `/etc/config` are automatically saved already.

### Using the command line:

Edit `/etc/sysupgrade.conf` to add files to be included in backups.