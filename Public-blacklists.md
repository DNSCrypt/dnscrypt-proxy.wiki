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

## dnscrypt-lists

https://github.com/zeffy/dnscrypt-lists

A selection of lists plus a PowerShell script to combine them together

- Script can be configured to generate any kind of list (host names, ip, time restricted), from any kind of source (via regular expressions).
- By default it is configured to:
    - Make blacklist by aggregating various sources from around the web, in addition to some custom lists.
    - Make whitelist which contains Windows Update hosts from crazy-max's WindowsSpyBlocker project, in addition to some custom lists.
- Automatically removes redundant rules to reduce list file size.

Updated weekly and maintained by [zeffy](https://github.com/zeffy)

## WindowsSpyBlocker

https://github.com/crazy-max/WindowsSpyBlocker/tree/master/data/dnscrypt

A set of blacklist rules to block Windows telemetry.

Updated monthly and maintained by [crazy-max](https://github.com/crazy-max).

## jfoboss dnscrypt-domain-blacklists

https://github.com/jfoboss/dnscrypt-domain-blacklists

Default domains-blacklist.conf with enabled RU AdList.

## notracking/hosts-blocklists

https://github.com/notracking/hosts-blocklists/tree/master/dnscrypt-proxy

Blocklist from actively maintained sources and automatically updated, cleaned, optimized and moderated on a daily basis. 

