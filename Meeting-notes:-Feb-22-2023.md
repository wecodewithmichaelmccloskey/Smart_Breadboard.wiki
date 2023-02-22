In Progress:
* Michael created demo file and ran it without errors, see #24: Moved to review (assigned to Fatiha to review)
* Michael created dummy functions for the touchscreen and tested with the demo file without errors, see #12: Moved to review (assigned to Cree to review)
* Michael created a schematic and provided photos for connecting the touchscreen to the pi, see #8: moved to review (assigned to Fatiha to review)
* Michael showed what happens when the lcd is powered on, but was unable to get an example file running for testing the liveness of the touchscreen, see #22: left in progress
* Michael was unable to fill in the dummy functions for the touchscreen, as this depended on testing the liveness  of the touchscreen, see #14
    * This issue was further broken down into each of the functions that needed to be filled in, see #26, #27, #28, #29: left in progress
* Fatiha checked that matrix driver was alive, see #25: Moved to Done (Reviewed by Michael in class)
* Fatiha attempted to get working code for the Matrix Driver, see #7: left in porgress
    * Certain dummy functions were not necessary (configureCommandRegister), and needed to add two new functions for application (turnOffAll, runLEDDebug). Was able to to get LEDs to light up individually.
    * Still to do: leaning up the code, further testing to possibly expand matrix, begin working on the documentation
* Cree finished the Current Sensor Dummy Functions, see #11: moved to in review (assigned to Fatiha to review)
* Cree made instructions for the Current Sensor Pi connections, see #18: moved to in review (assigned to Michael to review)
* Cree worked on testing the liveness of the current sensor, see #23: left in progress
    * Was previously attempting to use i2c, but now using analog output 
    * Able to see output using discovery 2, but still need to connect and validate connecting to pi through ADC
* Cree was unable to finish the working code as the liveness was not yet validated, see #19: left in progress

In Review (those left in review were not assigned to be reviewed by anyone last week for some reason):
* Matrix Driver Dummy Functions, see #5: left in review (assigned to Michael to review)
* Matrix Driver Instructions, see #6: left in review (assigned to Cree to review)
* Solder pins to Current Sensor, see#21: moved to done (reviewed by Michael in class)

ToDo:
* Touchscreen validation with tests that will prove suitability for planned application, see #16: moved to in progress (assigned to Michael)
* Preparing detailed instructions for how to use the touchscreen, see #15: moved to in progress (assigned to Michael)
* Matrix validation with tests that will prove suitability for planned application, see #10: moved to in progress (assigned to Fatiha)
* Preparing detailed instructions for how to use the matrix driver, see #9: moved to in progress (assigned to Fatiha)
* Current Sensor validation with tests that will prove suitability for planned application, see #17: moved to in progress (assigned to Cree)
* Preparing detailed instructions for how to use the current sensor, see #13: moved to in progress (assigned to Cree)
