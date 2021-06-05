How to compile ApolloOS on Linux

Ubuntu 20.04.2.0 LTS example

(2.7GB iso) 2021.06.04

sudo apt-get update
steps:
` 
sudo apt install build-essential
sudo apt-get install autotools-dev
sudo apt-get install bison
sudo apt-get install flex
sudo apt-get install netpbm
sudo apt-get install -y libpng-dev
sudo apt-get install ccache
sudo apt-get install git
sudo apt-get install automake
git clone https://github.com/ApolloTeam-dev/AROS.git or git clone --recursive https://github.com/ApolloTeam-dev/AROS.git -b master ApolloOS_Master
cd Apollo*
sudo ./configure
sudo ./rebuild_all.sh or
sudo ./mkapollo.sh all or for the ROM:
sudo ./mkapollo.sh --jobs=8 kernel
`