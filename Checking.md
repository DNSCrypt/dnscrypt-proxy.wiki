# Checking that your DNS traffic is encrypted and authenticated

Once everything has been setup, if you want to verify that your DNS traffic is actually encrypted and authenticated, here are a couple things you can try:

## Stop or pause the proxy

On Unix systems, the following command will pause the proxy:

```sh
pkill -STOP dnscrypt-proxy
```

If applications cannot resolve anything any more, it probably means that all your DNS traffic was going through the proxy, and was therefore encrypted and authenticated.

To resume execution, use the following command:

```sh
pkill -CONT dnscrypt-proxy
```

Alternatively, you can completely stop and restart it.

On Windows systems, you can stop/start the service.

## Block a domain

Add a [filter](Filters) to block a name that is very likely to resolve under normal circumstances.

If you can't access it any more, it means that your DNS traffic is using the proxy, and is therefore encrypted. If you still do, then make sure to flush your DNS cache and restart dnscrypt-proxy service.

## Enable query logging

Enable [query logging](Logging), use your device normally, and check that the log file gets filled by queries you just made.

## Use third-party tools

Given a dns proxy server/router with two interfaces eth0 (WAN) and eth1 (Private), and dnscrypt-proxy running on eth1 subnet, you can install and use ```tcpdump``` command line packet capture and analyze utility to listen on the outgoing traffic (eth0 (WAN)) for udp port 53 traffic.

```
> sudo tcpdump -i eth0 udp port 53
```

Do a test from a machine (using the dnscrypt-proxy for dns queries) with either ```dig``` or ```nslookup``` utilities. If everything is configured correctly, your query will be answered but ```tcpdump``` utility will NOT report any outfoing traffic.