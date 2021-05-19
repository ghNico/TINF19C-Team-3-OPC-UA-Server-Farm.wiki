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

This module documentation is written by [Niklas Huber](https://github.com/Detil12340) and developed and implemented by [Nico Fischer](https://github.com/ghNico) and [Philipp Förster](https://github.com/PhilippFoerster).

# <a name="1"></a> 1. Scope
The Module Documentation (MOD) describes the architecture, the interfaces and the main features of the module. It also describes the module/component test including the results. It can also serve as a programming or integration manual for the module. If there are some risks related to the module itself, they shall be noted and commented within this document.


# <a name="2"></a> 2. Definitions
**AML** Automation Markup Language

**SAS** System Architecture Specification

**SRS** System Requirements Specification

**STP** System Test Plan

**STR** System Test Report


# <a name="3"></a> 3. Module Requirements

## <a name="3-1"></a> 3.1 User View
From the user point of view the Logger module should implement the following aspects:

1. Log informations, warnings and error messages regarding the selection of the AML configuration files.

2. Log informations, warnings and error messages regarding the parsing process.

3. Log informations, warnings and error messages regarding the starting, running and shuting down of the server farm.

4. Providing a Logfile where all the logs are stored.

## <a name="3-2"></a> 3.2 Requirements
The Logging module is linked with the requirements described in LF60. It states that the module requires to set up a possibility to provide the user with error and event information via the command line or in a logfile. The Logger writes all logs in a logfile. 
The logs of the hole system will be stored in a logfile.

## <a name="3-1"></a> 3.3 Module Context
The Logging module interacts with most of the other modules. It is called every time an error occurs, a warning must be displayed or information about the program sequence should be logged.

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/Module%20Documentation/Logger.png)


# <a name="4"></a> 4. Analysis
This module deals with warnings, error messages and logging information about the program. This information shall be understandable to users and developers and should be displayed in an Logfile and in the "User Interface".


# <a name="5"></a> 5. Design
The logging module is divided into two different parts. 

The first part is a logfile which is created in the same directory as the server farm itself. The workflow for each AML configuration file is the following:

During the parsing process of the "Parser" module the AML configuration files are checked for InstanceHierarchy´s and SystemUnitClassLib´s. If no InstanceHierarchy and SystemUnitClassLib is existing the Logger write an corrosponding error log in the logfile that the parsing process failed with error note that the AML configuration file contains no Instance Hierarchy or System Unit Class Lib. If at least one InstanceHierarchy or SystemUnitClassLib is existing the module logs the successfull serverbuild with the corrosponding configuration file and the port of the server.




 
The second part is the OPC UA build-in logger (part of [open62541](https://github.com/open62541/open62541)), which is available in the User Interface via terminal.


## <a name="5-1"></a> 5.1 Risks
The greatest risk is that an error occur during the logging process. So that the logging process do not work correctly. In that case the user is not able to see the logs correctly. 

# <a name="6"></a> 6. Implementation

Since all the required functionality was known beforehand and is described in chapter 5 the module simply implements all the listed features.
The OPC UA build-in logger is already implemented in [open62541](https://github.com/open62541/open62541).


# <a name="7"></a> 7. Module Test
The system tests cover the whole functionality of this program contain tests to guarantee the correct function of this module as well. The system test plan or chapter 9.3 provides more information about these tests.


# <a name="8"></a> 8. Summary
The module implements the requirements completely. If an error during the logging process occurs, no information can be shown to the user, because this module is responsible for error documentation. However this module implements a state-of-the-art logging mechanism for desktop environments and therefore no enhancements are currently needed.


# <a name="9"></a> 9. Appendix
## <a name="9-1"></a> 9.1 References
- [SRS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Requirements-Specification)
- [SAS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Architecture)
- [STP](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestplan)
- [STR](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestreport)


## <a name="9-2"></a> 9.2 Code
The source code of this module is located in the same file as the "Server Host". So the source code can be found [here](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/SOURCE/MOD_001_Core_Library/SUBMOD_001_002_Server_Host/serverfarm.cpp).

## <a name="9-3"></a> 9.3 System Test Cases

### 9.3.1 <TD-001-001> DEMO

| Testcase ID:   | TC-00X-00X |
|----------------|:----------:|
| Testcase Name: |            |
| Req.-ID:       |            |
| Description    |            |

Test Steps:

| Step | Action | Expected result |
|------|:------:|-----------------|
| 1    |        |                 |
| 2    |        |                 |
| 3    |        |                 |
| ...  |        |                 |

