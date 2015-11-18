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
## Configuration File
Currently the cost information for various times throughout the day are stored as a library in the **utilityagent.config** file. Right now there are 24 distinct hours. A time of use (TOU) schedule can be implemented as shown in the example config file. Past real time scheduling information can be used to update on the hour with a few tweaks in the **agent.py** file.  
  
The library sets the cost level to 'low' 'medium' or 'high' as shown below.  
`"0": "low",`  
`"1": "low",`  
`"2": "low",`  
  
It also assigns a value to each cost level as shown below.  
`"low": 0.04083,`  
`"medium": 0.10395,`  
`"high": 0.27139`  
## Dependencies
The utility agent requires the python modules **logging, sys, and time**. These should already be included.
## Future Possibilies
Right now the utility agent merely publishes the cost information of power from a known utility company program. In the future this agent may be replaced with an agent that actually communicates with the utility company. It may also be replaced by a simulated utility company agent.