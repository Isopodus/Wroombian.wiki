## Installation
To prepare your ESP32 for work you need to erase board flash memory and upload the firmware with help of **flash.sh** script:

1. Install <a href="https://python.org">Python</a>

2. Install **esptool**
``` bash
pip install esptool
```
3. Flash your board
- Linux

  Download or clone repository folder, open `/firmware/flash.sh`, change `FLASH_COMPORT` value to your ESP32 port (e.g. /dev/ttyUSB0). Then in terminal type:
  ``` bash
  ./firmware/flash.sh
  ```
- Windows

  Install <a href="https://git-scm.com/download/win">Git for Windows</a>, download or clone repository folder, open `/firmware/flash.sh`, change `FLASH_COMPORT` value to your ESP32 port (e.g. COM1). Then in Git bash type:
  ``` bash
  ./firmware/flash.sh
  ```
  **OR**
  
  Go to firmware folder and run commands manually (will work for Linux too, do not forget to type in a valid serial port):
  ```
  esptool --port COM1 erase_flash
  esptool --chip esp32 --port COM1 --baud 460800 --before default_reset --after hard_reset write_flash -z --flash_mode dio --flash_freq 40m --flash_size detect 0x1000 bootloader/bootloader.bin 0xf000 phy_init_data.bin 0x10000 MicroPython.bin 0x8000 partitions_mpy.bin 0x8000 partitions_mpy.bin
  ```

## Load system files
Now you need to load the system files (flash folder content) into device memory. You can use [Thonny IDE](https://thonny.org/) or [uPyCraft](https://randomnerdtutorials.com/install-upycraft-ide-windows-pc-instructions/) for this. To make sure everything is loaded properly, refer to filesystem structure defined on [this page](https://github.com/Isopodus/Wroombian/wiki/How-to-write-my-programs)

## Done!
Now you can start to write your own applications, see [this wiki page](https://github.com/Isopodus/Wroombian/wiki/How-to-write-my-programs) to get some useful information about this.