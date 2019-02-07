<p align="center">
<img src="https://raw.github.com/jedisct1/dnscrypt-proxy/master/logo.png?2">
</p>

<p align="center">
*logo from jedisct1

<p align="center">
**dnscrypt-proxy is a jedisct1 project on GITHUB.



     dnscrypt-proxy is an app for encrypt and authenticate DNS queries.It permits to use
     dnscrypt v1 and v2 protocols, dns-over-https (doh), or others dns servers.
     It uses DNSSEC.

## How to use dnscrypt-proxy v2 without powershell:

1.   **Download the latest version:**

      [https://github.com/jedisct1/dnscrypt-proxy/releases](https://github.com/jedisct1/dnscrypt-proxy/releases)

2. It's a zip archive, you can **extract it where you want**.
   Default is programs file folder, but you can choose an other location.

   In the folder, you have the 3 essentials parts of the app and some example files.
   The 3 parts are, first, the app itself (.exe), A windows service (to install), the configuration file (the
   interface .TOML).

3. **Download the example configuration file:**

   [configured file - ipv4 - dnscrypt v2](https://mega.nz/#!qAEm1CCa!2nPmBHnnmu2L-JiaCIDlpsaN8ztgZI7hOYkq6OMswAQ)

   Or 

   [configured file - ipv4 - doh](https://mega.nz/#!KQ1BjKJb!vJ38_3jkDa9nyLKo_LEk3Nv8SUzyT0psndB52kfV1PA)

   ***** Edit: Doh file Updated 2/07/2019 *****

      .TOML is the app configuration file. And it contains too, the servers names and their stamp.

      Note: The files have together the same name, don't download them in the same folder.

      For change protocol, stop first the dnscrypt-proxy service with task manager.

4. **Install the .toml file** in the dnscrypt-proxy folder.

5. **Change DNS settings** (Ethernet card parameters) to 127.0.0.1 and apply.
   It's for "loopback" the system dns queries, to the app.
   In the .toml file, there is a setting about the system ip and port for the app listening.
   The "normal" system DNS query port is 53

6. Right click with mousse on the "service-install.bat" and run as administrator

   This will **install the service**. 

   _Note: If you want to change the app path, uninstall first the service._

7. Right click with mousse on the "dnscrypt-proxy.exe" and run as administrator.

   The **app will show** you in a cmd windows, the **live servers** and the **ping tests**.

   Note: If you enable the app logs, you will not see anything in the cmd windows ,
   all is in the log file, it's normal.

8. Right click with mousse on service-restart.bat an run as administrator.

   The Ethernet task bar **icon shows all is ready** and ok. You can close all cmd windows.

   **You can now use dnscrypt-proxy as well.**

   After next computer restart, the app will run automatically, nothing to do.

   In the dnscrypt-proxy v2 folder, you can find "example-dnscrypt-proxy.toml.txt", file for better understandind
   about the options.

**INFO:** Last informations about .TOML file, for editing, change the file extension
   ( if you can't see any extension, uncheck "Hide known extensions" in file explorer options).
   Simply add .txt at the end, and delete it to use the file. 
  
      As Openvpn, You can easily enable or disable any option or anything in the file.
      Uncomment an option means enable it, for uncomment an option, you have to delete the
      '#' before, same line.
      To disable the option, you have just to add a '#' before, same line.

**COMPATIBILITY:** dnscrypt-proxy v2 is compatible with Openvpn,or your favorite vpn app without change settings.
   Compatible with Tor or proxy app but it needs some settings.
   You can use it too, only for **surf on internet normally**.

**UPDATE:** For update with new binaries, you just to replace the files by the news.

   
<p align="right">
_absynteZero_