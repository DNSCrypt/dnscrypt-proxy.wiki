
hello,

i give you a simple toml file for you to begin with Dnscrypt proxy2

You just to download the file and replace those in the app folder by this.

You can verify what in by editing in .txt the doc.
[toml file](https://mega.nz/#!6V8kGQbA!eYhiSV7OSYozJfrtKZGVhXdzfeBRx4X55IQB7ZBtxyA)

whta's in and exemple:

listen_addresses = ['127.0.0.1:53']
max_clients = 25
ipv4_servers = true
ipv6_servers = false
dnscrypt_servers = true
doh_servers = false
require_dnssec = true
require_nolog = true
require_nofilter = true
force_tcp = false
timeout = 2500
cert_refresh_delay = 240
fallback_resolver = '84.200.70.40:53'
ignore_system_dns = false
block_ipv6 = true
cache = false
cache_size = 256
cache_min_ttl = 600
cache_max_ttl = 14400
cache_neg_ttl = 60
lb_strategy ='random'
[static]
[static.'server-name']
stamp = 'sdns://exempleAQcAAAAAAAAAEjEzOS41OS4yMDAuMTE2OjQ0MyAmJwT-OXZ9NntZ2eu_HtZeXARhCdiAynbBYcu6bArCdxsyLmRuc2NyeXB0LWNlcnQuZG5zY3J5cHQudWsexemple'
[static.'server-name2']
stamp = 'sdns://exemple2AQcAAAAAAAAADjk0LjE5OS4yMTMuMTcyIGBM5f1Wb-7SLs4vAJ7gc4hyFSmM5OOLWOvI3Hu5gRVOGzIuZG5zY3J5cHQtY2VydC5kbnNjcnlwdC5tZQexemple2'
...


European dnscrypt v2 server list for toml file:
https://github.com/jedisct1/dnscrypt-proxy/wiki/European-DNS-resolvers-dnscrypt-v2---ipv4
