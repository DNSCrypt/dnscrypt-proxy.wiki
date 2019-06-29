After you have registered at vultr.com and successfully logged in.
Click on **Deploy New Server**.

Then you have to select the location of your server.
In this example I choose: **Frankfurt**

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/step1.PNG)

Select Server Type: **Application** -> **Docker** -> **Cent OS 7**

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/step2.PNG)

The 5$ variant is quite sufficient

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/step3.PNG)

**Add the following startscript (type Boot):** [dnscrypt_install.sh](https://gist.githubusercontent.com/bitbeans/89c0b430f48a35cd39164aaa07fc15f2/raw/17040e10d7d422c2a8f7e43156af83bb80d5c384/dnscrypt_install.sh)

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/script.PNG)

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/step4.PNG)

Choose a server name and click on **Deploy Now**

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/step5.PNG)

**Note: This name will automatically be the name of your resolver**

**The server will restart after a few minutes.**
**Go have a cup of coffee and wait 5 - 10 minutes!**

Log in via SSH (the IP address can be found in the vultr. com web interface).

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/final.PNG)

You can find your stamp (and all other keys) here: `cat /root/keys/provider-info.txt`

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/final2.PNG)


Firewall rules can be found here: `/etc/sysconfig/iptables`

Replace the content of that file with the following lines (or [download them here](https://gist.githubusercontent.com/jedisct1/ee059b8ad2b84e404e639738c4c9eaa6/raw/b31ddba9dbf0c7fd8ec6299c858614d8d24776b1/iptables)):

```text
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
-A INPUT -p icmp -j ACCEPT

-A INPUT -p udp --dport 443 -j ACCEPT
-A INPUT -p tcp --dport 443 -j ACCEPT
-A INPUT -s 127.0.0.1 -j ACCEPT

-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT

-A INPUT -j REJECT --reject-with icmp-host-prohibited
-A FORWARD -j REJECT --reject-with icmp-host-prohibited

COMMIT
```

Reload the firewall rules: `systemctl reload iptables`

Enjoy :)

