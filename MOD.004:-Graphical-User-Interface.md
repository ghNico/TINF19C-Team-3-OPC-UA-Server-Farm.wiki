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
* [8. Summary](#8)
* [9. Appendix](#9)
    * [9.1 References](#9-1)
    * [9.2 Code](#9-2)

This module documentation is written by [Niklas Huber](https://github.com/Detil12340) and [Niclas Hörber](https://github.com/NiclasHoerber). It is developed and implemented by [Niclas Hörber](https://github.com/NiclasHoerber).

# <a name="1"></a> 1. Scope
The Module Documentation (MOD) describes the architecture, the interfaces, and the main features of the module. It describes no tests because this module is not implemented in the software. Due to a migration problem from Windows to Linux with this module, a command-line user interface was implemented instead of the GUI. For completeness, the unimplemented GUI is described in this module documentation. If there are some risks related to the module itself, they shall be noted and commented within this document.


# <a name="2"></a> 2. Definitions
**AML** Automation Markup Language

**GUI** Graphical User Interface

**SAS** System Architecture Specification

**SRS** System Requirements Specification


# <a name="3"></a> 3. Module Requirements

## <a name="3-1"></a> 3.1 User View
From the user point of view the GUI should complete the following tasks:

1. Offer the possibility to upload a maximum of 10 AML files for the configuration of a maximum of 10 servers.

2. Give the user the ability to start the server farm with the selected AML configuration files.

3. Informing the user about errors, successful starting, and killing of the servers via the "Logger".


## <a name="3-2"></a> 3.2 Requirements
The functional requirements mentioned in the SRS LF10 and partly LF60 are implemented by the User Interface.

According to LF10, the user should have the possibility to interact with the tool at least via a command-line interface. A graphical user interface is optional. By interaction is meant that the user can select the AML configuration file for each server. Due to the omission of the exam, it was decided to implement the optional GUI.

The LF50 requirement describes that errors and events shall be logged to the user interface or in a log file. Due to the implementation of the GUI, the logs are only displayed in it.  

## <a name="3-1"></a> 3.3 Module Context
The module offers an interface to select multiple AML configuration files and start a virtual server farm with them (if the module would be implemented). The GUI needs the file for each server, those parameters are required by the Core Library to start the servers with the correct properties. The maximum number of servers is ten. If all the inputs are correct (it must be a .aml file), it passes all information to the "Server Host" and starts the server farm starting the process. During that process, the GUI shows also the logs which have arisen from this process.

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/Module%20Documentation/GUI.png)


# <a name="4"></a> 4. Analysis
This module is all about providing a GUI to the user to start, monitor, and shut down the server farm. For that, the GUI must provide the user with the interaction capabilities described in chapter 3.

In order for the user to be able to give the required input, corresponding input options must be available. The required input results from the starting process of the server farm, the configuration files for the servers. The AML configuration file must be a .aml file. If something went wrong during the process the user is able to see the logs of it in the GUI.

In order to ensure that the server farm can start successfully, the inputs must be valid. This is checked in the corresponding modules, not in the GUI.

Furthermore, the user needs the ability to start the servers (and shut them down later) and he must be informed of any problems that occur or of the completion of the conversion.

# <a name="5"></a> 5. Design
First, the entire design for the GUI was created in Adobe XD to provide a user-friendly interaction.
This first Prototype can be downloaded here: [Prototype (Adobe XD)](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/56d8743b95b42ffbec5bf19e70e890c7f3ad228b/SOURCE/MOD_004_Graphical_User_Interface/OPC_UA_DesignEntwurf.xd)

All required functionalities of this module can be provided in a single window, which is separated into two tabs: the main tab and the logging tab. 

On the main tab, you can add up to 10 AML files via the "AddFile" button. The application automatically checks if the selected files is an AML File and warn the user if he tries to select a file that is not an AML file. All loaded files are also shown on the main page. 
If the user wants to reset the loaded files he can use another button on the right site, which looks like a trash can.
After the User has loaded all the AML files he wants to use, he can start the Service using the "Start Service" button in the top center of the application.

![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/1bacd1bfcf87cb8160e5743a79c36b46aafc1c08/PROJECT/Module%20Documentation/OPC_GUI_SCREEN.PNG)

On the logging tab, all functions are logged so the user can see what the application is doing. Also here he can see all Errors and warnings of the running service.

![](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/blob/d3b5c0f96f05af3ea68acde72f88eb6f177c87e6/PROJECT/Module%20Documentation/OPC_GUI_SCREEN2.PNG)

This window is implemented in the class called "MainWindow".

In order to guarantee these functionalities, the following functions and event handler must be implemented:
* "AddFile_Click": An event handler that is triggered when the button for adding files is pressed. In this event handler, the Open-FileDialog is opened to select the input file. If a valid selection is made, the selected path is written into the list of all loaded files.
* "BtnResetFile_Click": An event handler that is triggered when the button for resetting all selected files is pressed. In this event handler, the list of all loaded files is set to null.
* "updateVisualLst": A function that updates the TextBox which contains all loaded files.

In addition, to make the application more beautiful, a template was made for the buttons, which rounded them off and adjusted their color. 
For this, a new style with the key "RoundCorner" was made in the App.XAML file.


## <a name="5-1"></a> 5.1 Risks
Even if the GUI display is based on the .NET framework, which is maintained and tested by Microsoft, it cannot be completely excluded that the application is displayed incorrectly. If the display is incorrect, the application may no longer be usable.


# <a name="6"></a> 6. Implementation
Since all the required functionality was known beforehand and is described in chapter 5 the module simply implements all the listed functions.

For that, the .Net IO functionality was used for interacting with the file system and path handling. All the functions were put on visibility private except for the “MainWindow”.


# <a name="8"></a> 8. Summary
The module would implement the requirements completely, but it is not implemented in the final product (as already mentioned).


# <a name="9"></a> 9. Appendix
## <a name="9-1"></a> 9.1 References
- [SRS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Requirements-Specification)
- [SAS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Architecture)


## <a name="9-2"></a> 9.2 Code
The source code to this module can be found: [Graphical_User_Interface](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/tree/master/SOURCE/MOD_004_Graphical_User_Interface/Source_Code)

