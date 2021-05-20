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
* [7. Module Tests](#7)
* [8. Summary](#8)
* [9. Appendix](#9)
    * [9.1 References](#9-1)
    * [9.2 System Test Cases](#9-2)

This module documentation is written by [Niklas Huber](https://github.com/Detil12340) and developed and implemented by [Nico Fischer](https://github.com/ghNico) and [Philipp Förster](https://github.com/PhilippFoerster).

# <a name="1"></a> 1. Scope
The Module Documentation (MOD) describes the architecture, the interfaces, and the main features of the module. It also describes the module/component test including the results. It can also serve as a programming or integration manual for the module. If there are some risks related to the module itself, they shall be noted and commented within this document.


# <a name="2"></a> 2. Definitions
**AML** Automation Markup Language

**Test Client** for testing and developing the _OPC UA Client UA-Expert_ was used

**SAS** System Architecture Specification

**SRS** System Requirements Specification

**STP** System Test Plan

**STR** System Test Report



# <a name="3"></a> 3. Module Requirements

## <a name="3-1"></a> 3.1 User View
This Module is the most important Module because it handles the logic of the software. It validates the AML configuration file, parses it into the right format, loads the data from the parsed file into the corresponding server, starts and runs the servers, and shuts them down if required. This module contains the submodules "Parser" and "Server Host" both described in an additional module documentation. 

So from the users perspective, the module is supposed to:

1. Check if the file is valid

2. Parsing the selected configuration files to the right format.

3. Display the properties from configuration files in each server.

4. Start, run and shut down the simulated servers.

## <a name="3-2"></a> 3.2 Requirements

This module implements the following requirements: LF20, LF30, LF40, LF50.

According to LF20, the configuration files should be checked for validity. This means that it should be checked if the node structure in the configuration AML file is valid. This is handled in the submodule "Parser".

If the configuration file passed the file validation the server should be configurable with this file, like described in LF30. So the Parser gives the parsed file for configuration to the submodule server host.

LF40 is handled by the submodule Server Host. It starts the server and loads the corresponding properties from the configuration file into the server.

If the server should be stopped or shut down like in LF50 the Server Host submodule is handling this action. 


## <a name="3-1"></a> 3.3 Module Context
The Core Library is the most important module of the whole system because it contains the logic of the whole software. So all other modules work directly together with the Core Library.

The user selects at least one AML configuration file in the "User Interface". The selected files are given to the "Server Host" which forward it to the "Parser" who parses it into the right format and then gives the required properties from it to the "Server Host" for loading them into the servers. The Core Library also uses the module “Logger” to create and write logs.

To communicate with the user, this module uses its submodules. For instance, the "Server Host" loads the properties in the server, which can be seen with the test client.

All relevant events are logged via the "Logger".

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/Module%20Documentation/Core%20Library.png)

# <a name="4"></a> 4. Analysis
The Core Library module needs to be able to convert an AML configuration file into the format that can be load into an OPC UA server and start it.

Therefore, the module contains two other modules, the "Parser" and the "Server host", as well as other important information needed for loading and display data on the server. 

# <a name="5"></a> 5. Design

This module is designed to parse the AML configuration file(s), select the relevant properties from it, and start the server(s) (and shut them down).
Therefore the module and its submodules have the following workflow for each AML configuration file/server:

1. Get AML configuration file from the "User Interface"

2. "Server Host" give the file to the parser

3. "Parser" parses the file into an object and give it back to "Server Host"

4. Select the relevant properties for server start

5. Load the properties into the server and start it

6. Shut the server down if required  


## <a name="5-1"></a> 5.1 Risks
This module is the main part of the entire system, so the risk is the most important to be handled. It contains the “Parser” that is responsible for the parsing and the “Server Host” module whose result is needed to load into the server and thus to return something to the user. These modules are described separately, so their risks and how to handle them can be read in the mentioned module documentations.

However, this module contains the ruleset for parsing and loading the configuration file into the server. So it is necessary that the communication between the submodules work correctly. This means that it is very important that the parser sends the parsed file correctly to the "Server Host". The Communication with the other modules is also very important because if they don´t work correctly the whole system can work incorrectly. For example the communication with the "Logger". If that works not correct and the user is selecting a configuration file with wrong structure. The system would recognize the wrong structure and would try to write it into the logs. Due to the communication problem, it would write no or wrong logs. So the user isn´t able to see why the server isn´t starting. 


# <a name="6"></a> 6. Implementation
All features of this module are implemented in its submodules. So for more information about the implementation, see ["Parser"](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/SUBMOD.001.001:-Parser) and ["Server Host"](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/SUBMOD.001.002-Server-Host).


# <a name="7"></a> 7. Module Test
The system tests cover the whole functionality of this program contains tests to guarantee the correct function of this module as well. The system test plan provides more information about these tests.


# <a name="8"></a> 8. Summary
The Core Library module is the most important and powerful module of all. It fulfills a lot of tasks e.g. handling all servers workflow. But the logic and further details are described in the corresponding submodules "Parser" and "Server Host".


# <a name="9"></a> 9. Appendix

## <a name="9-1"></a> 9.1 References
- [SRS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Requirements-Specification)
- [SAS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Architecture)
- [STP](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestplan)
- [STR](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestreport)

## <a name="9-2"></a> 9.2 System Test Cases

### 9.3.1 <TC-001-001> File validation of valid input file

| Testcase ID:   |                                                                               TC-001-001                                                                               |
|----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Testcase Name: | File validation of valid input file                                                                                                                                    |
| Req.-ID:       | LF10, LF20, LF30, LF60                                                                                                                                                 |
| Description    | The test case verifies that errors are detected during the validation of the input file. A corresponding log file will be created containing information of the error. |

Test Steps:

| Step |                             Action                             | Expected result                                                                                        |
|------|:--------------------------------------------------------------:|--------------------------------------------------------------------------------------------------------|
| 1    | Install the OPC UA Server Farm and open the CLI.               | The OPC UA Server Farm is installed on the system and the CLI is open                                  |
| 2    | Select a valid input file to configure the Server with.        | The validation is executed successfully and the server will start configurated.                        |
| 3    | Then open the logs which can be found under:                   | The log file is open and contains information about the start up.                                      |
| 4    | Find the message that the server has been configured correctly | A Log message should be found within in the first few lines containing information about the start up. |

Testdata: TD-001-001

| Dataset | File                    | Validation | Permission Input | Permission Output |
|---------|:------------------------------------------------:|------------|------------------|-------------------|
| 1       | Balluff-BNI_PNT-508-105-Z015-CAEX30-20201207.aml | valid      | given            | given             |

### 9.3.2 <TD-001-002> File validation of invalid input file

| Testcase ID:   |                                                                               TC-001-002                                                                               |
|----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Testcase Name: | File validation of invalid input file                                                                                                                                   |
| Req.-ID:       | LF10, LF20, LF60                                                                                                                                                 |
| Description    | The test case verifies that errors are detected during the validation of the input file. A corresponding log file will be created containing information of the error |

Test Steps:

| Step |                                          Action                                         | Expected Result                                                                                          |
|------|:---------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------|
| 1    | Install the OPC UA Server Farm and open the CLI.                                        | The OPC UA Server Farm is installed on the system and the CLI is open.                                   |
| 2    | Select a valid input file to configure the server with.                                 | The validation is executed successfully and the server will start configurated.                          |
| 3    | Then open the logs which can be found under: <install-directory>/Serverfarm/LogFile.txt | The logfile is open and contains information about the start up.                                         |
| 4    | Find the message that the server has been configured correctly.                         | An error message should be found within in the first few lines containing information about the failure. |

Testdata: TD-001-002

| Dataset | File                    | Validation | Permission Input | Permission Output |
|---------|:------------------------------------------------:|------------|------------------|-------------------|
| 1       | Broken_Data.aml | invalid      | given            | given             |

### 9.3.3 <TC-001-003> Server Start-up with valid input file

| Testcase ID:   |                                                                               TC-001-003                                                                               |
|----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Testcase Name: | Server Start-up                                                                                                                                   |
| Req.-ID:       | LF10, LF20, LF30, LF40                                                                                                                                                |
| Description    | The test case verifies that input files are parsed correctly and can be read in the Test Client. |

Test Steps:

| Step |                                          Action                                         | Expected Result                                                                                          |
|------|:---------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------|
| 1    | Open the CLI and select two valid input file.                                       | The validation is executed successfully and the server will start configurated.                                   |
| 2    | Open the Test Client and connect to the started Servers with the Test Client.        | The started Servers are shown on the left side of the Test Client.                          |

Testdata: TD-002-001

| Dataset | File                   | Validation | Permission Input | Permission Output |
|---------|:------------------------------------------------:|------------|------------------|-------------------|
| 1       | KaffeMaschinen.aml | valid      | given            | given             |
| 2       | Test_aml.aml | valid      | given            | given             |


### 9.3.4 <TC-001-004> Server Shut-Down 

| Testcase ID:   |                                                                               TC-001-004                                                                               |
|----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Testcase Name: | Server Shut-Down                                                                                                                                   |
| Req.-ID:       | LF10, LF20, LF30, LF50                                                                                                                                                |
| Description    | The test case verifies that the server can be shut down using an external interrupt. |

Test Steps:

| Step |                                          Action                                         | Expected Result                                                                                          |
|------|:---------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------|
| 1    | Open the CLI and select two valid input files.                                      | The validation is executed successfully and the server will start configurated.                                   |
| 2    | Open the Test Client and connect to the started Servers with the Test Client.       | The started Servers are shown on the left side of the Test Client.                          |
| 3    | Using the CLI command “Ctrl+C” in the CLI.        | The Program Stops and the Servers should not be available anymore.                        |
| 4    | Try to reconnect to the now Shut Down Servers.    | The Servers are not reachable                         |

Testdata: TD-002-001

| Dataset | File                   | Validation | Permission Input | Permission Output |
|---------|:------------------------------------------------:|------------|------------------|-------------------|
| 1       | KaffeMaschinen.aml | valid      | given            | given             |
| 2       | Test_aml.aml | valid      | given            | given             |


### 9.3.5 <TC-001-005>  Server Start-up with ten different input files

| Testcase ID:   |                                                                               TC-001-005                                                                               |
|----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Testcase Name: | Server Shut-Down                                                                                                                                   |
| Req.-ID:       | LF10, LF20, LF30, LF40                                                                                                                                                |
| Description    | The test case verifies that input files are parsed correctly and can be viewed in the Test Client. |

Test Steps:

| Step |                                          Action                                         | Expected Result                                                                                          |
|------|:---------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------|
| 1    | Open the CLI and select ten valid input files.                                      | The validation is executed successfully and the server will start configurated.                                   |
| 2    | OOpen the Test Client and connect to the started Servers with the Test Client.      | The started Servers are shown on the left side of the Test Client.                          |


Testdata: TD-002-001

| Dataset | File                   | Validation | Permission Input | Permission Output |
|---------|:------------------------------------------------:|------------|------------------|-------------------|
| 1       | KaffeMaschinen.aml | valid      | given            | given             |
| 2       | Test_aml.aml | valid      | given            | given             |
| 3       | 10Level_Last6Attri.aml | valid      | given            | given             |
| 4       | 10Level_ea1Att.aml  | valid      | given            | given             |
| 5       | empty_data.aml | invalid      | given            | given             |
| 6       | 1Level_multipleAttriLevel.aml | valid      | given            | given             |
| 7       | 1Level_multipleAttriLevel.aml | valid      | given            | given             |
| 8       | Balluff.aml | valid      | given            | given             |
| 9       | Balluff-BNI_PNT-508-105-Z015-CAEX30-20201207.aml | valid      | given            | given             |
| 10      | Balluff-BNI_PNT-507-005-Z040-20201207-CAEX30.aml | valid      | given            | given             |
