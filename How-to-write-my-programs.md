## IDE
I personally prefer to use [Thonny IDE](https://thonny.org) as the code editor and file loader, but unfortunately its buit in REPL shell is a bit buggy, so I use [Putty](https://putty.org) serial console instead.

## Connection
It is possible to connect to the device via serial port, telnet and ftp (last one is commented out by default).
You can use any serial/Telnet client soft, but for Windows I'd recommend <a href="https://www.putty.org/">Putty</a>. For Linux you can also use standard `telnet <ip:port>` command. 

Device IP adress is shown in serial monitor at startup, port is 23. 

If WiFi is not connecting, you can connect to devices WiFi access point (which is activated after 10 seconds by default). Default SSID: Wroom32, password: wroomb1an. Than use mobile Telnet client (<a href="https://play.google.com/store/apps/details?id=com.sonelli.juicessh&hl=ru">JuiceSSH</a>) to connect (IP: 192.168.4.1, port: 23).

## Filesystem structure
This is how the current directories structure looks like
```
/                         # Device root
└── flash                 # Device flash folder
    ├── etc               # Configuration files folder
    │   ├── modules.txt   # Command modules config file
    │   └── settings.txt  # System config file. Device data, telnet user and wifi networks are stored here
    ├── home              # User folder. Consider storing your programs and data here
    │   ├── docs
    │   └── ...
    ├── lib               # System libraries. You can add your python modules here as global libraries
    │   ├── modules       # Command modules folder. Here you can save addditional commands modules
    │   └── ...
    ├── boot.py           # This two files set up the whole system running
    └── main.py           # Do not change them it unless you know what youre doing
```

## Running my own programms
To run your own program you can write a python script straight on the device using `nano` command **or** load the script from your computer via serial connection. Then use `run <path>` command to run the file in syncronous mode or `run <path> -d` to run it as a separate thread (then manage it with the `service` command).

## Adding my own commands
To add your own command you need to create CommandModule similar to pip and standard_commands that could be found at /lib/modules folder. Then add your file to the same folder and add its commands configurations using `modules add my_module my_module_class` command, where `my_module` represents your filename without .py and `my_module_class` is the actual command module class name. You can take a look at /etc/modules.txt to see how it is used.