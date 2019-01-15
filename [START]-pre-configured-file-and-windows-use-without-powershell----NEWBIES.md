<p align="center">
<img src="https://raw.github.com/jedisct1/dnscrypt-proxy/master/logo.png?2">
</p>

<p align="center">
_____________________________________________________________________________________________________________________
logo from jedisct1


<p align="center">
_____________________________________________________________________________________________________________________
How to use Dnscrypt proxy v2 without powershell?

1. Download the latest version 
[https://github.com/jedisct1/dnscrypt-proxy/releases](https://github.com/jedisct1/dnscrypt-proxy/releases)

2. It's a zip archive, you can extract where you want.
   Default is programs file folder, but you can choose an other location.

3. Download the configured toml file
   [configured toml file - ipv4 - dnscrypt v2 servers - example](https://mega.nz/#!GcUTUSKQ!mLXu2NUwZZ0EXiRQyNwXmlrSnIEMHP-oniG0Ej87F2k)

   toml file is the app configuration file. And it contain too, the servers names and their stamp.

4. Install the toml file in the dnscrypt proxy folder.

5. Right click with mousse on the installservice.bat and run as administrator

   This will install the service. If you want to change the app path, uninstall first the service.

6. Right click with mousse on the dnscrypt proxy.exe and run as administrator

   The app will show you in a cmd windows, the live servers and the ping tests.

   Note: If you enable the app logs, you don't see anything in the cmd windows , it's normal.

6. Right click with mousse on start/restart service.bat an run as administrator

   The Ethernet task bar icon shows all is ready and ok.

   You can now use dnscrypt proxy as well.

   After next computer restart, the app will run automatically, nothing to do.

__________________________________________________________________________________________________________________

In the dnsrypt proxy v2 folder, you can find an other toml example file for better understanding about the options.

Last information about toml file, for editing, you change the file extension from .toml to .txt or simply add .txt            at the end, and delete to use the file.

As Openvpn, You can easily enable or disable any option or anything in the file.
Uncomment an option means enable it, for uncomment an option, you have to delete the '#' before, same line.
To disable the option, you have just to add a '#' before, same line.

dnscrypt proxy v2 is compatible with Openvpn app and vpn app or proxy.

For update with new binaries, you just to replace the files.

__________________________________________________________________________________________________________________
__________________________________________________________________________________________________________________
__________________________________________________________________________________________________________________
__________________________________________________________________________________________________________________
__________________________________________________________________________________________________________________
__________________________________________________________________________________________________________________

I'm French, you can edit if needed to correct some English faults     #############absynteZero###