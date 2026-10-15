Reads the new Gyro2 camera format. Update to this release before you open CinemaDNG footage recorded with the new Gyro2 sup (`40GYR2.BIN`); older plugin releases report "unsupported block version 2" for that footage.

### What changed

- Gyro2 now writes its motion data to its own MakerNote tag (`0x4653`) in each DNG frame. The plugin reads that tag first.
- Each frame records the sensor mode. The plugin computes the rolling-shutter readout time and the sensor crop from it, so a different frame rate or resolution gets the correct values.
- Each frame records the lens's calibrated focal length. The plugin uses it when the lens is not zoomed.
- Footage from the earlier Gyro2 sup (`20GYR2.BIN`) still opens as before.

### Validation

The automated suite passed 68 tests. Real footage from the new sup opened with every frame's data intact: 59.94p FHD (2,081 frames, 35 s) and 29.97p (189 frames), with no lost or missing samples. A take from the earlier sup still opens. The 29.97p take was also opened in DaVinci Resolve Studio 21 on macOS. Windows and Linux were not tested.
