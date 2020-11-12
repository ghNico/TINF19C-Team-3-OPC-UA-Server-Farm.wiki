
# 1. Introduction
The project is about creating a server farm in order to test OPC UA clients locally. It must be able to run many instances of servers which will be accessible via network. They will be 
configured using AutomationML / CAEX 3.0
There will be 10 preconfigured servers that cover different use cases for the clients.
	
## 1.1 Glossar	
**AutomationML** Automation Markup Language is an open standard data format for storing and exchanging plant planning data. [1]

**CAEX** XML – like format to store data [2]

**CLI**	Command Line Interface (Console)

**GUI**	Graphical User Interface

**Open65241** Open source implementation of OPC UA [3]

# 2. System Overview	
In order to create a new server instance, the user must provide a configuration file for it. This file will be interpreted and according to that, the server settings will be changed. After that, the server is going to start and you should be able to connect to the server using the OPC UA Client UA-Expert.
## 2.1. System Environment
There will be one library containing the key functionality and a second one for the UI. By now, it could either be a console application or a graphical one.
The core library contains logic to interpret the configuration files and is able to create new server instances. For this, the open62541 stack library is used.
It is used in the main program with the UI, where the user can start servers.
Splitting up UI and logic allows us and other programmers to build different applications based on the server farms code.
	
## 2.2.Software Environment
The open62541 stack is coded in the programming language C (C99). There should be no problem running it from Windows or Linux, because the C runtime is already included in the compiled program.	
## 2.3. Quality Goals	
The following quality goals for the OPC UA server farm shall be considered:
### 2.3.1. Usability	
The 10 provided configurations for the servers should cover most of the users use cases. That way, users don’t have to deal with the configs and can focus on testing the client. It would be best to have a graphical user interface with for example a selection box to choose the config or a button which opens the systems file dialog to select a custom one.
### 2.3.2. Maintainability	
Software principles like SOLID help to keep software maintainable and flexible. Future changes will not force a lot of refactoring, so the implementation of new features does not cause trouble.
We will try to focus on clean code and self-explanatory code.

### 2.3.3. Portability	
The server farm must be able to run on both Linux and Windows. There are some features that require OS methods and settings such as creating new network adapters. They might only be implemented for one OS, however there is the possibility to implement it for others.
# 3. Architectural Concept
The system is based on the open62541 stack, which is an open source implementation of OPC UA. 	
## 3.1. Architectural Model
As mentioned earlier, the software is split into 2 parts: The logic component, which is responsible for the config import and server hosting and the view component, where all user interaction will take place.
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Architecture%20Specification/Architecture%20Model.png)
The view is needed to show the user all the important information. That can for instance be errors or important events from the system. It also deals with the users input and uses it to pass along data to the underlying logic component.
This is where the configuration files get parsed and the servers are set up corresponding to the analysed config. These functions can be called by the view when special events trigger, such as pressing a start button.

# 4. Systemdesign
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Architecture%20Specification/System%20Design.png)
The main part of the OPC UA server farm is the core library which can configure and host server instances according to a specified CAEX 3.0 configuration file. 
At first, the user has to select a configuration and confirm the startup of a new server in the user interface. The UI will pass on the files path to the CAEX parser. Here, the file will be checked for syntax errors and is tried to be interpreted. In case of success, the extracted settings are passed to the server hosting component.
With the help of the open62541 stack, servers are set up using the settings from the parser. The server will run locally and is accessible under one IP address. To host multiple servers, different ports need to be used.
After starting one or more servers, the user can connect to them using the OPC UA Client UA - Expert.
All important information such as unexpected errors, but also successful operations like “file parsing complete” will be passed to the logger. It will update the UI to notify the user about the current state of the program and write the same information to a logfile. 
	
# 5. Subsystemspecification	
## 5.1. <MOD.001>: Core Library	
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Architecture%20Specification/Core%20Library.PNG)
## 5.2. <SUBMOD.001.001>: Parser	
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Architecture%20Specification/CAEX%203.0%20Parser.PNG)
## 5.3. <SUBMOD.001.002>: Server Host	
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Architecture%20Specification/Server%20Host.PNG)
## 5.4. <MOD.002>: User Interface
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Architecture%20Specification/User%20Interface.PNG)	
## 5.5. <MOD.003>: Logger	
![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/master/PROJECT/System%20Architecture%20Specification/Logging.PNG)
# 6. Technical Concepts	
## 6.1. Persistence	
Servers can be created using the CAEX config files. They must be stored on the user’s local drive in order to be imported by the program. 
## 6.2. User Interface	
To create new servers, a UI is needed. There will either be a console application or a graphical user interface. 
## 6.3. Ergonomics
The GUI will have a simple and clean look. A standard, easy to read font will be used. It should work intuitive without the need of a usage guide. Since there are not many elements needed, this should be relatively easy to achieve.	
## 6.4. Communication with other IT-Systems
The server farm is split into 2 parts, where the logic is completely separated from the 
presenter. Therefore, anyone can use the core library and integrate it into their project or build a custom UI for it.
	
## 6.5. Data Validation	
The user provides the configuration files for the servers. They need to be checked, and only if they follow correct syntax and contain all required fields, the server can be configured accordingly.
## 6.6. Exception Handling	
If the configuration file is not valid, the user will be informed. In the same way any other error will be presented to the user. Especially the OS operations like creating new network adapters might fail due to lacking permissions. 
## 6.7. Logging	
Important information as well as errors will be logged into a separate file and shown on screen.
## 6.8. Internationalisation	
Everything (code and UI) will be available in English. We will try to avoid complex wording; therefore, most people won’t have to deal with a language barrier.
## 6.9. Testability
The code will be covered by unit tests for each module.
To test the whole system working together, we will design a test plan for testmanger. It will be a manual test.
	
## 6.10. Availability	
The program and source code are available on GitHub and therefore accessible for everyone.
	
# 7. References	
[1] 	N. Baitinger, „DD2AML Converter - SAS,“ DHBW, 2020.

[2] 	Wikipedia, „CAEX – Wikipedia,“ [Online]. Available: https://de.wikipedia.org/wiki/CAEX. [Zugriff am 08 11 2020].

[3] 	Open62541, „open62541: an open source implementation of OPC UA,“ [Online]. Available: https://open62541.org. [Zugriff am 08 11 2020].



