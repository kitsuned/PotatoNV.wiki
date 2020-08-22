_**This article was translated by Google.Translate and was not verified. Because I'm lazy.**_

1. Install [ADB](https://developer.android.com/studio/run/win-usb) and [HUAWEI USB COM](https://files.dc-unlocker.com/share.html?v=share/18B15B9D02C945A79B1967234CECB423) drivers

2. Remove the cover from the device: heat it with a hairdryer and carefully peel cover around the perimeter using a plastic card

3. Find where the testpoint is located. Sample request: *Honor 9 STF testpoint*

4. Turn off the device and unplug the USB cable

5. Short testpoint and iron shield on the motherboard

6. Connect the device to the computer, after a couple of seconds jumper can be removed

7. Make sure there’s nothing on the device’s screen if a charging animation appears **go to step 4**

8. Launch PotatoNV and select `HUAWEI USB COM 1.0` in the device list

9. Select bootloader - [table to help you make a choice](https://github.com/mashed-potatoes/PotatoNV#list-of-tested-devices). If the device is not in the table, then just try different bootloaders (this is safe).

10. **Fields SN and BOARDID are optional, just leave them blank**

11. **Unlock code** - this is the future bootloader code, you can change it to any string, the code must contain 16 characters

12. Press the Start button, if everything goes well, the phone will reboot and show the following text: _Your device has been unlocked._

# Solution of problems

#### Cannot Find Entry Point “...”.
Unzip the entire archive with PotatoNV.

#### ACK is invalid! ACK=...; Excepted=0xAA or System.TimeoutException.
The wrong bootloader selected, try another one. If no bootloader has worked, then please write to me - we'll figure it out!

#### System.Exception: Timeout error.
Install ADB drivers.