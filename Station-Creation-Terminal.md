# Station Creation Terminal

The station creation terminal is where you will generate and modify your stations. The station creation terminal is located on the left-hand side of the home page. 

## Creating a New Station
To create a new station, you must complete the following steps:
1. Insert a name of the station in the upper-most box.

2. Insert a latitude in degrees in the second box. The expected value is the location in degrees as a float (i.e 41.12345 as opposed to 41d07m24.42s). The latitude must be between -90 < l < 90.

3. Insert a longitude in degrees in the third box. The expected value is the location in degrees as a float (i.e -71.12345 as opposed to -71d07m24.42s). The latitude must be between -180 < l < 180

If all of the values are entered correctly without error, press the "Save Station" Button to create the station. If the station is created successfully, the station will populate onto the map. If the station is close to another station, a green circle might be shown on the screen. Clicking the green circle or zooming in on will show the stations close to each other. 

Once a pattern is uploaded, click the submit pattern to generate the antenna for the selected station. 

## Adding an Antenna to a Station
You can add antennas to each generated station by first selecting the station from the drop down box directly below the "Save Station" button. For this drop-down menu to work, you must first have created a station. When a station is selected, the values in the boxes above will change to reflect which station has been selected. 

The antenna number field, which is directly below the station selection drop down menu expects a positive integer greater than 0. Antennas do not need to be added in order. If an antenna does not have a measured pattern, do not add it to the station until a pattern is measured. The pattern must be a CSV and conform to the expected format. See the minimal working example for expected format of calibration file. 
