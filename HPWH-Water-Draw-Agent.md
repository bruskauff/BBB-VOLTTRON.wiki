# HPWH Water Draw Agent
The water agent is used to actuate the solenoid controlling the water draw.
## Message Receiving
The water draw agent looks for messages from the user agent with:  
* topic = 'user/waterdraw'
* message = [state]

## Dependencies
The utility agent requires the python modules **logging and sys**. These should already be included. In addition **PyBBIO** will need to be installed while VOLTTRON is active. If it is installed before VOLTTRON is running it will not be referenced. Instructions for installing it can be found [here.](https://github.com/graycatlabs/PyBBIO/wiki/Installing-PyBBIO)
## Future Possibilies