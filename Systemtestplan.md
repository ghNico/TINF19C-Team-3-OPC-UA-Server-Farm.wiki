# Systemtestplan

* [1. Scope](#1)
* [2. Definitions](#2)
* [3. Product names and attributes](#3)
* [4. Features](#4)
* [5. Test preparation strategy](#5)
* [6. Test execution strategy](#6)
* [7. Test epuipment](#7)
* [8. Test schedule and budget](#8)
* [9. Test planning](#9)
* [10. Appendix: Testcases](#10)
   * [10.1. Testsuite <TS-001> Core Library](#10-1)
       * [10.1.1 <TC-001-001> File validation of valid input file](#10-1-1)
       * [10.1.2 <TC-001-002> File validation of invalid input file](#10-1-2)
       * [10.1.3 <TC-001-003> Server Start-up with valid input file](#10-1-3)
       * [10.1.4 <TC-001-004> Server Shut-Down](#10-1-4)
       * [10.1.5 <TC-001-005> Server Start-up with ten different input files](#10-1-5)



The Systemtestplan is written by [Daniel Zichler](https://github.com/Clawset) and implemented in this wiki by [Niklas Huber](https://github.com/Detil12340).

# <a name="1"></a> 1. Scope

# <a name="2"></a> 2. Definitions

# <a name="3"></a> 3. Product names and attributes

# <a name="4"></a> 4. Features

# <a name="5"></a> 5. Test preparation strategy

# <a name="6"></a> 6. Test execution strategy

# <a name="7"></a> 7. Test Equipment

# <a name="8"></a> 8. Test schedule and Budget

# <a name="9"></a> 9. Test planning

# <a name="10"></a> 10. Appendix: Testcases

## <a name="10-1"></a> 10.1. Testsuite <TS-001> Core Library

### <a name="10-1-1"></a> 10.1.1 <TC-001-001> File validation of valid input file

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

### <a name="10-1-2"></a> 10.1.2 <TC-001-002> File validation of invalid input file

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

### <a name="10-1-3"></a> 10.1.3 <TC-001-003> Server Start-up with valid input file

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

### <a name="10-1-4"></a> 10.1.4 <TC-001-004> Server Shut-Down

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


### <a name="10-1-5"></a> 10.1.5 <TC-001-005> Server Start-up with ten different input files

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
