Firstly Reboot to bootloader 
1. fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
2. Fastboot flash super super.img
3. Fastboot -w
4. Fastboot erase metadata
5. Fastboot erase frp
6. Fastboot Reboot

⚠️ Don't Forget To Flash Permissiver

