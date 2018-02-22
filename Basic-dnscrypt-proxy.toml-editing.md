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

More will be added feel free to add more.