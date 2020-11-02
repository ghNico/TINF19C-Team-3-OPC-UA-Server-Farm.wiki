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
* `cmake -DBUILD_SHARED_LIBS=ON -CMAKE_BUILD_TYPE=Release -UA_LOGLEVEL=100 -UA_ENABLE_AMALGAMATION=ON -UA_ENABLE_DA=ON -UA_ENABLE_DISCOVERY=ON -UA_ENABLE_DISCOVERY_MULTICAST=ON -UA_ENABLE_ENCRYPTION=ON -UA_ENABLE_ENCRYPTION_OPENSSL -UA_ENABLE_METHODCALLS=ON -UA_ENABLE_NODEMANAGEMENT -UA_NAMESPACE_ZERO=FULL -UA_ENABLE_SUBSCRIPTIONS=ON ..`
* `make ..`