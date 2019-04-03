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

to:

```toml
listen_addresses = ['127.0.0.1:53', '192.168.1.1:53']
```

Replace `192.168.1.1` with the LAN IP address of the router if you are using a different one.

In order for local host names (`.lan`) to be resolved, also change

```toml
# forwarding_rules = 'forwarding-rules.txt'
```

to

```
forwarding_rules = 'forwarding-rules.txt'
```

## Install the files on the router

Use `scp` to copy:

* `dnscrypt-proxy` to `/usr/sbin/`
* The modified `dnscrypt-proxy.toml` file to `/etc/config/`
* [This `init.d` file](https://raw.githubusercontent.com/etam/DNS-over-HTTPS-for-OpenWRT/master/dnscrypt-proxy) by @etam saved as `/etc/init.d/dnscrypt-proxy`.
* The following content as `/etc/config/forwarding-rules.txt`:

```text
lan 127.0.0.1:52
10.in-addr.arpa 127.0.0.1:52
192.in-addr.arpa 127.0.0.1:52
254.169.in-addr.arpa 127.0.0.1:52
```

If your local domain is not `.lan`, or if you have more, change/add them accordingly in the above file.

Then use `ssh` to log on the router and type:

```sh
chmod +x /usr/sbin/dnscrypt-proxy
chmod +x /etc/init.d/dnscrypt-proxy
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

Looks good?

So, edit `/etc/dnsmasq.conf` to add the following line at the beginning:

```
port=52
```

Start `dnscrypt-proxy` for real, as well as `dnsmasq` with the new configuration:

```sh
/etc/init.d/dnsmasq stop
/etc/init.d/dnscrypt-proxy enable
/etc/init.d/dnscrypt-proxy start
/etc/init.d/dnsmasq start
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