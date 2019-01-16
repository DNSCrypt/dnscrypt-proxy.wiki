<p align="center">
<img src="https://raw.github.com/jedisct1/dnscrypt-proxy/master/logo.png?2">
</p>

<p align="center">
*logo from jedisct1

<p align="center">
**dnscrypt proxy is a jedisct1 project on GITHUB.



     dnscrypt proxy is an app for encrypt and authenticate dns queries.It permits to use
     dnscrypt v1 and v2 protocols, dns-over-https (doh), or others dns servers.

## How to use dnscrypt proxy v2 without powershell:

1. Download the latest version:
[https://github.com/jedisct1/dnscrypt-proxy/releases](https://github.com/jedisct1/dnscrypt-proxy/releases)

2. It's a zip archive, you can extract it where you want.
   Default is programs file folder, but you can choose an other location.

3. Download the example file:

   [configured file - ipv4 - dnscrypt v2](https://mega.nz/#!qAEm1CCa!2nPmBHnnmu2L-JiaCIDlpsaN8ztgZI7hOYkq6OMswAQ)

   OR 

   [configured file - ipv4 - doh](https://mega.nz/#!fVdAXQRL!1Q3rfGdSeCnv1vRexDL7Jvlwhfc-pYaF0qYi2zy6nPA)

      toml file is the app configuration file. And it contains too, the servers names and their stamp.

      Note: The files have together the same name, don't download in the same folder.

      For change protocol, stop first the dnscrypt proxy service with task manager.

4. Install the toml file in the dnscrypt proxy folder.

5. Change dns settings (Ethernet card parameters) to 127.0.0.1 and apply.
   It's for "loopback" the system dns queries, to the app.
   In the toml file, there is a setting for set the listening system ip and port.
   The "normal" dns query port is 53

6. Right click with mousse on the installservice.bat and run as administrator

   This will install the service. 

   Note: If you want to change the app path, uninstall first the service.

7. Right click with mousse on the dnscrypt proxy.exe and run as administrator.

   The app will show you in a cmd windows, the live servers and the ping tests.

   Note: If you enable the app logs, you don't see anything in the cmd windows ,
   all is in the log file, it's normal.

8. Right click with mousse on start/restart service.bat an run as administrator.

   The Ethernet task bar icon shows all is ready and ok. You can close all cmd windows.

   You can now use dnscrypt proxy as well.

   After next computer restart, the app will run automatically, nothing to do.

   In the dnscrypt proxy v2 folder, you can find an other toml example file for better understanding about the
   options.

**INFO:** Last informations about toml file, for editing, you change the file extension
   ( if you can't see any extension, uncheck "Hide known extensions" in file explorer options).
   Simply add .txt at the end, and delete it to use the file. 
  
      As Openvpn, You can easily enable or disable any option or anything in the file.
      Uncomment an option means enable it, for uncomment an option, you have to delete the
      '#' before, same line.
      To disable the option, you have just to add a '#' before, same line.

**COMPATIBILITY:** dnscrypt proxy v2 is compatible with Openvpn, your favorite vpn app or proxy.
   You can use it too, only for surf on internet normally.

**UPDATE:** For update with new binaries, you just to replace the files by the news.

   
<p align="right">
_absynteZero_