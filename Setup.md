# Dynamic Idle

In order to enable Dynamic Idle please check following settings in betaflight motors tab:
- Bidirectional D-Shot has to be enabled.
- Motor poles of your motors should match the settings in configurator (count the magnets on the bell of your motor. Most small motors like 1104 have only 12 magnets)

Now you should check the RPM in Motors tab. Remove your props! Enable test mode and move the slider of each motor to a position where it runs smooth. If you found the right value, stop the motors and put the master slider to the highest value of your motors. 
Check if all motors are spinning. In case all motors are spinning, rembember the RPM your motors run at. Add a small amount of RPM, around 100-500 should be fine, to enable a reliable startup. Because props need additional power to spin up.
Next step is to enter PID Tuning tab in the betaflight configurator. Here you put the RPM into the option field called "Dynamic Idle Value". Keep in mind it multiplicates by 100, so if your desired RPM are 3000 enter 30. Now dynamic idle is active. If you experience more propwash then usual you might need to increase the RPM you entered for a small amount like 200-500 RPM and test again. 
