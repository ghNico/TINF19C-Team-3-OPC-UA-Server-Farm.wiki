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
    * [9.3 Module Test Cases](#9-3)

This module documentation is written by [Niklas Huber](https://github.com/Detil12340) and [Niclas Hörber](https://github.com/NiclasHoerber). It is developed and implemented by [Niclas Hörber](https://github.com/NiclasHoerber).

# <a name="1"></a> 1. Scope
The Module Documentation (MOD) describes the architecture, the interfaces and the main features of the module. It also describes the module/component test including the results. It can also serve as a programming or integration manual for the module. If there are some risks related to the module itself, they shall be noted and commented within this document.


# <a name="2"></a> 2. Definitions
**AML** Automation Markup Language

**GUI** Graphical User Interface

**SAS** System Architecture Specification

**SRS** System Requirements Specification

**STP** System Test Plan

**STR** System Test Report


# <a name="3"></a> 3. Module Requirements

## <a name="3-1"></a> 3.1 User View
From the user point of view the GUI should complete the following tasks:

1. Offer the possibility to upload a maximum of 10 AML file for the configuration of a maximum of 10 servers.

2. Give the user the ability to start the server farm with the selected AML configuration files.

3. Informing the user about errors, successfull starting and killing of the servers via the "Logger".


## <a name="3-2"></a> 3.2 Requirements
The functional requirements mentioned in the SRS LF10 and partly LF60 are implemented by the User Interface.

According to LF10 the user should have the possibility to interact with the tool at least via a command line interface. A graphical user interface is optional. By interaction is meant that the user can select the AML configuration file for each server. Due to the omission of the exam it was decided to implement the optional GUI.

The LF50 requirement describes that errors and events shall be logged to the user interface or in a logfile. Due to the implemention of the GUI the logs are only displayed in it.  

## <a name="3-1"></a> 3.3 Module Context
The module offers an interface to select multiple AML configuration files and start an virtual server farm with them. The GUI needs the file for each server, that parameters are requiredby the Core Library to start the servers with the correct properties. The maximum number of servers are ten. If all the inputs are correct (it must be an .aml file), it passes all informations to the "Server Host" and starts the server farm starting process. During that process the GUI shows also the logs which have arisen form this process.

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/Module%20Documentation/UI.png)


# <a name="4"></a> 4. Analysis
This module is all about providing a GUI to the user to start, monitor and shut down the server farm. For that the GUI must proviede the user with the interaction capabilities described in chapter 3.

In order for the user to be able to give the required input, corresponding input options must be available. The required input results from the starting process of the server farm, the configuration files for the servers. The AML configuration file must be an .aml file. If something went wrong during the process the user is able to see the logs of it in the GUI.

In order to ensure that the server farm can start successfully the inputs must be valid. This is checked in the corresponding modules, not in the GUI.

Furthermore, the user needs the ability to start the servers (and shut them down later) and he must be informed of any problems that occur or of the completion of the conversion.

# <a name="5"></a> 5. Design
DEMO

## <a name="5-1"></a> 5.1 Risks
DEMO


# <a name="6"></a> 6. Implementation
Since all the required functionality was known beforehand and is described in chapter 5 the module simply implements all the listed functions.

DEMO


# <a name="7"></a> 7. Module Test
See Module Test Cases chapter 9.3 for the module test.


# <a name="8"></a> 8. Summary
The module implements the requirements completely. It is sufficiently tested and deals with all errors by raising them to the caller or by using the logger module to inform the user


# <a name="9"></a> 9. Appendix
## <a name="9-1"></a> 9.1 References
- [SRS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Requirements-Specification)
- [SAS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Architecture)
- [STP](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestplan)
- [STR](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestreport)


## <a name="9-2"></a> 9.2 Code
The source code to this module can be found: DEMO

## <a name="9-3"></a> 9.3 System Test Cases

DEMO
