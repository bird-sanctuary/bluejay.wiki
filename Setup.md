# Dynamic Idle

In order to enable dynamic Idle check following settings in Betaflight motors tab:
- Bidirectional D-Shot has to be enabled
- Motor poles of your motors have to match the settings in configurator (count the magnets on the bell of your motor. Most small motors like 1104 have only 12 magnets)

## Finding the correct value
Now you should check the RPM in Motors tab. Remove your props! Enable test mode and move the slider of each motor to a position where it runs smoothly. If you found the right values, note the highest one. Stop the motors and move the master slider to the highest value you noted before. Verify that all motors are spinning. To be on the safe side, move the slider to 0 and back to the value a couple of times. If you can´t get the motors spinning relaibly with reasonable RPM values, you might increase the [Minimum Startup Power](https://github.com/bird-sanctuary/bluejay/wiki/Settings#minimum-startup-power-boostkick) and [Maximum Startup Power](https://github.com/bird-sanctuary/bluejay/wiki/Settings#maximum-startup-power) of your ESC using esc-configurator.com. Please keep in mind, if you increase these settings too much, it may damage your ESC.

Note the RPM value your motors are spinning at. Add a small margin, around 100-500 RPM should be enough, to compensate for the additional load of the props. For Freestyle you want your idle RPM to be as low as possible. This will give you more hangtime when doing upside down tricks. But keep in mind, too low values may end in desyncs or even motor stalls. So if you tend to fly racing or cinematic style, you may want to add a bigger margin to your idle RPM value. Doing so will reduce the chance of such problems occuring.

Next step is to enter PID Tuning tab in the betaflight configurator. Here you put the RPM into the option field called "Dynamic Idle Value". Keep in mind it multiplies by 100, so if your desired RPM are 3000 enter 30. Now dynamic idle is active. If you experience more propwash then usual, desyncs, or motor stalls, you might need to increase the RPM you entered for a small amount like 200-500 RPM and test again. 


