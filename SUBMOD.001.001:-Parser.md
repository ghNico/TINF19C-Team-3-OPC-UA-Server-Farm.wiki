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

# <a name="1"></a> 1. Scope
The Module Documentation (MOD) describes the architecture, the interfaces and the main features of the module. It also describes the module/component test including the results. It can also serve as a programming or integration manual for the module. If there are some risks related to the module itself, they shall be noted and commented within this document.


# <a name="2"></a> 2. Definitions
DEMO


# <a name="3"></a> 3. Module Requirements
DEMO

## <a name="3-1"></a> 3.1 User View
DEMO

## <a name="3-2"></a> 3.2 Requirements
DEMO

## <a name="3-1"></a> 3.3 Module Context
DEMO


# <a name="4"></a> 4. Analysis
DEMO


# <a name="5"></a> 5. Design
DEMO

## <a name="5-1"></a> 5.1 Risks
 So it is necessary that the parsing work correctly. This means a configuration file with structure will be parsed correct into the right format, without bugs or something like that. If the file does have an wrong structure it musst be recoginzed, logged and most important not load into the server.

# <a name="6"></a> 6. Implementation
In order to extract the settings for the server from the configuration file, it needs to be parsed.
Every xml element has its own C++ struct, where all attributes and child nodes are hold.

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

All basic information like the version, name, etc. is put in the header. Almost every xml node could have this information, therefore it is present in most of the structs. All internal elements are present in the vector.

This is some sample xml code for an internal element:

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


# <a name="7"></a> 7. Module Test
DEMO


# <a name="8"></a> 8. Summary
DEMO


# <a name="9"></a> 9. Appendix
DEMO

