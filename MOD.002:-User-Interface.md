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

**UI** User Interface

**GUI** Graphical User Interface

**SAS** System Architecture Specification

**SRS** System Requirements Specification

**STP** System Test Plan

**STR** System Test Report


# <a name="3"></a> 3. Module Requirements

## <a name="3-1"></a> 3.1 User View
From the user point of view the UI should complete the following tasks:

1. Offer the possibility to upload AML files for the configuration of the same amount of servers.

2. Give the user the ability to start the server farm with the selected AML configuration files.


## <a name="3-2"></a> 3.2 Requirements
The functional requirement mentioned in the SRS LF10 is implemented by the User Interface.

According to LF10, the user should have the possibility to interact with the tool at least via a command-line interface. A graphical user interface is optional. By interaction is meant that the user can select the AML configuration file for each server. Due to the omission of the exam, it was decided to develop the optional GUI but due to a migration problem from Windows to Linux, the implementation of it was canceled. But a short documentation about it is located [here](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/MOD.004:-Graphical-User-Interface).


## <a name="3-1"></a> 3.3 Module Context
The module offers an interface to select multiple AML configuration files and start a virtual server farm with them. The UI needs the file for each server, those parameters are required by the "Core Library" to start the servers with the correct properties. The maximum number there are no hardcoded maximum of servers. If all the inputs are correct (it must be a .aml file), it passes all information to the "Server Host" and starts the server farm starting the process. During that process, the UI transmits all logs to the "Logger".

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/Module%20Documentation/UI.png)


# <a name="4"></a> 4. Analysis
This module is all about providing a UI to the user to start and shut down the server farm. For that, the UI must provide the user with the interaction capabilities described in chapter 3.

In order for the user to be able to give the required input, corresponding input options must be available. The required input results from the starting process of the server farm, the configuration files for the servers. The AML configuration file must be a .aml file. If something went wrong during the process the user is able to see the error in the "Logger".

In order to ensure that the server farm can start successfully, the inputs must be valid. This is checked in the corresponding modules, not in the UI.

Furthermore, the user needs the ability to start the servers (and shut them down later) and he must be informed of any problems that occur or of the completion of the conversion.

# <a name="5"></a> 5. Design

This module is designed to start, monitor, and shut down the server farm. 

Therefore the user needs to execute the server farm file with at least one AML configuration file as a parameter. The only limitation for the number of configuration files is the port range and maybe the hardware power. There is no hardcoded limit in this project. The "Logger" module is logging all important events that occur during that process. 

It also must be possible to shut down the server farm. Therefore the user is able to shut down the complete server farm but it is not possible to shut down an individual server.


## <a name="5-1"></a> 5.1 Risks
The biggest risk is that a second server farm is started by the user. Due to the fact that a server farm is already running the ports for the second one are blocked. Normally this error is caught by the system (Error Binding Server Socket). During that process, the first, already running server farm will still run without a problem.


# <a name="6"></a> 6. Implementation
Since all the required functionality was known beforehand and is described in chapter 5 the module simply implements all the listed functions.


# <a name="7"></a> 7. Module Test
The system tests cover the whole functionality of this program contains tests to guarantee the correct function of this module as well. This module is tested within the "Core library". So the corresponding tests can be found in [chapter 9.3 of the Core Library](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/MOD.001:-CoreLibrary#9-2) or in the [STR](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestreport)


# <a name="8"></a> 8. Summary
The module implements the requirements completely. It is sufficiently tested and deals with all errors by raising them to the caller or by using the logger module to inform the user.


# <a name="9"></a> 9. Appendix
## <a name="9-1"></a> 9.1 References
- [SRS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Requirements-Specification)
- [SAS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Architecture)
- [STP](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestplan)
- [STR](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestreport)


## <a name="9-2"></a> 9.2 Code
The source code of this module is located in the same file as the "Server Host". So the source code can be found [here](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/SOURCE/MOD_001_Core_Library/SUBMOD_001_002_Server_Host/serverfarm.cpp).
