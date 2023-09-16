This page aims to help you set up specific Bluejay features.


# Startup Power, Motor Idle and recommended settings

Bluejay has two settings for startup power, min and max. It is important to set those correctly to protect your motors and ESCs during the jammings produced in crashes and turtling. Startup power is used when initially spinning up the motors. Min startup power is - as the name suggests - the minimum throttle that is applied when starting up the motor. Should it not spin from the get go, throttle is increased incrementally up to max startup power. Should the motors not spin up when max startup power is applied, the motors are assumed to be stalled.


## Setting Min Startup Power

Start at the default, arm the copter see if the motors are all spinning up. If not, increase min startup power to a point where all motors will spin up consistently when you arm.

Should the defaults already spin up all motors consistently, you can increase motor/esc protection decreasing startup power.


## Setting Max Startup Power

Max startup power is where it gets tricky - you want this to be as low as possible and as high as needed. This setting will prevent your motors and ESCs from going up in smoke in stall situations. Setting it too low might have a negative effect on turtle mode, in the case something is stopping the prop, where the motors might naturally have a harder time to spin up because the quad is resting upside down on the motors.


## Motor Idle

Motor Idle also known as Digital Idle is a setting implemented in the flight controller firmware. This setting is very important, because as soon as the ESC realizes that motor is spinning it delegates the throttle authority to the flight controller, so if this setting is low the motor will stall and stop after being spooled up.

## Recommended values

In this section we are going to give values that forked for us to guarantee the maximum protection of your motors and ESCs. If you use much bigger values you understand that you are assuming the risk of burning your motors and ESCs. Also assume that this values will increase the protection of the motors, but external events like crashings and jamming always affect to the durability of your hardware.

Worn motors and batteries may affect to the necessary settings in your kwad.

| Motor Voltage                 | min/max startup power | Motor Idle |
|-------------------------------|-----------------------|------------|
| 4S and above                  | 1010/1020             | 5,5        |
| 3S                            | 1020/1040             | 5,5        |
| 48khz 1S 19500kv deadtime 5   | 1080/1120             | 9          |
| 48khz 1S 28500kv deadtime 5   | 1040/1060             | 8          |
| 48khz 1S 32500kv deadtime 10  | 1050/1070             | 8          |
| 48khz 1S 19500kv deadtime 30  | 1125/1200             | 16         |


# Extended DSHOT Telemetry - EDT
Bluejay implements [EDT - external DSHOT telemetry](https://github.com/bird-sanctuary/extended-dshot-telemetry) on open extension of the DSHOT bi-directional telemetry functionality. This allows the ESC to send additional telemetry back to the flight controller and also allows for more advanced safety features like for example to wait for en EDT-Handshake before allowing the motors to be armed.

EDT provides a lot of additional information which will help you in debugging issues but also aid in improving your tune.

## How to use?
In order to use EDT, the flight controller firmware needs to support it. If it does, Bluejay will send the EDT frames automatically.

### Betaflight
Betaflight 4.4.x supports this feature, it needs to be activated first (unless you are in the "Motor" Tab where it is enabled by default).

> This below information can be moved into the Betaflight Wiki

#### Setup
To activate EDT in Betaflight execute the following commands in the CLI:

```
set dshot_edt=on
save
```


#### Testing

**MAKE SURE THE PROPS ARE OFF FOR THE NEXT STEPS!**

To now test it, run the following commands:
```
dshotprog 255 13
motor 255 1060
dshot_telemetry_info
```
this will yield output similar to this:

![Screenshot from 2023-03-05 00-29-34](https://user-images.githubusercontent.com/978192/222934164-bf301ded-f094-4c98-9039-6ab478729ef2.png)

The `eRPM` and `RPM` colums will have an output as long as bi-directional dshot is enabled. In the type column you will see a couple letters indicating the type of packages being received. The `TEMP` column will show the temperature measured by the internal temperature sensor of the EFM8 micro controller.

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
>Risky/avoid on 1S and 2S: Dynamic idle

>In current dynamic idle implementation, motor idle doesn't apply. On low voltage 1S kwads with high deadtime escs it makes harder to start the motors, so the only choice for pilots is to crank up min/max startup power **unadvertedly disabling motor protection**. In that case the risk of damaging the ESC is very high.

> Due to the lack of closed loop operation, dynamic idle is very risky as it will continue to increase the motor speed in response to additional load when hitting objects or crashing. This means that the motors will continue to operate at or beyond full load for an extended period of time, possibly damaging the esc or the motors, during these crash scenarios.

> Any testing of dynamic idle is done at your own risk. If you identify any issues with dynamic idle, an issue should be raised with the Betaflight team in the first instance. 

In order to enable dynamic Idle check following settings in Betaflight motors tab:
- Bidirectional D-Shot has to be enabled
- Motor poles of your motors have to match the settings in configurator (count the magnets on the bell of your motor. Most small motors like 1104 have only 12 magnets)

## Finding the correct value
Now you should check the RPM in Motors tab. Remove your props! Enable test mode and move the slider of each motor to a position where it runs smoothly. If you found the right values, note the highest one. Stop the motors and move the master slider to the highest value you noted before. Verify that all motors are spinning. To be on the safe side, move the slider to 0 and back to the value a couple of times. If you can´t get the motors spinning relaibly with reasonable RPM values, you might increase the [Minimum Startup Power](https://github.com/bird-sanctuary/bluejay/wiki/Settings#minimum-startup-power-boostkick) and [Maximum Startup Power](https://github.com/bird-sanctuary/bluejay/wiki/Settings#maximum-startup-power) of your ESC using esc-configurator.com. Please keep in mind, if you increase these settings too much, it may damage your ESC.

Note the RPM value your motors are spinning at. Add a small margin, around 100-500 RPM should be enough, to compensate for the additional load of the props. For Freestyle you want your idle RPM to be as low as possible. This will give you more hangtime when doing upside down tricks. But keep in mind, too low values may end in desyncs or even motor stalls. So if you tend to fly racing or cinematic style, you may want to add a bigger margin to your idle RPM value. Doing so will reduce the chance of such problems occuring.

Next step is to enter PID Tuning tab in the betaflight configurator. Here you put the RPM into the option field called "Dynamic Idle Value". Keep in mind it multiplies by 100, so if your desired RPM are 3000 enter 30. Now dynamic idle is active. If you experience more propwash then usual, desyncs, or motor stalls, you might need to increase the RPM you entered for a small amount like 200-500 RPM and test again. 


