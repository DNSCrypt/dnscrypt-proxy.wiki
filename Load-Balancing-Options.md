# Load Balancing

`dnscrypt-proxy` comes with a load balancing algorithm. It will send consecutive DNS queries to different DNS servers randomly chosen from a sorted (from fastest to slowest) set of a chosen size. The size of that set is what you can choose in the configuration file with the `lb_strategy` parameter. A server will be chosen randomly among the N fastest servers in your list of servers (or if you are not specifically choosing servers with the `server_names` parameter, among the N fastest servers from all servers that match your requirements.)

## One Resolver Per Query

Load balancing selects one resolver for each outgoing, uncached DNS query. It does not send copies of the same query to two or more resolvers concurrently and return the first response.

If an exchange with the selected resolver fails or times out, the same query is not automatically retried with another resolver. A subsequent client retry is a new query and can be assigned to a different resolver according to the selected `lb_strategy`.

Sending every query to multiple resolvers in parallel would multiply their workload and operating costs while discarding all but one of the responses. The small latency reduction this might provide to an individual client would not make a practical difference in most cases. At scale, the extra traffic would instead increase resolver load, cost, and global latency, degrading the service for everyone.

## How The List Of Servers Is Populated

When `dnscrypt-proxy`:

* Starts
* Each time the server certificates (for DNSCrypt servers) are retrieved/validated (every `cert_refresh_delay` minutes, 60 minutes minimum)
* Each time the list of servers is retrieved (every `refresh_delay` hours)

It calculates an initial RTT (Round-Trip Time) estimation for each resolver (for DoH servers, two initial test queries are made to measure latency with a reused connection). For DoH/ODoH/DoOH servers, the latency is computed by sending a query for the name servers of the root zone, which is always cached by resolvers. For DNSCrypt/Anonymized DNSCrypt, the latency is measured when retrieving the certificates (which also doesn't need the resolver to wait for upstream servers).

The list is then sorted from fastest to slowest resolver.

## How the servers are sorted

`dnscrypt-proxy` keeps the list of servers sorted at all times.

Each time a query is made to a server, the time it takes is used to adjust how fast `dnscrypt-proxy` thinks that the server is, using an exponentially weighted moving average. If the newly adjusted RTT of the resolver that was just used happens to be bigger (slower) than a randomly chosen candidate from the list of all servers, then these entries are swapped.

Over time, every server gets compared to all other servers and the list is progressively kept sorted. Slow servers will probably never compare favorably with the fast servers and will remain at the bottom of the list. Since response times vary appreciably even for the same server, especially as DNS servers need to query other servers to resolve domains when they are not in the cache, the servers at the top of the list might move around as time goes by even if they are close to you.

## Load-balancing options

So, the servers are sorted from quickest to slowest. The load balancing is done using that list. You have a choice of 6 different ranges/sets from which to choose the server that will next be queried. The server is chosen randomly inside that set. The 6 possible values of the `lb_strategy` parameter are:

* `first` (always pick the fastest server in the list)
* `p2` (randomly choose between the top 2 fastest servers)
* `ph` (randomly choose between the top fastest half of all servers)
* `p<n>`: Randomly choose from fastest n servers (e.g., 'p3' for fastest 3).
* `wp2` (weighted Power of Two - selects the better performing server from two random candidates based on real-time RTT and success rates)
* `random` (randomly choose from all servers)

This setting is a string, so you use `lb_strategy = 'wp2'` in the configuration file.

The default strategy is `wp2`, so `dnscrypt-proxy` will select one of two randomly chosen servers and compare their performance. The server with the better real-time round trip time (RTT) and success rates will be selected. Additionally, if any randomly chosen server performs faster than the server that was just queried, it will move up in the list. This mechanism applies to all strategies.

## Notes

If you enable logging and have a look at the `dnscrypt-proxy` log, you will see the response times of all your servers when the proxy starts. You should notice that only a few servers are very fast for you, with the majority being appreciably slower.

What this means is that if you have a relatively large list of random servers from around the world, and you choose the `ph` strategy, some of your queries will probably end-up using slower servers; `p2` is probably the best strategy to use.

However, `ph` would be pretty good if you were choosing regular DNS servers, since there are thousands of those and many would be very fast for you (you can easily find 50 fast servers for any location in North-America).
