# Installing Agents
Installing Agents involves a little more than copying and pasting a folder. Below is a step by step process that describes what to do so any level of user will understand how to install these Agents. Included with some commands is two lines of code. The first line is the general form (syntax) and the second line is a specific example. DemandAgent is used as the example here.  
### Update local copy of BBB-VOLTTRON
Navigate to where you store the local copy.  
  
gen: `cd path/to/directory`  
ex: `cd Desktop/BBB-VOLTTRON`
  
Update your copy.  
  
`git pull`  
  
Go back to your home directory.  
  
`cd ~`  
### Copy Agent directory into VOLTTRON's 'Agents' folder
If you already have a version of the agent in your volttron you will need to remove it.  
  
gen: `rm -r path/to/volttron/directory/Agents/AgentFolder`  
ex: `rm -r volttron/Agents/DemandAgent`  
  
Copy the new version of your agent.  
  
gen: `cp -r path/to/directory/AgentFolder path/to/volttron/directory/Agents`  
ex: `cp -r Desktop/BBB-VOLTTRON/DemandAgent volttron/Agents`  
### Start VOLTTRON
Navigate to the VOLTTRON directory.  
  
gen: `cd path/to/volttron/directory`  
ex: `cd volttron`  
  
Activate & set up VOLTTRON.  
  
`. env/bin/activate`  
  
`volttron -l volttron.log -vv&'  
### Install the Agent.
Each agent has specific instructions and commands within their respective Install.txt files. They contain the commands to start volttron which should only be done once. DO NOT ACTIVATE AND SET UP VOLTTRON MORE THAN ONCE IF INSTALLING MULTIPLE AGENTS. They also contain three commands that will package, configure, and install their respective agent. An example of those three lines for Demand Agent are shown below:  
  
`volttron-pkg package Agents/DemandAgent`  
  
`volttron-pkg configure /tmp/volttron_wheels/demandagent-0.1-py2-none-any.whl Agents/DemandAgent/demandagent.config`  
  
`volttron-ctl install /tmp/volttron_wheels/demandagent-0.1-py2-none-any.whl`  
  
### Check the status of installation.
  
`volttron-ctl status`

### Need further help?
Feel free to contact me if you are having issues and I will help you troubleshoot. Note that I am not involved in the actual development of VOLTTRON, just Agents for a specific project I am working on. If you need help with VOLTTRON I recommend going to the main [page](https://github.com/VOLTTRON/volttron) and contacting them. They are much more knowledgable on the subject.