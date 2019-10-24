# Public blacklists and other presets for DNSCrypt-Proxy

These lists can be used as [filters](Filters).

## generate-domains-blacklist.py

The `dnscrypt-proxy` source code includes a tool to fetch lists from remote locations, aggregate and optimized them, to finally build a clean blacklist that can be used with `dnscrypt-proxy`.

This script is written in Python and is located in the [`utils/generate-domains-blacklists`](https://github.com/jedisct1/dnscrypt-proxy/tree/master/utils/generate-domains-blacklists) directory.

Edit `domains-blacklist.conf`, `domains-whitelist.txt`, `domains-time-restricted.txt` and `domains-blacklist-local-additions.txt` according to your needs, and run this script to produce the final output.

It can be run as a cron job.

## mybase

https://download.dnscrypt.info/blacklists/domains/

A domain-based blacklist made by aggregating multiple public feeds. Blocks trackers, ads and malware.

Made using the above `generate-domains-blacklist.py` script with the default configuration.

Updated daily and maintained by [Frank Denis](https://github.com/jedisct1).

## zmni AdHosts

https://github.com/zmni/AdHosts

Host and domain name based blocklist specifically designed for use with `dnscrypt-proxy` and `ublock-origin`.
It makes full use of `dnscrypt-proxy` capability to block entire domains such as `*.doubleclick.net`. This reduces the chance of missing any new subdomains and significantly reduces the size of the blocklists.

Use `domains.txt` and `hostnames.txt` from `notracking/hosts-blocklists` as the source dependency.

## dnscrypt-proxy-config

https://github.com/CNMan/dnscrypt-proxy-config

An extensive and constantly updated set of blacklists, forwarding and cloaking rules for Chinese users.

Maintained by [CNMan](https://github.com/CNMan).

## DNSCrypt-Proxy v2 Blacklist Filter

https://github.com/CHEF-KOCH/dnscrypt-proxy-blacklist-filter

A regexp blacklist filter and IP filter list for dnscrypt-proxy v2.

Updated monthly and maintained by [CHEF-KOCH](https://github.com/CHEF-KOCH).

## DNSCrypt blocking additions

https://github.com/zeffy/dnscrypt-blocking-additions

A selection of lists plus a tool to combine them together

* License validation hosts for various software.
* Hosts related to various video game anti-cheat software.
* Other hosts that don't fit into either of the above files.
* List of various hosts files from around the web.
* Local blacklist additions.
* List of various hosts files that you want to exclude from the blacklist. Currently contains a list of known Windows Update hosts from crazy-max's WindowsSpyBlocker project.
* List of exclusions to filter out more zealous hosts lists so less things break.

Maintained by [zeffy](https://github.com/zeffy)

## WindowsSpyBlocker

https://github.com/crazy-max/WindowsSpyBlocker/tree/master/data/dnscrypt

A set of blacklist rules to block Windows telemetry.

Updated monthly and maintained by [crazy-max](https://github.com/crazy-max).

## jfoboss dnscrypt-domain-blacklists

https://github.com/jfoboss/dnscrypt-domain-blacklists

Default domains-blacklist.conf with enabled RU AdList.