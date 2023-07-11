Prior to Bluejay version 0.19 temperature protection has not been working at all. This has been fixed with version 0.19 and a couple of issues arose with this:

* Temperature protection can cause issues on some 1S builds if not configured correctly
* AIO boards with badly out of whack temp sensor calibrations have been found

**For the above reasons we have decided to disable temperature protection by default and make it an opt in feature instead.**

## Setup
In order to make temperature protection work, the following steps are necessary (the description here is for Betaflight, but will be very similar for any other flight-controller firmware which implements EDT):

1. Enable ESC Temperature OSD Element in Betaflight
2. Enable EDT via CLI:

    ```
    set dshot_edt=on
    save
    ```

3. Set power rating in esc-configurator. Generally speaking this should always be 2S+, unless you have an AIO that is rated for 1S only, then it is very likely that the 1S setting is the correct one, but this is unfortunately not always the case. You will have to check this via the ESC Temperature OSD Element that you enabled in the step above.
4. Check temperature reading - if they are in a sane range, you can enable temperature protection. A sane range would be ambient temperature +10-20 degrees. Keep in mind that it is likely that not all ESCs will read the same exact value, but they should be in the same ballpark. If the temp readings are 0 or on the upper limit of 255, then something is not correct, you can try changing the power rating and checking the measurements again.