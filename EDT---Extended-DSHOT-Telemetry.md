Bluejay implements [EDT - external DSHOT telemetry](https://github.com/bird-sanctuary/extended-dshot-telemetry). This allows the ESC to send additional telemetry back to the flight controller.

Betaflight 4.4.x supports this feature, it needs to be activated first (unless you are in the "Motor" Tab where it is enabled by default).

## Setup
To activate EDT in Betaflight execute the following commands in the CLI:

```
set dshot_edt=on
save
```


## Testing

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
