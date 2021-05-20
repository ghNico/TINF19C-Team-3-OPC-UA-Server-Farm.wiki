# Systemtestreport

* [1. Scope](#1)
* [2. Definitions](#2)
* [3. Test objects](#3)
* [4. Test equipment](#4)
* [5. Results testcases](#5)
    * [5.1 <TC-001-001> File validation of valid input file](#5-1)
    * [5.2 <TC-001-002> File validation of invalid input file](#5-2)
    * [5.3 <TC-001-003> Server Start-up with valid input file](#5-3)
    * [5.4 <TC-001-004> Server Shut-Down](#5-4)
    * [5.5 <TC-001-005> Server Start-up with ten different input files](#5-5)



The Systemtestplan is written by [Daniel Zichler](https://github.com/Clawset) and implemented in this wiki by [Niklas Huber](https://github.com/Detil12340).

# <a name="1"></a> 1. Scope

The TCS / TRP (Test Case Specification / Test Report) describes the environment, the preconditions and the actions of a test performed or to be performed. If the test was performed, the results are given. Test Case Specification / Test Reports are referenced by System Integration Plans/Reports (SIP/SIR), by System Test Plans/Reports (STP/STR) and by System Validation Plans/Reports (SVP/SVR).


# <a name="2"></a> 2. Definitions

**AML** Automation Markup Language

**Test Client** for testing and developing the OPC UA Client UA-Expert was used

**UI** User Interface

**GUI** Graphical User Interface

**CLI** Command Line Interface

# <a name="3"></a> 3. Product names and attributes
The following test objects must be verified:

| Req.-ID                      |                     Product Number                    | Product name   |
|------------------------------|:-----------------------------------------------------:|----------------|
| 1 | OPC_UA_SERVER_FARM Core Library | Build v1.0 |

# <a name="4"></a> 4. Test Equipment
The following equipment must be available for testing:
* A computer with Linux
* OPC UA Demo Client [Download Here](https://www.unified-automation.com/products/development-tools/uaexpert.html)
* 10 different Automation ML files

# <a name="5"></a> 5. Appendix: Testcases


## <a name="5-1"></a> 5.1 <TC-001-001> File validation of valid input file

| Testcase ID:   |                                                                               TC-001-001                                                                               |
|----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Testcase Name: | File validation of valid input file                                                                                                                                    |
| Req.-ID:       | LF10, LF20, LF30, LF60                                                                                                                                                 |
| Description    | The test case verifies that errors are detected during the validation of the input file. A corresponding log file will be created containing information of the error. |

Test Steps:

| Step |                             Action                             | Expected result                                                                                        |   Actual Result        |
|------|:--------------------------------------------------------------:|--------------------------------------------------------------------------------------------------------|-----------------------------------------|
| 1    | Install the OPC UA Server Farm and open the CLI.               | The OPC UA Server Farm is installed on the system and the CLI is open                                  |  The OPC UA Server Farm is installed on the system and the CLI is open. |
| 2    | Select a valid input file to configure the Server with.        | The validation is executed successfully and the server will start configurated.                        |  The validation is executed successfully and the server starts configurating |
| 3    | Then open the logs which can be found under:                   | The log file is open and contains information about the start up.                                      |  The log file is open and contains information about the start up |
| 4    | Find the message that the server has been configured correctly | A Log message should be found within in the first few lines containing information about the start up. |  The Log file contains information about the start up and further shows on which port the server is running. |


## <a name="5-2"></a> 5.2 <TC-001-002> File validation of invalid input file

| Testcase ID:   |                                                                               TC-001-002                                                                               |
|----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Testcase Name: | File validation of invalid input file                                                                                                                                   |
| Req.-ID:       | LF10, LF20, LF60                                                                                                                                                 |
| Description    | The test case verifies that errors are detected during the validation of the input file. A corresponding log file will be created containing information of the error |

Test Steps:

| Step |                                          Action                                         | Expected Result                                                                                          |   Actual Result        |
|------|:---------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------|-----------------------------------------|
| 1    | Install the OPC UA Server Farm and open the CLI.                                        | The OPC UA Server Farm is installed on the system and the CLI is open.                                   |  The OPC UA Server Farm is installed on the system and the CLI is open. |
| 2    | Select a valid input file to configure the server with.                                 | The validation is executed successfully and the server will start configurated.                          |  The validation is executed successfully and the server starts configurating |
| 3    | Then open the logs which can be found under: <install-directory>/Serverfarm/LogFile.txt | The logfile is open and contains information about the start up.                                         |  The log file is open and contains information about the start up |
| 4    | Find the message that the server has been configured correctly.                         | An error message should be found within in the first few lines containing information about the failure. |  The log file shows that the file is not readable. |

| Tester:          | Daniel Zichler |
|------------------|:--------------:|
| Date:            | 20.05.2021     |
| Testcase Result: | PASS           |

### <a name="5-3"></a> 5.3 <TC-001-003> Server Start-up with valid input file

| Testcase ID:   |                                                                               TC-001-003                                                                               |
|----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Testcase Name: | Server Start-up                                                                                                                                   |
| Req.-ID:       | LF10, LF20, LF30, LF40                                                                                                                                                |
| Description    | The test case verifies that input files are parsed correctly and can be read in the Test Client. |

Test Steps:

| Step |                                          Action                                         | Expected Result                                                                                          |   Actual Result        |
|------|:---------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------|-----------------------------------------|
| 1    | Open the CLI and select two valid input file.                                       | The validation is executed successfully and the server will start configurated.                                   |  The validation is executed successfully and the server starts configurating |
| 2    | Open the Test Client and connect to the started Servers with the Test Client.        | The started Servers are shown on the left side of the Test Client.                          |  The Servers are shown on the left side and can be drag and dropped into the Data Access View |

| Tester:          | Daniel Zichler |
|------------------|:--------------:|
| Date:            | 20.05.2021     |
| Testcase Result: | PASS           |

## <a name="5-4"></a> 5.4 <TC-001-004> Server Shut-Down

| Testcase ID:   |                                                                               TC-001-004                                                                               |
|----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Testcase Name: | Server Shut-Down                                                                                                                                   |
| Req.-ID:       | LF10, LF20, LF30, LF50                                                                                                                                                |
| Description    | The test case verifies that the server can be shut down using an external interrupt. |

Test Steps:

| Step |                                          Action                                         | Expected Result                                                                                          |   Actual Result        |
|------|:---------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------|-----------------------------------------|
| 1    | Open the CLI and select two valid input files.                                      | The validation is executed successfully and the server will start configurated.                                   | The validation is executed successfully and the server will start configurated. |
| 2    | Open the Test Client and connect to the started Servers with the Test Client.       | The started Servers are shown on the left side of the Test Client.                          | The started Servers are shown on the left side of the Test Client. |
| 3    | Using the CLI command “Ctrl+C” in the CLI.        | The Program Stops and the Servers should not be available anymore.                |  The Program Stops and the Servers should not be available anymore. |
| 4    | Try to reconnect to the now Shut Down Servers.    | The Servers are not reachable                         |  The Servers are not reachable. |

| Tester:          | Daniel Zichler |
|------------------|:--------------:|
| Date:            | 20.05.2021     |
| Testcase Result: | PASS           |

## <a name="5-5"></a> 5.5 <TC-001-005> Server Start-up with ten different input files

| Testcase ID:   |                                                                               TC-001-005                                                                               |
|----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Testcase Name: | Server Shut-Down                                                                                                                                   |
| Req.-ID:       | LF10, LF20, LF30, LF40                                                                                                                                                |
| Description    | The test case verifies that input files are parsed correctly and can be viewed in the Test Client. |

Test Steps:

| Step |                                          Action                                         | Expected Result                                                                                          |   Actual Result        |
|------|:---------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------|-----------------------------------------|
| 1    | Open the CLI and select ten valid input files.                                      | The validation is executed successfully and the server will start configurated.                                   |   The validation is executed successfully and the server starts configuration. |
| 2    | OOpen the Test Client and connect to the started Servers with the Test Client.      | The started Servers are shown on the left side of the Test Client.                          | All files except one invalid input file have been accepted and are shown on the left side of the Test Client. |

| Tester:          | Daniel Zichler |
|------------------|:--------------:|
| Date:            | 20.05.2021     |
| Testcase Result: | PASS           |

