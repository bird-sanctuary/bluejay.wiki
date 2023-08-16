# Temperature Protection
Prior to Bluejay version 0.19 temperature protection has not been working at all. This has been fixed with version 0.19 and a couple of issues arose with this:

* Temperature protection can cause issues on some 1S builds if not configured correctly
* AIO boards with badly out of whack temp sensor calibrations have been found

**For the above reasons we have decided to disable temperature protection by default and make it an opt in feature instead.**

## Setup (Betaflight)
In order to make temperature protection work, the following steps are necessary (the description here is for Betaflight, but will be very similar for any other flight-controller firmware which implements EDT):

1. Enable ESC Temperature OSD Element in Betaflight
2. Enable EDT via CLI:

    ```
    set dshot_edt=on
    save
    ```

3. Set power rating in esc-configurator. Generally speaking this should always be 2S+, unless you have an AIO that is rated for 1S only, then it is very likely that the 1S setting is the correct one, but this is unfortunately not always the case. You will have to check this via the ESC Temperature OSD Element that you enabled in the step above.
4. Check temperature reading - if they are in a sane range, you can enable temperature protection. A sane range would be ambient temperature +10-20 degrees. Keep in mind that it is likely that not all ESCs will read the same exact value, but they should be in the same ballpark. If the temp readings are 0 or on the upper limit of 255, then something is not correct, you can try changing the power rating and checking the measurements again.

# Dynamic Idle

In order to enable dynamic Idle check following settings in Betaflight motors tab:
- Bidirectional D-Shot has to be enabled
- Motor poles of your motors have to match the settings in configurator (count the magnets on the bell of your motor. Most small motors like 1104 have only 12 magnets)

## Finding the correct value
Now you should check the RPM in Motors tab. Remove your props! Enable test mode and move the slider of each motor to a position where it runs smoothly. If you found the right values, note the highest one. Stop the motors and move the master slider to the highest value you noted before. Verify that all motors are spinning. To be on the safe side, move the slider to 0 and back to the value a couple of times. If you can´t get the motors spinning relaibly with reasonable RPM values, you might increase the [Minimum Startup Power](https://github.com/bird-sanctuary/bluejay/wiki/Settings#minimum-startup-power-boostkick) and [Maximum Startup Power](https://github.com/bird-sanctuary/bluejay/wiki/Settings#maximum-startup-power) of your ESC using esc-configurator.com. Please keep in mind, if you increase these settings too much, it may damage your ESC.

Note the RPM value your motors are spinning at. Add a small margin, around 100-500 RPM should be enough, to compensate for the additional load of the props. For Freestyle you want your idle RPM to be as low as possible. This will give you more hangtime when doing upside down tricks. But keep in mind, too low values may end in desyncs or even motor stalls. So if you tend to fly racing or cinematic style, you may want to add a bigger margin to your idle RPM value. Doing so will reduce the chance of such problems occuring.

Next step is to enter PID Tuning tab in the betaflight configurator. Here you put the RPM into the option field called "Dynamic Idle Value". Keep in mind it multiplies by 100, so if your desired RPM are 3000 enter 30. Now dynamic idle is active. If you experience more propwash then usual, desyncs, or motor stalls, you might need to increase the RPM you entered for a small amount like 200-500 RPM and test again. 


