# Installing dnscrypt-proxy on macOS

## Overview

### Step 1: Get a root shell

Launch the `Terminal.app` app to get a command-line prompt, then type the following command to get a root shell:

```sh
sudo -s
```

_You may have to enter your system password here. Terminal will change to a new prompt (i.e. bash-3.2#)_


### Step 2: Download and run dnscrypt-proxy

Download dnscrypt-proxy here: [dnscrypt-proxy binaries](https://github.com/jedisct1/dnscrypt-proxy/releases/latest).

Be sure to download the macOS version, `dnscrypt-proxy-macos-*.tar.gz` is the one you need.

Download this file and extract it wherever you want. In can be in your home directory, in `/Applications`, or wherever you want, really.

_It is totally possible to have the executable file in one place, the configuration file in another place, the cache files elsewhere and the log files yet somewhere else.
But if this is the first time you install the software, and you don't have any good reasons to makes things more complicated than they should be, just keep everything in the same directory.
At least to start with, and to ensure that everything works as expected.
Then, go crazy if you like. But please don't change everything before even starting the proxy once, and then complain that "It doesn't work".
Start with something boring, and gradually tweak it, if you really need to._

Do NOT change your DNS settings at this point.

In Terminal, go to the directory where you just extracted it using the `cd` command, i.e. something like:

```sh
cd /Users/bob/dnscrypt-proxy
```


The `ls -l` command should list a bunch of files.
Among which `dnscrypt-proxy` and `example-dnscrypt-proxy.toml`.

Create the required configuration file using the provided example file, pay attention to type its name correctly:

```sh
cp example-dnscrypt-proxy.toml dnscrypt-proxy.toml
```

Be sure to be in the dnscrypt-proxy directory, where you have extracted it, and type the following command to start its installation:

```sh
./dnscrypt-proxy
```

Several dozen of [Notification] lines appear during the installation.
At the end, the prompt will not come back, it is normal if dnscrypt-proxy is running.

_If and only if, you need to get the prompt back, type `ctrl-C` to stop dnscrypt-proxy.
To restart it while it's not yet installed as a system service, just type again the previous command here above._

Does it look like it started properly?
If not, try to find out why. Here are some hints:

- `dnscrypt-proxy.toml: no such file or directory`: make a copy of `example-dnscrypt-proxy.toml` as `dnscrypt-proxy.toml`, the required config file, as explained above.
- `not found ELF - not found - Syntax error: ")" unexpected` or something similiar: you didn't download the correct archive for macOS and/or CPU.
- `listen udp 127.0.0.1:53: bind: permission denied`: you are not using a root shell as explain in Step 1. Use `sudo -s` to get one.
- `listen udp 127.0.0.1:53: bind: address already in use`: something is already listening to the default DNS port. Maybe something else, a VPN, an ad-blocker, a firewall, maybe anoter instance of dnscrypt-proxy that you didn't stop before starting the new one.

No errors? Amazing!

Don't close this Terminal window yet, or dnscrypt-proxy will be stopped!

We must change the system DNS settings.

### Step 3: Change macOS DNS settings

Select `System Preferences...` in the `Apple` menu.

Click on the `Network` icon.

Select your service, most likely `Wi-Fi` or `Ethernet`, the one on the top of the list, the one currently in use.

_If required, unlock the `Locker` on the bottom left to be able to apply the following changes._

Click on the `Advanced...` button and on the `DNS` tab.

Select each IP, one after another, and click on the `-` button to remove all of them from the `DNS Servers` list.

When the list is empty, click on the `+` button and enter exactly this IP `127.0.0.1`

Click on the `OK` button.

Click also on the `Apply` button to save the changes to the current service!

_If you don't feel confident, just in case dnscrypt-proxy doesn't work, and want to fail over your current settings, add `1.0.0.1` at the end, or keep your existing IPs, AFTER `127.0.0.1`, which must be the first at the top of the list!
You can always remove that later when everything will work fine._

Close the `System Preferences` and go back to `Terminal`.

Hit `cmd-N` to open a new Terminal window.

Let's check that everything works by sending a first query using dnscrypt-proxy:

```sh
./dnscrypt-proxy -resolve example.com
```

Does it looks like it has successfully resolve example.com?

Sweet! Test a few more things: web browsing, file downloads, use your system normally and see if you can still connect without any DNS-related issues.

_If anything ever goes wrong and you want to revert everything, open the network preferences pane, and delete `127.0.0.1` from the first line.
If it still does not work, delete all the new IP you have just manually entered._

### Step 4: Tweak the configuration file

Hit `ctrl-C` in the `dnscrypt-proxy` Terminal window to stop it, the prompt must appear.

You must still be in the `dnscrypt-proxy` directory at this point.

_The `dnscrypt-proxy.toml` file has plenty of options you can tweak.
Tweak them if you like.
But tweak them one by one, so that if you ever screw up, you will know what exact change made this happen._

The message `bare keys cannot contain '\n'` typically means that there is a syntax error in the configuration file.

Type `./dnscrypt-proxy` to start the server, and `ctrl-C` to stop it.
Test, tweak, stop, test, tweak, stop until you are satisfied.

Are you satisfied?
Good, let's install it permanently.

### Step 5: Install the proxy as a system service

Hit `ctrl-C` in the `dnscrypt-proxy` Terminal window to be sure to stop the proxy.

To register it as a system service, you must still have `root` privileges, type:

```sh
./dnscrypt-proxy -service install
```

_This assumes that the executable and the configuration file are in the same directory.
If you didn't follow these recommendations, you are on your own to modify the `/Library/LaunchDaemons/dnscrypt-proxy.plist` file to add the required `-config` option._

If it doesn't spit out any errors, this is great!

Your macOS version is compatible with the built-in installer.

Now that it is installed, it can be started, type:

```sh
./dnscrypt-proxy -service start
```

Done!

_The following commands apply only when `dnscrypt-proxy` is already running as service!_

Want to stop the service?

```sh
./dnscrypt-proxy -service stop
```

Want to restart the currently running service after a configuration file change?

```sh
./dnscrypt-proxy -service restart
```

Want to uninstall the service?

```sh
./dnscrypt-proxy -service uninstall
```

Want to check that DNS resolution works?

```sh
./dnscrypt-proxy -resolve example.com
```

Want to completely delete that thing?

Delete the directory where you decompress the archive. Done.

### Upgrading

In order to install a new version, just replace the executable file `dnscrypt-proxy` with the new version, and restart the service.

### Control dnscrypt-proxy from the menu bar

[Bitbar](https://getbitbar.com/) is a really nice tool to add very useful features to your macOS menu bar.

This includes [dnscrypt-proxy switcher](https://getbitbar.com/plugins/Network/dnscrypt-proxy-switcher.10s.sh) to control dnscrypt-proxy from the menu bar.

So you can keep dnscrypt-proxy always running as a background service, and just toggle it on and off using this menu bar tool.

### Error 127.0.0.1:53: bind: address already in use

`mDNSResponder` listens to port 53 when applications using the native hypervisor run. Docker is an example of an application using this.

`mDNSResponser` also listens to port 53 when Internet sharing has been enabled.

It is quite annoying, because at the same time macOS doesn't allow to set a specific port for DNS queries. And `mDNSResponder`'s DNS proxy listens to all IPs, effectively preventing another local DNS resolver or proxy from running.

Fortunately, `mDNSResponder`'s DNS proxy can be disabled in its configuration file:
`/System/Library/LaunchDaemons/com.apple.mDNSResponder.plist`

As this file is in `/System`, changing it first requires to [disable SIP](http://apple.stackexchange.com/questions/208478/how-do-i-disable-system-integrity-protection-sip-aka-rootless-on-os-x-10-11).

Change

```xml
                <key>com.apple.mDNSResponder.dnsproxy</key>
                <true/>
```

to

```xml
                <key>com.apple.mDNSResponder.dnsproxy</key>
                <false/>
```



Another workaround is to listen to a different port, and use a local firewall rule to redirect port 53 to it.

2019-07-07 version.