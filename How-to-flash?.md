We encourage to flash treble builds **(after extracting them)** with fastboot via: 

`fastboot flash system system.img` (if it's an A-only device)

`fastboot flash system_a system.img` (if it's an AB device, you can also choose to which system slot you want to flash replacing system_a with system_b as you please).

If you're flashing Descendant system image after switching from another ROM, please, wipe your /data partition via stock recovery (where possible) or via a TWRP that works for your device. 
 
For Huawei devices it's **MANDATORY** to use eRecovery by Huawei.

You can also flash system.img via TWRP, but as said before, we highly encourage fastboot use.

If your phone isn't treble-enabled, stick to the same steps you follow for any other ROM available for your device. 

Put it short:
1. Download the zip
2. Wipe /data and /cache
3. Flash Descendant ROM zip
4. Flash any extra 
5. Reboot
