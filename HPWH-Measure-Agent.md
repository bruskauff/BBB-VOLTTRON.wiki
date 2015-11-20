# HPWH Measure Agent
The measure agent is used to measure the upper and lower thermocouple temperatures in the water tank as well as the overall power consumption of the unit.
## Readings
### Temperature
Temperature readings are read via SPI interface with two MAX31855 breakout boards from AdaFruit. A moving average is used to stabilize the readings. The details for this can be adjusted in the settings file as described below.  
Power is read from a 0-10VDC signal, using a 5K and 1K resistor as a voltage divider. The message agent does not require inputs from any other agents.
## Message Publishing
Messages are published to the message hub with:  
* topic = 'measure/temp'
* message = [temp_up, temp_low]
* topic = 'measure/pow'
* message = [power]

## Settings File
The **settings.py** file is used to set the interval of measuring and publishing as well as the details for the moving average. Change these parameters before installing the agent.  
  
The temperature interval determines how often the agent records temperature while the publish temperature interval determines how often the agent publishes the temperature information.
  
`temp_int = 0.2`  
`pub_temp_int = 5`  
  
The power interval determines how often the agent records power while the publish power interval determines how often the agent publishes the power information.  
    
`pow_int = 1`  
`pub_pow_int = 1`  
  
Seconds is used to set how many seconds of data to include in the moving average. **Note that total samples in mvg avg = seconds * 1/temp_int**  
  
`seconds = 5`
## Dependencies
The utility agent requires the python modules **logging and sys**. These should already be included. In addition **PyBBIO** will need to be installed while VOLTTRON is active. If it is installed before VOLTTRON is running it will not be referenced. Instructions for installing it can be found [here.](https://github.com/graycatlabs/PyBBIO/wiki/Installing-PyBBIO)  
The agent also requires the Adafruit BBIO software for the SPI interface. This BBIO module is used instead of PyBBIO because it has the option of using software SPI rather than harware SPI. Details for installation can be found [here.](https://learn.adafruit.com/max31855-thermocouple-python-library/software)
## Future Possibilies