## Table of Contents:

* [1. Scope](#1)
* [2. Definitions](#2)
* [3. Module Requirements](#3)
   * [3.1 User View](#3-1)
   * [3.2 Requirements](#3-2)
   * [3.3 Module Context](#3-3)
* [4. Analysis](#4)
* [5. Design](#5)
    * [5.1 Risks](#5-1)
* [6. Implementation](#6)
* [7. Module Test](#7)
* [8. Summary](#8)
* [9. Appendix](#9)
    * [9.1 References](#9-1)
    * [9.2 Code](#9-2)

This module documentation is written by [Niklas Huber](https://github.com/Detil12340) and developed and implemented by [Nico Fischer](https://github.com/ghNico) and [Philipp Förster](https://github.com/PhilippFoerster).

# <a name="1"></a> 1. Scope
The Module Documentation (MOD) describes the architecture, the interfaces, and the main features of the module. It also describes the module/component test including the results. It can also serve as a programming or integration manual for the module. If there are some risks related to the module itself, they shall be noted and commented within this document.


# <a name="2"></a> 2. Definitions
**AML** Automation Markup Language

**SAS** System Architecture Specification

**SRS** System Requirements Specification

**STP** System Test Plan

**STR** System Test Report


# <a name="3"></a> 3. Module Requirements

## <a name="3-1"></a> 3.1 User View
The task of the Server Host is to handle the servers. This means to load the right properties from parsed AML configuration file, start the servers and stop them if required. It also gets the configuration file from the "User Interface" and gives it for parsing to the "Parser". The logs from the "Parser" and itself are also sent by the "Server Host" to the "Logger" module. 

From the user point of view the Server Host should complete the following tasks:

1. Receive and forward the configuration file to the "Parser"

2. Get the parsed file back from the "Parser"

3. Select and load the right properties for configuration

4. Start the servers with the configurations

5. Shut down the serves if required

6. Give all logs during the other steps to the "Logger" module


## <a name="3-2"></a> 3.2 Requirements
The functional requirements mentioned in the SRS LF30 partly, LF40, and LF50 are implemented by the Server Host module.

According to the LF30 requirement, the server shall be configured according to the specified configuration file. To do that first the file must be parsed in a format, the server can work with. This part is not handled in this module. The second part is to select the relevant properties and start the server(s) with them. This is the part of the requirement the Server Host is responsible for.

The LF40 describes the starting of the server. Before the server(s) is starting the configuration (LF30) must be successfully completed. Then the "Server Host" starts the server(s).

The LF50 requires to implement the server shutdown after an external interrupt. An external interrupt can be e.g. that the user wants to shut down the server.   


## <a name="3-1"></a> 3.3 Module Context
The Server Host is one of the most important parts of the system because it is responsible to handle the servers, load the configuration for each server, start them, and shut them down. It also gives the "Parser" the configuration file and sends the logs to the corresponding module.
It is part of the "Core Library" module, so naturally, it works together with the "Parser". The Server Host gets the unparsed AML configuration file from the "User Interface" and gives it to the "Parser". After the parsing process, it gets the parsed file back. When the starting process of the server(s) with the corresponding configuration was successful, the test client can connect to them. The trigger to start this module is given from either the "Core Library".

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/Module%20Documentation/Server%20Host.png)

# <a name="4"></a> 4. Analysis

The first step is to get the AML configuration files from the "User Interface" and give it to the other submodule "Parser". 

The next two steps are the main task of this module: Select all relevant properties from the parsed files and start the servers with them.

At last, the servers are shut down. 


# <a name="5"></a> 5. Design
This module is designed to give the parser files for parsing, select properties from the parsed files, start the servers with them and finally shut them down.

In order to start the process the "User Interface" must trigger it.

After getting the parsed AML configuration file back from the parser the workflow is the following: 
1. Search for InstanceHierarchy´s and SystemUnitClassLib´s recursively in the AML configuration file

2. Add all InternalElement´s, Attribute´s, ExternalInterface´s, SystemUnitClasse´s and RoleRequirement´s

3. Start the Server with the selected properties

The servers are running until they are all shut down with ctrl + c in the terminal.

All these steps are functions that are implemented in the Server Host.

## <a name="5-1"></a> 5.1 Risks
The biggest risk of this module is that the ports for starting the servers are already occupied. Due to that, the whole functionality of this project is in danger because the server farm can´t start.


# <a name="6"></a> 6. Implementation
Since all the required functionality was known beforehand and is described in chapter 5 the module simply implements all the listed features.
For a more technical view please review the source code file [serverfarm.cpp](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/SOURCE/MOD_001_Core_Library/SUBMOD_001_002_Server_Host/serverfarm.cpp). There are inline comments for better understanding.

# <a name="7"></a> 7. Module Test
The system tests cover the whole functionality of this program contains tests to guarantee the correct function of this module as well. This module is tested within the "Core library". So the corresponding tests can be found in [chapter 9.3 of the Core Library](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/MOD.001:-CoreLibrary#9-2) or in the [STR](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestreport)


# <a name="8"></a> 8. Summary
This module implements all the necessary requirements and it is sufficiently tested. Relevant information regarding the parsing and the server starting/closing processes are logged to inform the user.


# <a name="9"></a> 9. Appendix
## <a name="9-1"></a> 9.1 References
- [SRS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Requirements-Specification)
- [SAS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Architecture)
- [STP](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestplan)
- [STR](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestreport)


## <a name="9-2"></a> 9.2 Code
The source code to this module can be found [here](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/tree/master/SOURCE/MOD_001_Core_Library/SUBMOD_001_002_Server_Host).


