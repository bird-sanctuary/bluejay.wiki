### Motor Direction

The motor rotation direction can be set to normal or reversed.

In bidirectional mode, the center throttle is zero. Above spins motor in one direction and below in the opposite direction.


### Startup Melody

The startup beep melody can be set using [RTTTL](https://en.wikipedia.org/wiki/Ring_Tone_Text_Transfer_Language) notation.


### Minimum Startup Power (Boost/Kick)

The least amount of power applied when starting up the motors.

Increase if motors are not able to start up with low throttle input, e.g. smaller motors may need more startup power.


### Beep Strength

Sets the strength (volume) of regular beeping.


### Beacon Beep Strength

Sets the strength (volume) of beacon beeping.

> Note that setting a high beep strength can cause hot motors or ESCs!


### Beacon Delay

The amount of time before beacon beeping begins.

Beacon beeping will begin if the throttle signal has been zero for this given time, and continue beeping at an interval of 3 seconds.


### Brake On Stop 

Brake (and continue to brake) while the throttle is zero (disarmed).


### Maximum Startup Power

Limits power when starting motors or reversing direction.


### RPM Power Protection (Rampup)

This setting configures how fast the motor responds to increasing the throttle.

Power is limited according to how fast the motor is spinning (RPM).

Lower values will avoid power spikes but can also decrease acceleration and maximum attainable speed.

> This setting manages the primary function of `Startup Power` in BLHeli_S.


### Motor (Advance) Commutation Timing

A higher timing is less prone to desyncs and can provide more power at the cost of efficiency.


### Demag Compensation

Determines how aggressively power should be "cut off" during demagnetization.


### PWM Dithering

When enabled the effective PWM resolution is increased to 11-bit (2000 steps) by making the PWM duty cycle not constant.

It is generally recommended to leave this on especially with PWM frequencies above 24kHz.

Without dithering the PWM resolution depends on the chosen PWM frequency:

- 24 kHz: 10-bit (1000 steps)
- 48 kHz: 9-bit (500 steps)
- 96 kHz: 8-bit (250 steps)

Dithering varies the duty cycle across multiple PWM pulses to approximate the effect of a 11-bit resolution.

For technical details see the this [application note](https://www.st.com/resource/en/application_note/dm00119042-pwm-resolution-enhancement-through-a-dithering-technique-for-stm32-advancedconfiguration-generalpurpose-and-lite-timers-stmicroelectronics.pdf) from ST.

### Dynamic Idle

In order to enable Dynamic Idle please check following settings in betaflight motors tab:
- Bidirectional D-Shot has to be enabled.
- Motor poles of your motors should match the settings in configurator (count the magnets on the bell of your motor. Most small motors like 1104 have only 12 magnets)

Now you should check the RPM in Motors tab. Remove your props! Enable test mode and move the slider of each motor to a position where it runs smooth. If you found the right value, stop the motors and put the master slider to the highest value of your motors. 
Check if all motors are spinning. In case all motors are spinning, rembember the RPM your motors run at. Add a small amount of RPM, around 100-500 should be fine, to enable a reliable startup. Because props need additional power to spin up.
Next step is to enter PID Tuning tab in the betaflight configurator. Here you put the RPM into the option field called "Dynamic Idle Value". Keep in mind it multiplicates by 100, so if your desired RPM are 3000 enter 30. Now dynamic idle is active. If you experience more propwash then usual you might need to increase the RPM you entered for a small amount like 200-500 RPM and test again. 
