#Deploying example#

We will put here an example of how to deploy CPM in a computing cluster. Let's assume that we have a computing cluster composed by a master node and two computing nodes, and the user connects to the master node from his/her PC by using SSH.
![Deploying1](https://github.com/jmabuin/CPM/blob/master/doc/Images/Deploying1.png)
The CPM tools we need to build in each one of these computers are:

* **In the user PC** - Here we only need the client tool, this is, the MonitoringProcesses tool. To build it, the user can go to the CPM main directory and run `make`, or go to the /src/MonitoringProcesses/ and run `qmake` and then `make`.

* **In the Master Node** - Here the user needs to have the **MonitoringMasterDaemon** and the **MonitorinAgentDaemon** running. To build this two programs we need to SSH into the master node and download the **CPM** source code. After that, enter into the **CPM** directory and run `make MonitoringAgent && make MonitoringMaster`. The next step is to enter into the /CPM/build/ folder and run *./MonitoringMaster* and *./MonitoringAgent*.

```bash
git clone https://github.com/jmabuin/CPM.git
cd CPM
make MonitoringAgent && make MonitoringMaster
cd CPM/build/
./MonitoringMaster
./MonitoringAgent
```
* **In the Computing Nodes** - In these nodes we need to have the *MonitoringAgent* running. For that, we can copy the executable from the Master Node (typically the master and computing nodes have the same architecture) our build it in the computing node. For the first option:
```bash
scp CPM/build/MonitoringAgent computing1:~/MonitoringAgent
ssh computing1
./MonitoringAgent
```

For the second option:
```bash
scp -R CPM computing1:~/
ssh computing1
cd CPM && make clean && make MonitoringAgent
cd build
./MonitoringAgent
```

This step has to be done also in the other Computing Node.

#Start Measures#
To start taking measures, the user needs to start the client program. For that, he/she has to go to the CPM build folder and run `./MonitoringProcesses`.
```bash
cd CPM/build/
./MonitoringProcesses
```
The next step is to configure the client. To do it, the user has to click on File -> Configuration. This will open the configuration window.
![Configuring](https://github.com/jmabuin/CPM/blob/master/doc/Images/Configuring.png)
Here the parameters for this example will be:

1. Cluster Node List - Usual Nodes: MasterNode
2. Cluster Node List - Nodes Behind Master Node: computing1 and computing2
3. Process Owner: The username of the process owner, this is the user that opens the SSH connection with the master node.
4. Process name: The name of the process. If it is an MPI job, this will be the name of the program `./Program`. If it is a Hadoop job, the user can look for the string "container_"
5. Process starts with: In the case of an MPI job, it will be the same than in the previous field. in the case of a Hadoop job, their processes usually starts with the location of the java executable.

After configure the client and save the settings, the user only has to click on Start and, if the job is running, the program will start to get data from the cluster.