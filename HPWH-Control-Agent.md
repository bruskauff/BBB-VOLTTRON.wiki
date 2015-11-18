# HPWH Control Agent
The control agent is used to determine which mode of operation the HPWH should operate in. It controls the low voltage hardware connected to the HPWH.
## Message Receiving
The control agent looks for messages from the utility agent with:  
* topic = 'utility/cost_info'
* message = [costlevel, cost]
  
The control agent looks for messages from the user agent with:  
* topic = 'user/temp'
* message = [old_temp, new_temp]
* topic = 'user/state'
* message = [old_state, new_state]
* topic = 'user/sim_temp'
* message = [up_temp, low_temp]  
  
The control agent looks for messages from the measurement agent with:
* topic = 'measure/temp'
* message = [up_temp, low_temp]
* topic = 'measure/pow'
* message = [power]

## Message Publishing
Messages are published to the message hub with:  
* topic = 'control/status'
* message = [state, mode, desired_temp]

## Settings File
The **settings.py** file is used to set the interval of two different functions of the control agent. Change these parameters before installing the agent.  
  
The mode interval affects how often the agent checks to see if it needs to change its mode of operation.  
  
`mode_int = <seconds>`  
  
The publish interval affects how often the agent publishes it's mode of operation.  
  
`pub_int = <seconds>`
## Dependencies
The utility agent requires the python modules **logging and sys**. These should already be included. In addition **PyBBIO** will need to be installed while VOLTTRON is active. If it is installed before VOLTTRON is running it will not be referenced. Instructions for installing it can be found [here.](https://github.com/graycatlabs/PyBBIO/wiki/Installing-PyBBIO)
## Future Possibilies