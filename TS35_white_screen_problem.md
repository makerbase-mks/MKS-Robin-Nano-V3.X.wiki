# Description
- When you get the MKS Robin Nano V3+MKS TS35, power on and all is OK!
- But you setting marlin firmware and update it to MKS Robin Nano V3 motherboard, you find it with TS35 display screen is white, so, you need refer to the following

# The solution
- Configuration.h file enable:  #define MKS_TS35_V2_0
- Configuration.h file enable:  #define TFT_LVGL_UI
- Configuration.h file enable:  #define TOUCH_SCREEN
- Copy Robin_nano_v3.bin file and assets folder to TF card or usb-disk, reset motherboard. [path:.pio\build\mks_robin_nano_v3_usb_flash_drive_msc]
