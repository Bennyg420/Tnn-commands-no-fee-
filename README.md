# Tnn-commands-no-fee
sudo apt install git wget build-essential cmake clang libssl-dev libudns-dev libc++-dev lld libsodium-dev 
git clone https://github.com/Tritonn204/tnn-miner.git
cd tnn-miner
mkdir build
cd build
cmake .. -DDONATE_LEVEL=0
make -j$(nproc)
(ubuntu)
