--------------------------------------------------------------------------------------------------------

You can choose a set of preferred servers in the dnscrypt-proxy.toml file here:
```
##################################
#         Global settings        #
##################################

## List of servers to use
## If this line is commented, all registered servers matching the require_* filters
## will be used
## The proxy will automatically pick the fastest, working servers from the list.
## Remove the leading # first to enable this; lines starting with # are ignored.

# server_names = ['scaleway-fr', 'google', 'yandex']
```
Remove the leading `#` and edit `['scaleway-fr', 'google', 'yandex']` to a server or servers you would like.

Example: 
`server_names = ['google', 'cisco-ipv6']`

List of servers can be found here: [public-resolvers.md](https://download.dnscrypt.info/dnscrypt-resolvers/v2/public-resolvers.md)

--------------------------------------------------------------------------------------------------------

To use `ipv4` servers or/and `ipv6` servers you need to change:

```
# Use servers reachable over IPv4
ipv4_servers = true

# Use servers reachable over IPv6 -- Do not enable if you don't have IPv6 connectivity
ipv6_servers = false
```
Example:
If you want ipv6 only servers change `ipv4_servers = true` to `ipv4_servers = false` and change `ipv6_servers = false` to `ipv6_servers = true`

If you want both `ipv4` and `ipv6` change both to `true`

--------------------------------------------------------------------------------------------------------

Changing `Remote lists of available servers`

```
#########################
#        Servers        #
#########################

## Remote lists of available servers
## Multiple sources can be used simultaneously, but every source
## requires a dedicated cache file.
##
## Refer to the documentation for URLs of public sources.
##
## A prefix can be prepended to server names in order to
## avoid collisions if different sources share the same for
## different servers. In that case, names listed in `server_names`
## must include the prefixes.

[sources]

  ## An example of a remote source

  [sources.'public-resolvers']
  url = 'https://download.dnscrypt.info/resolvers-list/v2/public-resolvers.md'
  cache_file = 'public-resolvers.md'
  minisign_key = 'RWQf6LRCGA9i53mlYecO4IzT51TGPpvWucNSCh1CBM0QTaLn73Y7GFO3'
  refresh_delay = 72
  prefix = ''
```
Example: The default `sources` is [public-resolvers.md](https://download.dnscrypt.info/resolvers-list/v2/public-resolvers.md) if you would like to change it to [opennic.md](https://download.dnscrypt.info/dnscrypt-resolvers/v2/opennic.md) change:

```
[sources.'public-resolvers']
  url = 'https://download.dnscrypt.info/resolvers-list/v2/public-resolvers.md'
  cache_file = 'public-resolvers.md'
  minisign_key = 'RWQf6LRCGA9i53mlYecO4IzT51TGPpvWucNSCh1CBM0QTaLn73Y7GFO3'
```

To

```
[sources.'opennic']
    url = 'http://download.dnscrypt.info/resolvers-list/v2/opennic.md'
    minisign_key = 'RWQf6LRCGA9i53mlYecO4IzT51TGPpvWucNSCh1CBM0QTaLn73Y7GFO3'
    cache_file = 'opennic.md'
```
--------------------------------------------------------------------------------------------------------

More will be added feel free to add more.