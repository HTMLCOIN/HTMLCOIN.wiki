_sudo is not necessary if you are running as root_

sudo apt-get update --fix-missing

sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils git cmake libboost-all-dev

sudo apt-get install software-properties-common

sudo add-apt-repository ppa:bitcoin/bitcoin

sudo apt-get update

sudo apt-get install libdb4.8-dev libdb4.8++-dev

_If you want to build the Qt GUI, otherwise skip this line_

sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler

git clone https://github.com/HTMLCOIN/HTMLCOIN --recursive

cd HTMLCOIN

_Note autogen will prompt to install some more dependencies if needed_

./autogen.sh
./configure 
make -j2