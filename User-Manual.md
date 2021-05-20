## Table of Contents:

* [1. Glossar](#1)
* [2. Introduction](#2)
* [3. Installation](#3)
    * [3.1 Preparations](#3.1)
    * [3.2 Installation](#3.2)
* [4. Starting Server Farm](#4)
* [5. Add Servers to the Test Client](#5)
* [6. Shut down Server Farm](#6)



The goal of this User Manual is to guide the user through the installation of this project. And explain the main features of it.
It is written by [Niklas Huber](https://github.com/Detil12340) and [Nico Fischer](https://github.com/ghNico).


# <a name="1"></a> 1. Glossar
**AML:** Automation Markup Language is an open standard data format for storing and exchanging plant planning data.

**OPC UA:** Open Platform Communications Unified Architecture is a standard for data exchange as a platform-independent, service oriented architecture.

**Open65241:** Open-source implementation of OPC UA


# <a name="2"></a> 2. Introduction
This server farm can be used with no further knowledge, but to make changes or to adapt the code to a different problem, you need experience in C++ and Linux. Also, a deep dive into OPC UA code structure is helpful. This topic is absolutely not beginner-friendly so keep that in mind.

The main purpose of the software is the simulation and testing of multiple virtual OPC UA servers which are simulated on one system. Each server can be configured via separate profiles and will start after finishing the configuration. From a user perspective, the main use case of this software is testing clients with the simulated servers.

# <a name="3"></a> 3. Installation
Tested and developed on a Debian Based Ubuntu Machine.

## <a name="3.1"></a> 3.1 Preparations

The server farm uses the open62541(https://github.com/open62541/open62541) stack to create OPC UA Servers. So you need to install it from [source](https://open62541.org/doc/current/installing.html) or use the [compiled versions](https://open62541.org/releases/) of them. In both cases an **open62541.c** and **open62541.h** file is needed for using the OPC UA Server Farm. You can find both files also in our [Git](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/tree/master/SOURCE/MOD_001_Core_Library/SUBMOD_001_002_Server_Host).

You also need **g++** and your **AML configuration files** (.aml file with at least one InstanceHierarchy or SystemUnitClassLib) for each server. If you need test AML files you can find them [here](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/tree/master/EXECUTABLE/AML%20configuration%20files).

For testing the Server farm the [OPC UA Client UA-Expert](https://www.unified-automation.com/products/development-tools/uaexpert.html) can be used. So you need to install it. 

## <a name="3.1"></a> 3.2 Installation 

1. Create a new directory for the project (recommendation)

2. Download all files from [this directory](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/tree/master/EXECUTABLE/Installation) in the new directory

   Your directory should look like this:
   ![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/directory.png)
   
   And your parser directory should look like this:
   ![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/parser-directory.png)

4. Move your AML configuration files in the same directory as the serverfarm.cpp file (recommended). 


## <a name="4"></a> 4. Starting Server Farm

1. To compile the serverfarm use the command:
   `g++ -pthread parser/parser.cpp parser/pugixml.cpp open62541.c serverfarm.cpp -o myServerFarm`

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/compileServerfarm.png)
 

2. To start the serverfarm simply execute it using 
   `./myServerFarm <pathtofile1> <pathtofile2> <pathtofile3> ...`

   Example:

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/startServerFarm.png)

   You can start multiple servers, the only limitation is your port range, or eventually your hardware.

### Comment:

During initialization, a logfile is created in the same path, as the serverfarm will be. 

Following screenshot shows the logs of an example logfile:

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/logfile.png)

## <a name="5"></a> 5. Add Servers to the Test Client

Following is the workflow for testing the server farm with it:

1. Add Server to the Test Client:
![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/Testing_1.png)

2. Click on the "+" and enter the server address with port, like in the following picture:
![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/Testing_2.png)

3. Expand the structure of the server and select the server file and press "ok":
![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/Testing_3.png) 

4. Click on the connector to connect the server:
![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/Testing_4.png)

5. In the red box shows the AML structure (you can expand it):
![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/Testing_5.png)

You can set up the other servers in the Test client analog.

## <a name="6"></a> 6. Shut down Server Farm

For shutting down the server farm you need to use **ctrl + c** in the Terminal.

Example:

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/User%20Manual/shutdown.png)




