- [1. Introduction](#1.)
  - [1.1 Product Environment](#1.1)
  - [1.2 Use Case](#1.2)
    - [1.2.1 <UC.001> Set server profiles](#1.2.1)
    - [1.2.2 <UC.002> Starting server farm](#1.2.2)
    - [1.2.3 <UC.003> Testing OPC UA Client(s)](#1.2.3)
- [2. Product Requirements](#2.)
  - [2.1 /LF10/Command Line Interface](#2.1)
  - [2.2 /LF20/File validation](#2.2)
  - [2.3 /LF30/Server configuration](#2.3)
  - [2.4 /LF40/Server startup](#2.4)
  - [2.5 /LF50/Server shutdown](#2.5)
  - [2.6 /LF60/Logging](#2.6)
- [3. Product Data](#3.)
  - [3.1 /LD10/Configuration File in CAEX 3.0](#3.1)
  - [3.2 /LD20/OPC UA Server Profilers](#3.2)
- [4. Non-Functional Requirements](#4.)
  - [4.1 /NF10/Open62541-Stack](#4.1)
  - [4.2 /NF20/System with CAEX 3.0 parser](#4.2)
  - [4.3 /NF30/OPC UA Client-Expert](#4.3)
  - [4.4 /NF40/Logging](#4.4)
  - [4.5 /NF50/Command Line Interface](#4.5)
  - [4.6 /NF60/License](#4.6)
- [5. References](#5.)

The System Requirements Specification is written by [Nico Fischer](https://github.com/ghNico).

# <a name="1."></a> 1.	Introduction	
The goal of this project is to develop a Server farm which supports the testing of OPC UA Cli-ents. The Server farm should provide multiple virtual OPC UA Server via Network. These virtu-al OPC UA Server profiles should be parameterizable via an AutomationML configuration file (in CAEX 3.0).  In conclusion, the software should simulate multiple OPC UA Servers on one computer for testing OPC UA Clients. The target group are developer and tester of applica-tions with OPC UA Client-Interface. The documentation of the software as well as the docu-mentation of the development and project is also part of the goal.
## <a name="1.1"></a>1.1.	Product Environment
PC UA (Open Platform Communications United) is a standardized and safe exchange of data and information for industry automation between machines, devices, computers and services from different industry sectors. Therefore, it is independent of programming languages, oper-ating systems and system suppliers [1].

The main parts of an OPC UA environment are an OPC server and client. The server is the foundation of the OPC communication, it implemented the OPC interfaces. The client is the logical counterpart to the server and can get data from it. An OPC test client is a special client that can test the function and configuration of an OPC server [2]. In the context of this project, OPC UA Client-Expert [3] will be used as test client.

With CAEX 3.0 in AutomationML (AML) an OPC server can be configured. AML is short for Au-tomation MarkUp Language and it is the connecting element for the seamless automation planning. For that AML describes automation plans as objects and use various standards to describes them. The relevant standard in the context of this project is CAEX 3.0. It is used as to describe hierarchical structures and links. It is also XML based, a meta data format and it is standardized in IEC 62424. 

This OPC UA server backend will be implemented via open62541-Stack. It is an open source implementation of OPC UA in the programming languages C99 and C++98, it´s platform inde-pendent. For that open62541 provides tools to implement OPC UA clients and servers [4]. 


The server farm will be running via one system. That means that all server profiles will be simulated via one device. And this server farm will be tested via the already mentioned test client. 
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Requirements%20Specification/Product%20Environment.PNG)	
## <a name="1.2"></a> 1.2.	Use Cases	
The software will implement an OPC UA Server farm, which runs on one device. The virtual OPC UA Servers will be parameterizable with the Server profiles. Each virtual Server will be able to be tested via OPC UA Client UA-Expert from the user.
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Requirements%20Specification/Usecase.PNG)
### <a name="1.2.1"></a>1.2.1.	<UC.001> Set server profiles	
| **Related Business Process:** | <BP.001>: Simplified testing of OPC UA clients |
| ------------- | ------------- | 
| **Use Case Objectives:** | User wants to set server profiles before starting the server farm. |
| **System Boundary:** | Server farm and profiles itself are the system boundary. |
| **Precondition:** | OPC UA server profiles must be defined, User know what kind of profile he needs |
| **Postcondition on success:** | Server profiles must work with the server farm |
| **Involved roles:** | User, OPC UA server profiles and OPC UA servers (Server farm). |
| **Triggering Event:** | User want to select the server profiles before starting the server farm |
### <a name="1.2.2"></a>1.2.2.	<UC.002> Starting server farm	
| **Related Business Process:** | <BP.001>: Simplified testing of OPC UA clients |
| ------------- | ------------- | 
| **Use Case Objectives:** | User wants to set server profiles before starting the server farm. |
| **System Boundary:** | Server farm is the system boundary. |
| **Precondition:** | The selected profiles must be loaded into the OPC UA servers |
| **Postcondition on success:** | The servers must be starting without errors. |
| **Involved roles:** | User, OPC UA server profiles and OPC UA servers (Server farm). |
| **Triggering Event:** | User want to start the server farm with already selected profiles. |
### <a name="1.2.3"></a>1.2.3.	<UC.003> Testing OPC UA Client(s)
| **Related Business Process:** | <BP.001>: Simplified testing of OPC UA clients |
| ------------- | ------------- | 
| **Use Case Objectives:** | User wants to set server profiles before starting the server farm. |
| **System Boundary:** | The running server farm is the system boundary. |
| **Precondition:** | OPC UA servers must be started with the selected profiles, Installation of test client |
| **Postcondition on success:** | The servers must run without errors. |
| **Involved roles:** | User, OPC UA server profiles and OPC UA servers (Server farm). |
| **Triggering Event:** | Start of the testing with the test client. And starting the server(s) with the fitting profile(s). |

# <a name="2."></a>2.	Product Requirements
The following functionalities shall be supported by the system.	
## <a name="2.1"></a>2.1.	/LF10/Command Line Inteface
The User can interact with the tool via command line for ease of use and automatability. The
implementation of a graphical user interface (GUI) is optional. The user can specify a configuration
file.
## <a name="2.2"></a>2.2.	/LF20/File validation
The specified configuration file is checked for validity.
If errors occur they will be logged.
## <a name="2.3"></a>2.3.	/LF30/Server configuration
The Server shall be configured according to the specified configuration file.
## <a name="2.4"></a>2.4.	/LF40/Server startup
The server starts after the configuration finished successfully.
## <a name="2.5"></a> 2.5.	/LF50/Server shutdown
The server stopps after external interupt.
## <a name="2.6"></a>2.6. /LF60/Logging
Errors and Events shall be logged to the command line interface or in a logfile.

# <a name="3."></a>3.	Product Data	
## <a name="3.1"></a>3.1	/LD10/Configuration File in CAEX 3.0	
The system, respectively the multiple virtual servers shall be able to be configured via an AutomationML-configuration file in CAEX 3.0
## <a name="3.2"></a>3.2	/LD20/OPC UA Server Profilers	
The software should provide 10 meaningful and high bandwidth OPC UA server profiles.

# <a name="4."></a>4.	Non-Functional Requirements	
This section describes the non-functional requirements for the product. 
## <a name="4.1"></a>4.1	/NF10/Open62541-Stack	
The system shall be implementing the OPC-UA-Backend with open62541-Stack.
## <a name="4.2"></a>4.2	/NF20/System with CAEX 3.0 parser
The system shall be using a CAEX 3.0 parser.	
## <a name="4.3"></a>4.3	/NF30/OPC UA Client-Expert	
The software should support the OPC UA Client UA-Expert as test client.
## <a name="4.4"></a>4.4	/NF40/Logging	
The software should write into a separate logfile and in the command line.
## <a name="4.5"></a>4.5	/NF50/Command Line Interface
The software shall support at least a command line interface.	
## <a name="4.6"></a>4.6	/NF60/License	
The software is licensed under the MIT License [5].

# <a name="5."></a>5.	References	
[1] https://www.industry-of-things.de/was-ist-opc-ua-definition-architektur-und-anwendung-a-727188/

[2] https://www.opc-router.de/was-ist-opc-ua/#OPC-Foundation-Video

[3] https://www.unified-automation.com/products/development-tools/uaexpert.html

[4] https://open62541.org/doc/open62541-current.pdf

[5] https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/LICENSE


