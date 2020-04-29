## IDE
I personally prefer to use [Thonny IDE](https://thonny.org) as the code editor and flash loader, but unfortunately its buit in REPL shell is a bit buggy, so I use [Putty](https://putty.org) serial console instead.

## Connection
It is possible to connect to the device via serial port, telnet and ftp (last one is commented out by default).
You can use any serial/Telnet client soft, but for Windows I'd recommend <a href="https://www.putty.org/">Putty</a>. For Linux you can also use standard `telnet <ip:port>` command. 

Device IP adress is shown in serial monitor at startup, port is 23. 

If WiFi is not connecting, you can connect to devices WiFi access point (which is activated after 10 seconds by default). Default SSID: Wroom32, password: wroomb1an. Than use mobile Telnet client (<a href="https://play.google.com/store/apps/details?id=com.sonelli.juicessh&hl=ru">JuiceSSH</a>) to connect (IP: 192.168.4.1, port: 23).