## Table of Contents:

* [1. Glossar](#1)
* [2. Introduction](#2)
* [3. Installation](#3)
    * [3.1 Installing open62541 library on Linux](#3-1)
    * [3.2 DEMO](#3-2)
* [4. Starting Server Farm](#4)
* [5. Load AML File in Server](#5)
* [6. Specification for AML File](#6)




# <a name="1"></a> 1. Glossar
**AML:** Automation Markup Language is an open standard data format for storing and exchanging plant planning data.

**AMLX:** AML Package

**CAEX:** Computer-Aided Engineering Exchange

**OPC UA:** Open Platform Communications Unified Architecture is a standard for data exchange as a platform-independent, service oriented architecture.




# <a name="2"></a> 2. Introduction
DEMO Introduction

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

## <a name="5"></a> 5. Load AML File in Server
DEMO

## <a name="6"></a> 6. Specification for AML File
DEMO






