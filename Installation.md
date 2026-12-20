# Installation

## How do I install DNSCrypt?

You can't. Because [DNSCrypt](https://dnscrypt.info/protocol/) is just a specification.

However, that specification has been implemented in software such as [unbound](https://www.unbound.net/), [dnsdist](https://dnsdist.org/), [dnscrypt-wrapper](https://github.com/cofyc/dnscrypt-wrapper), [Simple DNSCrypt](https://github.com/instantsc/SimpleDnsCrypt) and [dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy).

dnscrypt-proxy is a flexible DNS proxy. It runs on your computer or router, and can locally block unwanted content, reveal where your devices are silently sending data to, make applications feel faster by caching DNS responses, and improve security and confidentiality by communicating to upstream DNS servers over secure channels.

### OS-specific instructions

* [Installation on Windows](Installation-Windows)
* [Installation on macOS](Installation-macOS)
* [Installation on Linux](Installation-linux)
* [Installation on pfSense](Installation-pfsense)
* [Installation on Pi-hole](https://docs.pi-hole.net/guides/dns/dnscrypt-proxy/)
* [Installation on OpenWrt / LEDE](Installation-on-OpenWrt)
* [Installation on Synology](https://github.com/SynoCommunity/spksrc/wiki/FAQ-dnscrypt-proxy)
* [Installation on OPNsense](https://github.com/opnsense/docs/blob/master/source/manual/how-tos/dnscrypt-proxy.rst)
* [Installation on EdgeOS](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Installation-on-EdgeOS)

### Graphical front-ends

* [Simple DNSCrypt](https://github.com/instantsc/SimpleDnsCrypt) is a simple management tool to configure dnscrypt-proxy on Windows-based systems.
* [AdGuard Pro](https://adguard.com/) for iOS, Android, macOS and Windows embeds dnscrypt-proxy in a slick user interface.
* [dnscrypt-proxy switcher](https://github.com/jedisct1/bitbar-dnscrypt-proxy-switcher/) is a plugin for Bitbar on macOS, to control dnscrypt-proxy usage from the menu bar.

### Not-graphical front-ends

* [dnscrypt-proxy-android](https://github.com/quindecim/dnscrypt-proxy-android) is a Magisk module for Android. Root required.
* [dnscrypt-proxy-android](https://github.com/Turbolqk/dnscrypt-proxy-android) is an updated & maintained fork of the Android Magisk module.

### Setting up dnscrypt-proxy (general guidelines)

1.  Extract and adjust the configuration file [dnscrypt-proxy.toml](https://github.com/DNSCrypt/dnscrypt-proxy/blob/master/dnscrypt-proxy/example-dnscrypt-proxy.toml) to your needs. In case you started fresh, ensure you back up your modified `dnscrypt-proxy.toml` file.

Note: You can choose a set of preferred servers in the `dnscrypt-proxy.toml` file.

Look for:

```toml
# server_names = ['scaleway-fr', 'google', 'yandex']
```

Change to the servers you would like to use and remove the leading `#`.

Example:

```toml
server_names = ['google', 'cloudflare']
```

When doing this, filters are ignored if you explicitly name the set of resolvers to use `['google', 'cloudflare']`.

Filters are used when the list is empty, which means `all resolvers from configured sources, matching the filters`.

2.  Make sure that nothing else is already listening to port 53 on your system and run (in a console with elevated privileges on Windows) the `dnscrypt-proxy` application.

Change your DNS settings to the configured IP address and check that everything works as expected.

```sh
./dnscrypt-proxy -resolve example.com
```

should return one of the chosen DNS servers instead of your ISP's resolver.

3.  Register as a system service.

### Verification of downloaded files

Pre-compiled binaries can be verified with [Minisign](https://jedisct1.github.io/minisign/).

Starting with version 2.1.22, archives are signed twice.

The `.minisig2` file contains a post-quantum signature, which requires Minisign 2.0 or later.

The `.minisig` file contains a signature made with the previous key, which any version of Minisign can check.

Older releases only have a `.minisig` file, so use the previous key for them.

Run `minisign -v` to see which version you have, then download the matching signature file into the same directory as the archive.

With Minisign 2.0 or later, use the new key:

(warning: long line, that may require horizontal scrolling if you use a large font. Make sure to copy the whole of it; the last characters are `cgo`)

```sh
minisign -Vm dnscrypt-proxy-*.tar.gz -P U0xEFacXPpRifXgj4wjpv5ao9T5cdkYn9jzCY+GVFEjphrXWXgBARcgo
```

Minisign picks the `.minisig2` file next to the archive on its own.

If it reports `Unsupported signature algorithm`, your version of Minisign is too old.

Upgrade it, or use the previous key instead (the last characters are `jB5`):

```sh
minisign -Vm dnscrypt-proxy-*.tar.gz -P RWTk1xXqcTODeYttYMCMLo0YJHaFEHn7a3akqHlb/7QvIQXHVPxKbjB5
```

On Windows, macOS and Android, archives are ZIP files, not `.tar.gz` files, so use `dnscrypt-proxy-*.zip` in the commands above.

The previous public key can also be obtained using a (DNSSEC-signed) DNS query:

```sh
dig txt dnscrypt-proxy.key.dnscrypt.info.
```

### Storing the application and its configuration in different directories

This approach is feasible. However, the developers chose to keep them together for simplicity.

If you do decide to store them separately, you must specify the configuration file using an absolute path with the `-config` option when running any command that requires the configuration file but is not located in the current directory.

The subordinate files (such as allow/block lists, source/log files, and so on) use relative paths based on the location of the [dnscrypt-proxy.toml](https://github.com/DNSCrypt/dnscrypt-proxy/blob/master/dnscrypt-proxy/example-dnscrypt-proxy.toml) file.

### Upgrading

Assuming that the official package from this repository was installed, here's how to upgrade to a new version:

1. Check the change log for configuration files that need to be updated. When in doubt, start over from the example configuration files.
2. Check that the new version can properly load the old configuration files:
   `/path/to/new/dnscrypt-proxy -config /path/to/old/dnscrypt-proxy.toml -check` (it shouldn't print any error)
3. Replace the old `dnscrypt-proxy` file with the new one.
4. Restart the service.
