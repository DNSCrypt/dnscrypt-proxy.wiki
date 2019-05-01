# Automatic Update For Linux
The script below will check to see if dnscrypt-proxy needs updating by comparing the installed version with the latest git version.

If the installed version is older, then the script will update to the newest version.

Tested on: Ubuntu 18.04 and Debian 9

## Requirements
This script requires dnscrypt-proxy to be installed as a service using,`./dnscrypt-proxy -service install` and for dnscrypt-proxy to be installed in the directory `/opt/dnscrypt-proxy` and for the configuration file to be named `dnscrypt-proxy.toml`.

If dnscrypt-proxy is not run as root then, change `chown root:root -R /opt/dnscrypt-proxy` to the user dnscrypt-proxy is run as.

## Configuration
Initially make sure all the above requirements are met.

Then to get this script to automatically run add this as a cron job under root using `crontab -e` but, change the file path to the file path the script is saved.
`0 */12 * * * /path/to/script.sh`

Remember to make the script executable.

```bash
chmod +x /path/to/script.sh
```

Also, this script needs to be run as root.

```bash

#!/usr/bin/env bash

Update() {
	cd /opt/dnscrypt-proxy
	mv dnscrypt-proxy.toml /opt/
	cd /opt
	curl -L -O $( curl -s https://api.github.com/repos/jedisct1/dnscrypt-proxy/releases | grep dnscrypt-proxy-linux_x86_64- | grep browser_download_url | head -1 | cut -d \" -f 4 )
	service dnscrypt-proxy stop
	rm -rf /opt/dnscrypt-proxy
	tar -xvzf dnscrypt-proxy-linux_x86_64-*.tar.gz
	cd linux-x86_64
	mkdir /opt/dnscrypt-proxy
	mv * /opt/dnscrypt-proxy
	mv -f /opt/dnscrypt-proxy.toml /opt/dnscrypt-proxy
	chown root:root -R /opt/dnscrypt-proxy
	chmod 1775 -R /opt/dnscrypt-proxy
	cp -f /etc/resolv.conf /etc/resolv.conf.backup
	cd /opt
	rm -rf dnscrypt-proxy-linux_x86_*
	rm -rf linux-x86_64
	service dnscrypt-proxy start
	service dnscrypt-proxy status
}

lversion() {
	cd /opt/dnscrypt-proxy
	./dnscrypt-proxy -version
}

rmersion() {
	curl -s https://api.github.com/repos/jedisct1/dnscrypt-proxy/releases | grep "tag_name" | head -1 | cut -d \" -f 4
}

echo locally installed
lversion

echo remote git version
rmersion

if (( rmersion > lversion )); then 
	echo Updating && Update
else
	echo No Update Needed
fi
```