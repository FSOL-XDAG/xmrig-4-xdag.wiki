# Project Overview

![x4x_spash](https://user-images.githubusercontent.com/128682335/227436274-10a8321c-7b75-4f70-a304-e7ab34f74e16.png)

**x4x** is a XMRIG's fork incorporating randomX algorithm variant for mining XDAG, based on the [Swordlet project](https://github.com/swordlet/xmrig/tree/xdag) using [XMRig 6.18.0](https://github.com/xmrig/xmrig/releases/tag/v6.18.0). It's specially designed to improve XDAG mining :

* **the fees have been set to zero** for improving mining and to avoid disconnections to XDAG mining pools, 
* **algorithms other than RandomX have been removed** at compilation (_CryptoNight, Argon2, KawPow and GhostRider_),
* **_CUDA_ and _OpenCL_ support have been removed** at compilation too (_GPUs are useless to mine XDAG_).

## How to Build

### CentOS 7

```bash
sudo yum update
sudo yum install -y epel-release
sudo yum install -y git make cmake3 gcc gcc-c++ libstdc++-static automake libtool autoconf wget
git clone https://github.com/FSOL-XDAG/xmrig-4-xdag.git
mkdir xmrig-4-xdag/build
cd xmrig-4-xdag/scripts && ./build_deps.sh && cd ../build
cmake3 .. -DXMRIG_DEPS=scripts/deps
make -j$(nproc)
```

### CentOS 8

```bash
sudo yum update
sudo dnf install -y epel-release
sudo yum config-manager --set-enabled powertools
sudo dnf install -y git make cmake gcc gcc-c++ libstdc++-static automake libtool autoconf
git clone https://github.com/FSOL-XDAG/xmrig-4-xdag.git
mkdir xmrig-4-xdag/build
cd xmrig-4-xdag/scripts && ./build_deps.sh && cd ../build
cmake .. -DXMRIG_DEPS=scripts/deps
make -j$(nproc)
```

### FreeBSD

```bash
freebsd-update fetch install
pkg update && pkg upgrade
pkg install git cmake automake libtool autoconf wget
git clone https://github.com/FSOL-XDAG/xmrig-4-xdag.git
mkdir xmrig-4-xdag/build && cd xmrig-4-xdag/scripts
sh build.uv.sh && sh build.hwloc1.sh && sh build.openssl.sh && cd ../build
cmake .. -DXMRIG_DEPS=scripts/deps -DBUILD_STATIC=ON
make -j$(sysctl -n hw.ncpu)
```

### HiveOS (Ubuntu 18.04)

```bash
miner stop
sudo apt -y update && sudo apt -y upgrade
sudo apt-get install git build-essential cmake automake libtool autoconf
cd
git clone https://github.com/FSOL-XDAG/xmrig-4-xdag.git
mkdir xmrig-4-xdag/build && cd xmrig-4-xdag/scripts
./build_deps.sh && cd ../build
cmake .. -DXMRIG_DEPS=scripts/deps
make -j$(nproc)
miner start
```

Detailed instructions in [this Medium article](https://medium.com/@fsol/mining-xdag-on-hiveos-d274485e3e10).

### Linux (Ubuntu 20.04 and above)

```bash
sudo apt -y update && sudo apt -y upgrade
sudo apt-get install git build-essential cmake automake libtool autoconf
cd
git clone https://github.com/FSOL-XDAG/xmrig-4-xdag.git
mkdir xmrig-4-xdag/build && cd xmrig-4-xdag/scripts
./build_deps.sh && cd ../build
cmake .. -DXMRIG_DEPS=scripts/deps
make -j$(nproc)
```

Detailed instructions in [this Medium article](https://medium.com/@fsol/mining-xdag-on-linux-b922ad982957).

### Mac

```bash
brew update && brew upgrade
cd
git clone https://github.com/FSOL-XDAG/xmrig-4-xdag.git
mkdir xmrig-4-xdag/build && cd xmrig-4-xdag/scripts
./build_deps.sh && cd ../build
cmake .. -DCMAKE_PREFIX_PATH=$(pwd)/../scripts/deps
make -j$(sysctl -n hw.logicalcpu)
```

Detailed instructions in [this Medium article](https://medium.com/@fsol/compile-xdag-miner-for-mac-intel-78571a447fa6).

### Windows (MSYS2)

```bash
pacman -Suy
pacman -S mingw-w64-x86_64-gcc git make
git clone https://github.com/FSOL-XDAG/xmrig-4-xdag.git
<need download prebuild lib for windows>
mkdir xmrig-4-xdag/build && cd xmrig-4-xdag/build
"c:\Program Files\CMake\bin\cmake.exe" .. -G "Unix Makefiles" -DXMRIG_DEPS=c:/xmrig-deps/gcc/x64
make -j$(nproc)
```

Detailed instructions in [this Medium article](https://medium.com/@fsol/compile-xmrig-miner-for-windows-4ae98b456df).

## XDAG project resources

* [XDAG main website](https://xdag.io)
* [XDAG Discord](https://discord.gg/fHE4sJ7NKt)
* [XDAG Github](https://github.com/XDagger)
* [FSOL unofficial how-to](https://1to.fr)