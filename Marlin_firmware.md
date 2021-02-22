# Install Visual Studio Code
- Before starting to edit Marlin, we recommend that you install a good code editor - Visual Studio Code. You can even compile Marlin directly from it.

- Visual Studio Code can be freely downloaded, after you have edited Marlin and the necessary parameters,you can compile it and upload your new firmware to the printer.

- How to install Visual Studio Code and PlatformIO,edit and compile marlin,you can find from [marlinfw.org](https://marlinfw.org/docs/basics/install_platformio_vscode.html)

# Download Marlin
After install VScode, you should download the Marlin source code. There are three ways to get Marlin source code.

- You can download the version of MKS from here [Mks-Robin-Nano-Marlin2.0-Firmware](https://github.com/makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware)

- You can download official marlin from here [Marlin 2.x.x](https://marlinfw.org/meta/download/),
we usually download the firmware LATEST RELEASE, just below the word DOWNLOAD. There, click on the 2.0.x.zip link.

- In the future you can use MKS TOOL to download marlin from here [MKS TOOL](https://baizhongyun.cn/home/mkstoolview),
You can directly configure the firmware with the desired parameters from your browser and download it later.


# Configure and compile
    - platformio.ini： "default_envs = **mks_robin_nano_v3_usb_flash_drive_msc**"
    - Configuration.h: "#define MOTHERBOARD **BOARD_MKS_ROBIN_NANO_V3**"
    - Configuration.h: "#define SERIAL_PORT **-1**" // for communication with USB
    - Configuration.h: "#define TFT_LVGL_UI" for MKS TS35 display
    - Configuration.h: "#define TOUCH_SCREEN" for MKS TS35 touch
    - Configuation_adv.h: 
      Now you can either use the TF card or USB disk, use TF card:
      // #define USB_FLASH_DRIVE_SUPPORT
      Use USB disk:
      #define USB_FLASH_DRIVE_SUPPORT

# Update marlin firmware
- After compile marlin firmware, copy "**Robin_nano_v3.bin**" file and **assets** folder to root directory of TF card or usb-disk[from: Marlin -> .pio - > build -> mks_robin_nano_v3_usb_flash_drive_msc]

- Reset or repower on update firmware