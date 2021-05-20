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


This module documentation is written by [Niklas Huber](https://github.com/Detil12340) and [Philipp Förster](https://github.com/PhilippFoerster). They also developed and implemented the module.


# <a name="1"></a> 1. Scope
The Module Documentation (MOD) describes the architecture, the interfaces, and the main features of the module. It also describes the module/component test including the results. It can also serve as a programming or integration manual for the module. If there are some risks related to the module itself, they shall be noted and commented within this document.


# <a name="2"></a> 2. Definitions
**AML** Automation Markup Language

**XML** Extensible Markup Language

**SAS** System Architecture Specification

**SRS** System Requirements Specification

**STP** System Test Plan

**STR** System Test Report

# <a name="3"></a> 3. Module Requirements


## <a name="3-1"></a> 3.1 User View
The parser is a very important part of the system because its duty is the actual parsing of the AML configuration File. It is part of the "Core Library" module.

The parser must be able to parse AML files. The nodes and child nodes are parsed into objects and child objects. Some attributes of these objects are the required properties for server configuration. For example the value of an attribute node. Its main functionality is to parse the AML configuration file and check if the file's syntax is valid.

So from the users perspective, the module is supposed to:

1. Take the selected AML configuration file
2. Check the syntax of the file
3. Parse the file
4. Return an object with the information's from the AML nodes for each configuration file


## <a name="3-2"></a> 3.2 Requirements
The parser implements the requirements LF20 and partly LF30. 

The LF20 requirement describes that the AML configuration file is checked for validity. If errors occur, they will be logged. So the parser tries to parse the file. If an error occurs the parsing process is canceled, if not the parsed file is given to the "Server Host" module. The logging is not handled by this module.

According to LF30, the server shall be configured according to the specified configuration file. To do that the file must be parsed in a format, the server can work with. The parser module does that. It parses the AML nodes and child nodes into objects and child objects. The other aspects of the product requirement are not handled by the Parser module.

## <a name="3-1"></a> 3.3 Module Context
The Parser is one of the most important modules of the system because it is responsible to parse the properties to configure the server. It is part of the "Core Library", so natural it works together with the "Server Host" and the "Core Library".
The Parser gets the AML configuration file to be parsed from the "Server Host", parse it, and then gives the data back to the "Server Host". During the parsing, it gives logging data also via "Server Host" to the "Logger", e.g. if the parsing was successful or failed. The trigger to start the parsing is given from the "Server Host".

![](https://raw.githubusercontent.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/master/PROJECT/Module%20Documentation/Parser.png)


# <a name="4"></a> 4. Analysis

The first step is the file format analysis where the Parser needs to check if the given file is .aml. So, the module accepts just a .aml file.

The next step is also the main feature, where the module is parsing the AML configuration file.

# <a name="5"></a> 5. Design
This module is designed to parse a given AML File into an object. Therefore, it is parsed with C++ structs into an object with child objects. 

In order to start the parsing process the "Server Host" must trigger it. Therefore, they call the `load_file` function of this parsing module. This is the only function that returns the parsed object.

All these steps are functions that will be implemented in the parser.

## <a name="5-1"></a> 5.1 Risks
As already mentioned this module is one of the most important modules of the entire system, so handling its risks is very important. If the parsing fails, the main purpose of the software is in danger. So, when the parsing process is not able to complete the error must be logged very accurately so that the user can adjust to the problem.

# <a name="6"></a> 6. Implementation
The following will show exemplarily the implementation of the parser for selected XML nodes. All other XML nodes are parsed with the same logic. So they won´t be shown in more detail in this documentation.

In order to extract the properties for the server from the configuration file, it needs to be parsed.
Every XML element has its own C++ struct, where all attributes and child nodes are held.

The following shows e.g. the structure of an Instance Hierarchy:

```xml
<InstanceHierarchy Name="InstanceHierarchy">
    <Version>0</Version>
    <Description>This is the instance hierarchy</ Description >
    <InternalElement Name="Line0" ID="8d986841-6fe0-4b1e-9bfa-2e582eed260b">
        <!-- more attributes / elements -->
    </InternalElement>
    <InternalElement Name="Line1" ID="8d986841-6fe0-4b1e-9bfa-2e582eed260b">
        <!-- more attributes / elements -->
    </InternalElement>
</InstanceHierarchy>
```

To parse it in C++, the following struct is used:

```cpp
struct instance_hierarchy
{
    header_struct header;

    vector<internal_element> internal_elements;
};
```

All basic information like the version, name, etc. is put in the header. Almost every XML node could have this information, therefore it is present in most of the structs. All Internal Elements are present in the vector.

This is some sample xml code for an Internal Element:

```xml
<InternalElement Name="Rob1" ID="252fa13c-3512-434d-acc2-c871bbe85956" RefBaseSystemUnitPath="SystemUnitClassLib/NewRobot">
    <Attribute Name="Test_Attribute0" AttributeDataType="xs:string" />
    <Attribute Name="Test_Attribute1" AttributeDataType="xs:string" />
    <ExternalInterface Name="PowerSupply" ID="711016ad-6ffb-4b94-9734-77a278626b2c" RefBaseClassPath="Test_InterfaceClassLib/PowerSupply" />
    <InternalElement Name="Arm" ID="590c0c89-bc14-4d47-8ca6-9e46e90a0b91">
        <InternalElement Name="Sensor" ID="2e8ee42a-eeb6-4319-8d66-2366dacf532c">
            <RoleRequirements RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole" />
        </InternalElement>
        <RoleRequirements RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole" />
    </InternalElement>
    <InternalElement Name="Hand" ID="dcc09325-72f9-48d8-8ca5-32b48b259ee9">
         <InternalElement Name="Sensor" ID="380c7d6c-4eed-4342-9253-81dd850518fd">
             <RoleRequirements RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole" />
         </InternalElement>
         <RoleRequirements RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole" />
    </InternalElement>
    <RoleRequirements RefBaseRoleClassPath="Test_RoleClassLib/BasicRobot" />
</InternalElement>
```

And the corresponding struct:

```cpp
struct internal_element
{
    header_struct header;

    vector<supported_role_class> supported_role_classes;
    vector<internal_link> internal_links;
    vector<role_requirement> role_requirements;

    vector<attribute> attributes;
    vector<external_interface> external_interfaces;
    vector<internal_element> internal_elements;
}
```

This example shows that an Internal Element can contain a vector of more Internal Elements. This means, that you can stack those elements infinitely.

To parse this, this method is used:

```cpp
vector<internal_element> get_internal_elements(pugi::xml_node node)
{
	vector<internal_element> internal_elements{};
	for (const auto internal_element_path : node.select_nodes("InternalElement"))
	{
		const auto internal_element_node = internal_element_path.node();
		internal_element internal_element{
			get_header(internal_element_node),
			get_supported_role_classes(internal_element_node),
			get_internal_links(internal_element_node),
			get_role_requirements(internal_element_node),
			get_attributes(internal_element_node),
			get_external_interfaces(internal_element_node),
			get_internal_elements(internal_element_node)
		};
		internal_elements.push_back(internal_element);
	}
	return internal_elements;
}
```

In the parent XML node (Instance Hierarchy), all Internal Elements are searched. For each element, the struct is created. Since it consists of more structs, which are also used in other parts, every struct has its own get-function. This is also needed for recursion. Because the depth is unknown, you cannot stack for loops. The termination condition is found in the for loop. If no more child Internal Elements are found, recursion comes to an end.

Here is the get_header function as an example

```cpp
header_struct get_header(const pugi::xml_node node)
{
	return header_struct{
		node.select_node("Description").node().text().get(),
		node.select_node("Copyright").node().text().get(),
		get_additional_information(node),
		get_source_object_information(node),
		node.attribute("ChangeMode").value(),
		node.select_node("Version").node().text().get(),
		get_revisions(node),
		node.attribute("Name").value(),
		node.attribute("ID").value()
	};
}
```

The value of attributes and some XML elements are extracted and put into the struct.
In the end, everything is put into one struct that holds the whole file content:

```cpp
struct file
{
    string schema_version;
    string file_name;
    string superior_standard_version;
    source_document_information_struct source_document_information;

    vector<attribute_type_lib> attribute_type_libs;
    vector<system_unit_class_lib> system_unit_class_libs;
    vector<role_class_lib> role_class_libs;
    vector<interface_class_lib> interface_class_libs;
    vector<instance_hierarchy> instance_hierarchies;
};
```

This will be returned by the function

```cpp
file load_file(const string& path)
```
and can be used in the core library to configure the servers.

# <a name="7"></a> 7. Module Test
The system tests cover the whole functionality of this program contains tests to guarantee the correct function of this module as well. This module is tested within the "Core library". So the corresponding tests can be found in [chapter 9.3 of the Core Library](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/MOD.001:-CoreLibrary#9-2) or in the [STR](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestreport)


# <a name="8"></a> 8. Summary
The Parser module is a very important part of the program because it is managing the parsing process. It is also a complex module because the parsing is fulfilled in many individual steps. However, the individual steps are also a strength of this module. Every function is designed to fulfill only one task and therefore can be used again.

Another advantage is the flexibility of the Parser module to other problems related to parsing AML files. The parser can be used without this project to parse AML Files into objects. 

# <a name="9"></a> 9. Appendix
## <a name="9-1"></a> 9.1 References
- [SRS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Requirements-Specification)
- [SAS](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/System-Architecture)
- [STP](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestplan)
- [STR](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/wiki/Systemtestreport)


## <a name="9-2"></a> 9.2 Code
The source code to this module can be found [here](https://github.com/ghNico/TINF19C-Team-3-OPC-UA-Server-Farm/tree/master/SOURCE/MOD_001_Core_Library/SUBMOD_001_001_Parser).


