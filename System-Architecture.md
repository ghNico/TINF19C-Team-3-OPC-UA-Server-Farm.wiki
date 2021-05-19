- [1.  Introduction](#1.)
  - [1.1 Glossar](#1.)
- [2. System Overview](#2.)
  - [2.1 System Environment](#2.1)
  - [2.2 Software Environment](#2.2)
  - [2.3 Quality Goals](#2.3)
    - [2.3.1 Usability](#2.3.1)
    - [2.3.2 Maintainability](#2.3.2)
    - [2.3.3 Portability](#2.3.3)
- [3. Architectural Concept](#3.)
  - [3.1 Architectual Model](#3.1)
- [4. Systemdesign](#4.)
- [5. Subsystemspecification](#5.)
  - [5.1 <MOD.001>: Core Library](#5.1)
  - [5.2 <SUBMOD.001.001>: Parser](#5.2)
  - [5.3 <SUBMOD.001.002>: Server Host](#5.3)
  - [5.4 <MOD.002>: User Interface](#5.4)
  - [5.5 <MOD.003>: Logger](#5.5)
- [6. Technical Concepts](#6.)
  - [6.1 Persistence](#6.1)
  - [6.2 User Interface](#6.2)
  - [6.3 Ergonomics](#6.3)
  - [6.4 Communication with other IT-Systems](#6.4)
  - [6.5 Data Validation](#6.5)
  - [6.6 Exception Handling](#6.6)
  - [6.7 Logging](#6.7)
  - [6.8 Internationalisation](#6.8)
  - [6.9 Testability](#6.9)
  - [6.10 Availability](#6.10)
- [7. References](#7.)

The System Architecture is written by [Philipp Förster](https://github.com/PhilippFoerster).


# <a name="1."></a>1. Introduction
The project is about creating a server farm in order to test OPC UA clients locally. It must be able to run many instances of servers which will be accessible via network. They will be 
configured using an AutomationML / CAEX 3.0 xml files.
We will provide 10 configurations for possible servers that cover different use cases for the clients. Additionally, any user could create their own files for servers.

	
## <a name="1.1"></a>1.1 Glossar	
**AutomationML** Automation Markup Language is an open standard data format for storing and exchanging plant planning data. [1]

**CAEX** XML – like format to store data [2]

**CLI**	Command Line Interface (Console)

**GUI**	Graphical User Interface

**Open65241** Open source implementation of OPC UA [3]

# <a name="2."></a>2. System Overview	
In order to start the server farm, the user must provide a configuration file for each server. These files will be interpreted and according to that, the server settings and models will be changed. After that, the servers start and you should be able to connect to the them using the OPC UA Client UA-Expert.
## <a name="2.1"></a>2.1. System Environment
There will be one shared library containing the key functionality. It can be used by the UI, which is only provided for Windows. It is a graphical user interface which lets users pick con-figuration files and start servers. In addition to that, basic logging will be visible there. 
The core library contains logic to interpret the configuration files and is able to create new server instances based on the previously parsed file.
The parser uses pugixml, a library which helps interpreting xml files.
For the servers, the open62541 stack library is used.
Splitting up UI and logic allows us and other programmers to build different applications, such as user interfaces, based on the server farms code.

	
## <a name="2.2"></a>2.2.Software Environment
The open62541 stack is coded in the programming languages C and C++. Our server farm as well as the parser is coded in C++. For the UI, C# is used.
There should be no problem running the server farm from Windows or Linux, because the C runtime is already included in the compiled program.
The UI requires the .NET Framework to be installed on the users computer.
	
## <a name="2.3"></a>2.3. Quality Goals	
The following quality goals for the OPC UA server farm shall be considered:
### <a name="2.3.1"></a>2.3.1. Usability	
The 10 provided configurations for the servers should cover most of the users use cases. That way, users don’t have to deal with the configs and can focus on testing the client. 
To make the setup even easier, a graphical user interface is provided. It is easy and straight forward to use. To for example load all config files, the systems file dialog will show up. Here they can be marked.

### <a name="2.3.2"></a>2.3.2. Maintainability	
Software principles like SOLID help to keep software maintainable and flexible. Future changes will not force a lot of refactoring, so the implementation of new features does not cause trouble.
We will try to focus on clean code and self-explanatory code.

### <a name="2.3.3"></a>2.3.3. Portability	
The server farm must be able to run on both Linux and Windows. There are some features that require OS methods and settings such as creating new network adapters. They might only be implemented for one OS, however there is the possibility to implement it for others.


# <a name="3."></a>3. Architectural Concept
The system is based on the open62541 stack, which is an open source implementation of OPC UA. 	
## <a name="3.1"></a>3.1. Architectural Model
As mentioned earlier, the software is split into 2 parts: The logic component, which is responsible for the config import and server hosting and the view component, where all user interaction will take place.
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Architecture%20Specification/Architecture%20Model.png)
The view is needed to show the user all the important information. That can for instance be errors or important events from the system. It also deals with the users input and uses it to pass along data to the underlying logic component.
This is where the configuration files get parsed and the servers are set up corresponding to the analysed config. These functions can be called by the view when special events trigger, such as pressing a start button.

# <a name="4."></a>4. Systemdesign
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Architecture%20Specification/System%20Design.png)
The main part of the OPC UA server farm is the core library which can configure and host server instances according to a specified CAEX 3.0 configuration file. 
At first, the user has to select a configuration and confirm the startup of a new server in the user interface. The UI will pass on the files path to the CAEX parser. Here, the file will be checked for syntax errors and is tried to be interpreted. In case of success, the extracted settings are passed to the server hosting component.
With the help of the open62541 stack, servers are set up using the settings from the parser. The server will run locally and is accessible under one IP address. To host multiple servers, different ports need to be used.
After starting one or more servers, the user can connect to them using the OPC UA Client UA - Expert.
All important information such as unexpected errors, but also successful operations like “file parsing complete” will be passed to the logger. It will update the UI to notify the user about the current state of the program and write the same information to a logfile. 
	
# <a name="5."></a>5. Subsystemspecification	
## <a name="5.1"></a>5.1. <MOD.001>: Core Library	
| **<MOD.001>** | Core Library |
| ------------- | ------------- | 
| **System requirements covered:** | /NF40/ |
| **Service:** | Host an OPC UA server farm |
| **Interfaces:** | Start servers, stop servers |
| **External Data:** | Configuration file |
| **Storage location:** |  |
## <a name="5.2"></a>5.2. <SUBMOD.001.001>: Parser	
| **<SUBMOD.001.001>** | CAEX 3.0 Parser |
| ------------- | ------------- | 
| **System requirements covered:** | /LD10/, /LD20/, /NF20/, /LF20/, /LF30/ |
| **Service:** | Validate file, Parse file, Return settings |
| **Interfaces:** | Import file |
| **External Data:** | Configuration file |
| **Storage location:** |  |
## <a name="5.3"></a>5.3. <SUBMOD.001.002>: Server Host	
| **<SUBMOD.001.002>** | Server Host |
| ------------- | ------------- | 
| **System requirements covered:** | /NF10/, /NF30/, /LF30/, /LF40/, /LF50/ |
| **Service:** | Authenticate user, Set up servers, Host servers |
| **Interfaces:** | Run Server based on config |
| **External Data:** | none |
| **Storage location:** |  |
## <a name="5.4"></a>5.4. <MOD.002>: User Interface
| **<MOD.002>** | User Interface |
| ------------- | ------------- | 
| **System requirements covered:** | /LD20/, /LF10/ |
| **Service:** | User communication, Select configuration file |
| **Interfaces:** | Graphical user interface to start / stop / congigure server, Logs |
| **External Data:** | none |
| **Storage location:** |  |
## <a name="5.5"></a>5.5. <MOD.003>: Logger	
| **<MOD.003>** | Logger |
| ------------- | ------------- | 
| **System requirements covered:** | /LF60/ |
| **Service:** | Logs messages or events to file and to the UI |
| **Interfaces:** | Logging message |
| **External Data:** | Log file |
| **Storage location:** |  |

# <a name="6."></a>6. Technical Concepts	
## <a name="6.1"></a>6.1. Persistence	
Servers can be created using the CAEX config files. They must be stored on the user’s local drive in order to be imported by the program. 
## <a name="6.2"></a>6.2. User Interface	
To start the server farm, a UI is needed. There will either be a graphical user interface.  
## <a name="6.3"></a>6.3. Ergonomics
The GUI will have a simple and clean look. A standard, easy to read font will be used. It should work intuitive without the need of a usage guide. Since there are not many elements needed, this should be relatively easy to achieve.	
## <a name="6.4"></a>6.4. Communication with other IT-Systems
The server farm is split into 2 parts, where the logic is completely separated from the 
presenter. Therefore, anyone can use the core library and integrate it into their project or build a custom UI for it.
	
## <a name="6.5"></a>6.5. Data Validation	
The user provides the configuration files for the servers. They need to be checked, and only if they follow correct syntax and contain all required fields, the server can be configured accordingly.
## <a name="6.6"></a>6.6. Exception Handling	
If the configuration file is not valid, the user will be informed. In the same way any other error will be presented to the user. Especially the OS operations like creating new network adapters might fail due to lacking permissions. 
## <a name="6.7"></a>6.7. Logging	
Important information as well as errors will be logged into a separate file and shown on screen.
## <a name="6.8"></a>6.8. Internationalisation	
Everything (code and UI) will be available in English. We will try to avoid complex wording; therefore, most people won’t have to deal with a language barrier.
## <a name="6.9"></a>6.9. Testability
To test the whole system working together, we will design a test plan for testmanger. It will be a manual test.
No Unit Tests will be implemented because a team member left the team.
	
## <a name="6.10"></a>6.10. Availability	
The program and source code are available on GitHub and therefore accessible for everyone.
	
# <a name="7."></a>7. References	
[1] 	N. Baitinger, „DD2AML Converter - SAS,“ [Online]. Available: https://github.com/WAntonia/TINF18C_Team_3_DD2AML-Converter/tree/master/PROJECT/SAS. [Zugriff am 08 11 2020]

[2] 	Wikipedia, „CAEX – Wikipedia,“ [Online]. Available: https://de.wikipedia.org/wiki/CAEX. [Zugriff am 08 11 2020].

[3] 	Open62541, „open62541: an open source implementation of OPC UA,“ [Online]. Available: https://open62541.org. [Zugriff am 08 11 2020].



