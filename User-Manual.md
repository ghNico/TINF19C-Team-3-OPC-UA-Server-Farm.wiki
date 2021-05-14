## Table of Contents:

* [1. Glossar](#1)
* [2. Introduction](#2)
* [3. Installation](#3)
    * [3.1 Installing open62541 library on Linux](#3-1)
    * [3.2 DEMO](#3-2)
* [4. Starting Server Farm](#4)
* [5. Shut down Server Farm](#5)
* [6. Logs](#6)
* [7. Specification for AML File](#7)


The goal of this User Manual is to guide the user through the installation of this project. And explain the main features of it.
It is written by [Niklas Huber](https://github.com/Detil12340) and ....


# <a name="1"></a> 1. Glossar
**AML:** Automation Markup Language is an open standard data format for storing and exchanging plant planning data.

**AMLX:** AML Package

**CAEX:** Computer-Aided Engineering Exchange

**OPC UA:** Open Platform Communications Unified Architecture is a standard for data exchange as a platform-independent, service oriented architecture.

**Open65241:** Open source implementation of OPC UA

**GUI:** Graphical User Interface




# <a name="2"></a> 2. Introduction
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
 

# <a name="3"></a> 3. Installation
DEMO Installation

## <a name="3-1"></a> 3.1 Installing open62541 library on Linux
### Debian/Ubuntu

* `sudo add-apt-repository ppa:open62541-team/ppa`
* `sudo apt-get update`
* `sudo apt-get install libopen62541-1-dev`

### Compile from sources
Install following dependencies on your system

* git
* build-essential
* gcc
* pkg-config
* cmake
* python
* python-six
* libmbedtls-dev

Run following commands in terminal
* `git clone https://github.com/open62541/open62541.git`
* `cd open62541`
* `git submodule update --init --recursive`
* `mkdir build`
* `cd build`
* `cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo -UA_ENABLE_DISCOVERY_MULTICAST=ON -UA_ENABLE_ENCRYPTION=ON -UA_NAMESPACE_ZERO=FULL -UA_ENABLE_SUBSCRIPTIONS=ON ..`
* `make`
* `sudo make install`

## <a name="3-2"></a> 3.1 DEMO
DEMO

## <a name="4"></a> 4. Starting Server Farm
DEMO
_Screenshots mit kurzer Schritt für Schritt Anleitung_
## <a name="5"></a> 5. Shut down Server Farm
_Screenshots mit kurzer Schritt für Schritt Anleitung_

## <a name="6"></a> 6. Logs
This chapter contains a selected number of logs with informations about them:

* DEMO

* DEMO

## <a name="7"></a> 7. Specification for AML File
DEMO






