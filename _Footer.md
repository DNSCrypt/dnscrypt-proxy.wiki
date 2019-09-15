In case having issues resolving dns after a reboot, you need to add:
/pool.ntp.org/208.67.222.222

to the bottom of the config dnsmasq section of the dhcp file, which can be done by putting it at the end of section written in this guide. This will allow dnscrypt-proxy to be bypass for this address in return allowing dns to be resolved through it upon reboots.

During the guide when it has you edit dhcp configuration file in /etc/config/dhcp with this:
config dnsmasq
    ...
    # Ignore ISP's DNS:
    option noresolv '1'
    # Change /etc/resolv.conf to direct local router processes to use local dnsmasq:
    option localuse '1'
    list server '127.0.0.53'

it should look like this:

config dnsmasq
    ...
    # Ignore ISP's DNS:
    option noresolv '1'
    # Change /etc/resolv.conf to direct local router processes to use local dnsmasq:
    option localuse '1'
    list server '127.0.0.53'
    /pool.ntp.org/208.67.222.222