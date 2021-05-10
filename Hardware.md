## Items
- Arduino Uno R3
- Rotary encoder
- Camera (we use FLIR Firefly S camera)

## Wiring

### Rotary encoder
By default, rotary encoder pins A & B are wired to pins 2 & 3 on Arduino. If forward movement is recorded as negative values, switch connections.

### Camera
By default, the Arduino will communicate with the camera via pin 4. The FLIR Firefly S camera has a 6-pin GPIO connection that can interface with the Arduino. The first 4 of 6 pins can be used for I/O. Be sure to note which pin is used; this will be needed for software configuration in SpinView. Connect the 5th (brown) pin to ground. Refer to [FLIR documentation](http://softwareservices.flir.com/FFY-U3-16S2M/latest/Model/public/DigitalIOControl.html) for more information regarding digital I/O.

If a different camera is to be used, ensure that it can take a digital signal to trigger recording. If this is not possible, begin camera recording before beginning session. Video recording will not be synced in this case.

### Schematic

![wiring-diagram](https://github.com/rodromalab/wheel/blob/master/hardware/wiring.png)


