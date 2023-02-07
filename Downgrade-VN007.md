In order to downgrade VN007+, you need the following:-

* VN007+ Modem (Obviously)
* Old firmware 1.9.x -> 1.10.x
* 1.12.8 firmware (Optional)

### The Recipe
1. Check your current firmware version
2. If it is 1.12.x you can directly downgrade to 1.9.32 or 1.10.x
3. If your firmware is above 1.12.x ->
   > * Downgrade to 1.12.8 firmware
   > * Downgrade to 1.10.x or 1.9.x firmware

This is because after firmware 1.12.x you will not be able to directly downgrade to version lower than 1.12.x since you won't be able to upload the firmware files because of the difference in file extension. 

* .pac files are meant to be flashed using the [SPDFlash Tool](https://spdflashtool.com/)
