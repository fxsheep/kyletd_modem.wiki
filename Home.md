Welcome to the kyletd_modem wiki!

The Packaged Modem in Samsung SC8810 firmware is just a combined image with the same offsets as their load addresses, for easy loading by S-Boot
https://github.com/fxsheep/sprd-u-boot-kyletd/blob/5ce26cc34381f886dce234d66410dbeee0e3ed9d/property/normal_mode.h#L67

The SC8810 DSP image is actually a combination of two DSP images, the GSM DSP (for GSM network) and the TD DSP (for CMCC 3G network), both of which are flat images(i.e. no headers)  
DSP image offset:  
0x0-0x7F Header:(but who parses it?)  
0x80-0x1E0000 GSM DSP  
0x1E0000-0x2DFFFF TD DSP  

The SC8810 uses ARM Cortex-A5 as the MCU, CEVA-X1622 as the DSP. There's an internal shared memory between AP and DSP. Both AP and DSP can access External Memory Controller, so both share the DDR as well.   
The DDR base address is 0x0 in ARM, 0xC0000000 in DSP.

The modem image controls the DSP (start, stop, program start address, etc.)
