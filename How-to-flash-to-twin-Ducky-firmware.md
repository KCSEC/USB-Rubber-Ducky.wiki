So you can either use the KCSEC Ducky-Flasher tool or manually to flash to the twin ducky firmware.


If you get the red light error do the following,


flash back to original firmware

* `sudo dfu-programmer at32uc3b1256 erase `
* `sudo dfu-programmer at32uc3b1256 flash --suppress-bootloader-mem Firmware/duck_v2.1.hex`
* `sudo dfu-programmer at32uc3b1256 reset`


Then flash to twin ducky

* `sudo dfu-programmer at32uc3b1256 erase `
* `sudo dfu-programmer at32uc3b1256 flash --suppress-bootloader-mem Firmware/c_duck_v2.1hex`
* `sudo dfu-programmer at32uc3b1256 reset`



You might after applying the new firmware get the LED to flick between red/green. Eventually it will stay green and work correctly.


