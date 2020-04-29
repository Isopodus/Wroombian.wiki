## Common features
Here you can see the list of available features and commands.

## Firmware features
As this project is based on <a href="https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo">LoBo Micropython</a> firmware it inherits all its cool features:
- Telnet
- FTP
- Improved multithreading
- PSRAM support (firmware rebuid could be needed, please ask for this in the <a href="https://github.com/Isopodus/Wroombian/issues">Issues</a> section to if you really need this)
- SD card support (I didn't tried this yet, but it should work)
- And much more! Go to the <a href="https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo">LoBo Micropython</a> page to read the full list.

### Available commands
Here are some default commands that are available: 
- `help` - show help message
- `ram` - get RAM load
- `rom` - get ROM load
- `ls` - list files and directories
- `cd` - go to directory
- `cat` - print file content
- `nano` - edit file
- `mkdir` - make directory
- `rmdir` - remove directory
- `touch` - create file
- `rm` - delete file
- `mv` - move or rename file
- `run` - run python script file
- `service` - manage detached processes
- `modules` - manage system command modules
- `pip` - python package manager based on upip
- `reboot` - restart the device
- `exit` - shutdown Wroombian
- `wifi` - set wifi settings
  
## Commands help
Simply add `--help` or `-h` key to any command to get its detailed usage description. If any help message is not clear enough please reply this in the <a href="https://github.com/Isopodus/Wroombian/issues">Issues</a> section.

## Bash files
You can also simply type the name of an existing file and the system will try to run it as a bash script by executing every line like a separate command.
