After you have registered at vultr. com and successfully logged in.
Click on **Deploy New Server**.

Then you have to select the location of your server.
In this example I choose: **Frankfurt**

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/step1.PNG)

Select Server Type: **Application** -> **Docker**

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/step2.PNG)

The 5$ variant is quite sufficient

![](https://raw.githubusercontent.com/bitbeans/docs/master/img/vultr.com/step3.PNG)

**Add the following startscript (type Boot):** [dnscrypt_install.sh](https://gist.githubusercontent.com/bitbeans/89c0b430f48a35cd39164aaa07fc15f2/raw/9fa59875891fc3b5830f6aa4dab9bc7f692c7df8/dnscrypt_install.sh)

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

enjoy :)