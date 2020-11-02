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