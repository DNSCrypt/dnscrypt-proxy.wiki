# Checking that your DNS traffic is encrypted and authenticated

Once everything has been set up, here are a couple of options to verify that your DNS traffic is actually encrypted and authenticated:

For these tests to be relevant, `dnscrypt-proxy` (usually `127.0.0.1`) should be the only resolver configured on your system.

## Stop or pause the proxy

On Unix systems the following commands will pause the proxy:

```sh
pkill -STOP dnscrypt-proxy
```

If applications, including web browsers, cannot resolve DNS names any longer, it probably means that all your DNS traffic was going through the proxy, and was therefore encrypted and authenticated.

To resume execution, use the following command:

```sh
pkill -CONT dnscrypt-proxy
```

On Windows systems, the service can be stopped and restarted with the `service-uninstall.bat` and `service-start.bat` scripts, or by using Task Manager.

## Block a domain

Add a [filter](Filters) to block a name that is very likely to resolve under normal circumstances.

If you can't access it anymore, it means that your DNS traffic is using the proxy and is therefore encrypted. If you still can, make sure to flush your DNS caches and restart the dnscrypt-proxy service.

## Enable query logging

Enable [query logging](Logging), use your device normally, and check that the log file gets filled by queries you just made.

## Using traffic capture

The command-line tool `tcpdump` can be used to see if there is outgoing non-encrypted traffic:

```sh
sudo tcpdump -n dst port 53 and \
  'not dst net (::1 or 10 or 127 or 172.16/12 or 192.168/16)'
```

## Using 3rd party tools

The [dnsleaktest.com](https://www.dnsleaktest.com/) is a popular website to check what DNS resolvers you may be using.

Note that it will only check the configuration of your web browser. Other software may be using a different DNS configuration.
An HTTP proxy can also cause this test to return incorrect results.

Below, there is an example of the Extended test, with two configured resolvers:

| IP             | Hostname                   | ISP                                  | Country             |
| -------------- | -------------------------- | ------------------------------------ | ------------------- |
| 212.47.228.136 | scaleway-fr.dnscrypt.info. | Scaleway                             | France              |
| 130.59.118.147 | kirby.switch.ch.           | Swiss Education and Research Network | Zurich, Switzerland |

## DNS leak traps

"DNS leak" is a misleading phrase, making people nervous if they didn't correctly understand it.

It only occurs with the context that users are using a VPN or encrypted proxy. Read https://en.wikipedia.org/wiki/DNS_leak first.

For proxy/VPN users, the first thing is you are using a proxy/VPN to visit websites, obviously.

Fundamental factors:

1. there will always be a DNS resolver that knows who (IP) is querying what (server name),
2. you would expect it to provide you with a quick or nearby IP address,
3. the website always knows who (IP) is querying what (target IP, hostname, and resources), and it can check whether the IP you connect to is the expected one based on your proxy IP.

So, what's important is who this DNS resolver is. **Keeping DNS queries at the same exit node as the proxy which directly connects to the target website**, will make it most likely that you are the exit node. It is critical when you are using a proxy/VPN!

Do not use side-loaded DNS for proxies, only if you know what you are  doing!
