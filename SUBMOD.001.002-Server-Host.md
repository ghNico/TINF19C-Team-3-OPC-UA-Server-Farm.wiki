OPC UA is a standardized and safe exchange of data and information for industry automation 
between machines, devices, computers and services from different industry sectors. Therefore, 
it is independent of programming languages, operating systems and system suppliers.

The main parts of an OPC UA environment are an OPC server and client. The server is the
foundation of the OPC communication, it implemented the OPC interfaces. The client is the
logical counterpart to the server and can get data from it. An OPC test client is a special client
that can test the function and configuration of an OPC server. In the context of this project,
OPC UA Client-Expert [3] will be used as test client.

With CAEX 3.0 in AutomationML (AML) an OPC server can be configured. AML is short for
Automation MarkUp Language and it is the connecting element for the seamless automation
planning. For that AML describes automation plans as objects and use various standards to
describes them. The relevant standard in the context of this project is CAEX 3.0. It is used as
to describe hierarchical structures and links. It is also XML based, a meta data format and it is
standardized in IEC 62424.

This OPC UA server backend will be implemented via open62541-Stack. It is an open source
implementation of OPC UA in the programming languages C99 and C++98, it´s platform
independent. For that open62541 provides tools to implement OPC UA clients and servers [4].
The server farm will be running via one system. That means that all server profiles will be
simulated via one device. And this server farm will be tested via the already mentioned test
client.


The main purpose of the software is the simulation and testing of multiple virtual OPC
UA servers which are simulated on one system. Each server can be configured via sperate
profiles and will start after finishing the configuration. From a user perspective, the main use
case of this software is testing clients with the simulated servers.
 