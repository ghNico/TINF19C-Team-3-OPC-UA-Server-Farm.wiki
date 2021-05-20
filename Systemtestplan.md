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

The STP (System Test Plan) specifies the test strategy and test planning. It references tests to be performed to verify the accordance of the demanded features given by the SRS (System Requirements Specification) to the implemented features. The document derived from the STP is the STR (System Test Report) where additionally the results are given.

# <a name="2"></a> 2. Definitions

**AML** Automation Markup Language

**Test Client** for testing and developing the OPC UA Client UA-Expert was used

**UI** User Interface

**GUI** Graphical User Interface

**CLI** Command Line Interface

# <a name="3"></a> 3. Product names and attributes
The following test objects must be verified:

| Req.-ID                      |                     Product Number                    | Product name   | Product Description            |
|------------------------------|:-----------------------------------------------------:|----------------|--------------------------------|
| 1 | Build v1.0 | Core Library: Parser | Part of the Core Library, parses AML configuration files and checks if the files syntax is valid |
| 2 | Build v1.0 | Core Library: Server Host | Part of the Core Library, loads properties from parsed AML configuration files, handles start-ups and shutdowns of servers, redirects AML files from the User Interface to the Parser, redirects logs from the Parser to the Logger module ​|
| 3 | Build v1.0 | User Interface | User Interface to select one to up to ten AML configuration files as input, shows logs received from the Server Host, controls only AML files are sent to the Server Host ​|
| 4 | Build v1.0 | Logger | Deals with warnings, error messages and logging information and displays understandable information in the GUI ​|

# <a name="4"></a> 4. Features
The following requirements must be verified, as long as they are not classified as “Not to be tested”. This table shows the test coverage between functionality and test suites or test cases.

| Req.-ID                      |                     Functionality                     | Priority       | Testsuite ID                   |
|------------------------------|:-----------------------------------------------------:|----------------|--------------------------------|
| LF10: Command Line Interface | checks if user input is valid, UI is not to be tested | A              | TS-001: Command Line Interface |
| LF20: File validation | Checks the input file for validity | A              | TS-002: Core Library |
| LF30: Server configuration | Configures the Server according to given input configuration | A              | TS-002: Core Library |
| LF40: Server start-up | Starts Server after finishing configuration | A              | TS-002: Core Library |
| LF50: Server shutdown  | Stops Server after external interrupt | B              | TS-002: Core Library |
| LF60: Logging | Errors and other Events are displayed in a log file | B              | TS-001: Command Line Interface |


# <a name="5"></a> 5. Test preparation strategy
The creation of tests will be application case-based. Two main application cases can be identified, the User Interface and the Core Library.

The User Interface contains selecting of configuration AML files and redirecting the selected files to the Core Library. Furthermore, Errors and other Events are displayed in the User Interface.

The Core Library contains the main functions which are made of parsing AML configuration files, configuring Servers with the parsed files and starting these Servers. The functionalities can be tested using the Test Client.


# <a name="6"></a> 6. Test execution strategy
Since it is a further development of an already existing software, a complete test is not necessary, but it is still useful. The test should be divided into the following phases:

1.  Graphical User Interface

2.  Core Library

Since the GUI will not be tested, there will only be a check if the CLI takes multiple AML files as Input. In the end, the Core Library is tested using the provided Test Client. 

# <a name="7"></a> 7. Test Equipment
The following equipment must be available for testing:
* A computer with Linux
* OPC UA Demo Client [Download Here](https://www.unified-automation.com/products/development-tools/uaexpert.html)
* 10 different Automation ML files

# <a name="8"></a> 8. Test schedule and Budget
| Test         |       Date       | Tester         |
|--------------|:----------------:|----------------|
| GUI          | Not to be tested | Daniel Zichler |
| Core Library | Wed, 19.05.2021  | Daniel Zichler |

The GUI will not be tested as it is not a necessary product requirement. The Core Library can be tested once the files have been input using the CLI. Using the Test Client, the output of the Core Library will be tested.

No budget is needed for the tests, as they are all performed by hand.

# <a name="9"></a> 9. Test planning
| Testsuite | Test objective | Testplan Creator | Testplan Reviewer | Tester         |
|-----------|:--------------:|------------------|-------------------|----------------|
| TS-001    | Core Library   | Zichler Daniel   | Zichler Daniel    | Zichler Daniel |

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
