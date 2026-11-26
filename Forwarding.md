# Forwarding

Maybe some domain names must be sent to an internal DNS server to be resolved.

Maybe you'd like queries for your local domain to go to your router, and not to an upstream DNS resolver. By doing so, names of your local online devices can be found.

This also prevents internal names from being sent to 3rd party servers.

While all the DNS traffic is usually meant to be sent to secure channels, you can add "exceptions" that will be sent, unencrypted, as regular DNS queries, to specific hosts.

This is the purpose of the `forwarding_rules` parameter:

```toml
forwarding_rules = 'forwarding-rules.txt'
```

This loads a file named `forwarding-rules.txt` with a set of rules with the following syntax:

```text
example.com 192.168.2.44
example.net 114.114.114.114
```

Here, queries for `example.com` and `example.net` or any of their subdomains will not go through DNSCrypt or DNS-over-HTTPS. They will be exceptions, sent using regular DNS, to other DNS servers: `192.168.2.44` and `114.114.114.114`.

This is different from [cloaking](Cloaking): the IP address is the IP address of a DNS resolver, not the IP address returned to the client.

Patterns are not supported. Suffix-matching is always done: `www.example.com` will go to `192.168.2.44` in the example above.

Multiple comma-separated IP addresses can be specified:

```text
example.com 192.168.2.1,192.168.2.2
```

Each query is sent to one of them, picked at random.

## Forwarding through the configured proxy

Selected forwarding rules can use the SOCKS proxy configured by the top-level
`proxy` option. Configure the proxy and forwarding rules in
`dnscrypt-proxy.toml`:

```toml
proxy = 'socks5://10.0.0.3:1080'
forwarding_rules = 'forwarding-rules.txt'
```

Then prefix the complete server list with the case-sensitive `$PROXY:` marker:

```text
example.com $PROXY:8.8.8.8,9.9.9.9
```

The marker applies to every server on the line. The selected DNS server is
reached through the configured proxy using regular DNS-over-TCP. This does not
turn the forwarded connection into DNSCrypt or DNS-over-HTTPS, and SOCKS does
not encrypt DNS traffic by itself. Rules without `$PROXY:` retain their normal
direct-forwarding behavior.

Only explicit DNS server IP addresses can follow `$PROXY:`. It cannot be
combined with `$BOOTSTRAP`, `$DHCP`, or `$RESOLVCONF:`. A proxied rule is
rejected when the `proxy` option is missing or when the rule contains no valid
server address.

Forwarding can help encrypted DNS and services that are incompatible with encrypted DNS play well with each other.

But most people may want to only redirect their local domain (for example `.localdomain` or `.lan`) to their router IP address.

It will apply the first rule (although it may be not the most accurate) which matches the query. If you have several groups of forwarding rules used together, put the prior one in the front.

## Forwarding reverse queries

A rule such as

```text
lan 192.168.1.1
```

will forward any queries within the local `.lan` zone to `192.168.1.1`, presumably, the router.

For example, the IP address of `printer.lan` cannot be resolved by public resolvers, but the router may know about it.

Similarly, the router knows that `192.168.1.7` (or whatever the printer IP address is) is the IP address of `printer.lan`. But a specific rule is required for dnscrypt-proxy to ask the router to resolve names for IP addresses within the local network ("reverse queries").

The rules should use the `.in-addr.arpa` zone:

```text
# Resolve names of IP addresses in 10.* using the router 192.168.1.1
10.in-addr.arpa 192.168.1.1

# Resolve names of IP addresses in 192.* using the router 192.168.1.1
192.in-addr.arpa 192.168.1.1

# Resolve names of IP addresses in 169.254.* using the router 192.168.1.1
# Note that address components are in reverse order
254.169.in-addr.arpa 192.168.1.1
```

## Forwarding to the bootstrap resolvers

As an alternative to an IP address, the special keyword `$BOOTSTRAP` can be used in order to forward to the bootstrap resolvers:

```text
example.com  $BOOTSTRAP
example2.com 192.168.1.0,192.168.1.1,$BOOTSTRAP
```

## Forwarding to the default local DNS server

As an alternative to an IP address, the special keyword `$DHCP` can be used in order to forward to the DNS resolvers provided by the DHCP server:

```text
example.com  $DHCP
example2.com 192.168.1.0,$DHCP,$BOOTSTRAP
```

## When a server doesn't answer

Servers in a rule are tried from left to right:

```text
example.com 192.168.1.1,$BOOTSTRAP
```

If `192.168.1.1` doesn't respond, or says the name doesn't exist, the bootstrap resolvers are asked instead.

The last server on the line always has the final word.
If it doesn't respond either, the query fails, and the application can try again later.

An earlier "this name doesn't exist" answer is not used, because that server may simply not know about the name.

When several IP addresses are listed, they act as a single server: one of them is picked at random for each query.

## Forwarding and caching

Routers usually have their own DNS cache. But most importantly, they also act as DHCP servers, keeping track of all the devices on the local network.

As soon as a new device joins the network, the router adds it to its DNS records for the local zone. As soon as a DHCP lease expires, the relevant device names disappear from the local DNS zone.

For this reason, zones forwarded by `dnscrypt-proxy` are intentionally *never* cached by the proxy, leaving the router the only authority about what devices are active on the local network. This ensures that local devices can be immediately used when they get online, and protects against negative caching attacks.

# [Load-balancing options](Load-Balancing-Options)
