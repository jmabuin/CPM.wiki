#Deploying example#

We will put here an example of how to deploy CPM in a computing cluster. Let's assume that we have a computing cluster composed by a master node and two computing nodes, and the user connects to the master node from his/her PC by using SSH.
![Deploying1](https://github.com/jmabuin/CPM/blob/master/doc/Images/Deploying1.png)
The CPM tools we need to build in each one of these computers are:
1. **In the user PC** - Here we only need the client tool, this is, the MonitoringProcesses tool. To build it, the user can go to the CPM main directory and run `make` (with this ), or go to the /src/MonitoringProcesses/ and also run `make`.