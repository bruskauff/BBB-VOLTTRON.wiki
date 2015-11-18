# Utility Agent
The utility agent is used to set hourly costs of energy. 
## Message Publishing
Messages are published to the message hub with:  
* topic = 'utility/cost_info'
* message = [cost_level, cost]

## Settings File
The **settings.py** file is used to set the interval the utility cost information is published at (in seconds). Change this parameter before installing the agent. An appropriate range to set the publish interval is 1 second to 5 minutes. A smaller interval will allow the appliance to respond quicker to changes in energy costs, but it will take more processing power from the BBB.
     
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