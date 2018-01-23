The easiest way to run your own server is probably to use the [unbound-dnscrypt-server docker image](https://github.com/jedisct1/dnscrypt-server-docker).

Here is how to get from zero to a full working server in less than 10 minutes.

The following procedure was made on a [Scaleway](https://www.scaleway.com/) server, but they can be easily adapted to other cloud providers.

## Get a VPS or a cheap bare-metal server

You don't need an expensive, beefy server. A common belief is that a public DNS resolver needs a lot of memory. But the cache hit ratio doesn't increase linearly with the cache size. There are little practical benefits in having more than 1 GB RAM in a caching resolver.

I chose a Scaleway VC1S. For Eur 2.99 (~ $3.67) a month, this gets you unlimited bandwidth, 2 GB RAM, and way more CPU power that you will ever need run a typical public DNS cache.

![1](https://raw.githubusercontent.com/jedisct1/dnscrypt-server-docker/doc/assets/1.jpg)

I then chose "Docker" as an image, and made sure that "allocate a public IP" was checked.

1 minute later, the host was up and running, my public IP was allocated, and I could ssh to it right away.

![2](https://raw.githubusercontent.com/jedisct1/dnscrypt-server-docker/doc/assets/2.jpg)