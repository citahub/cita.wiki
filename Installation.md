## Installation

_For Chinese version please check [中文文档](http://cita.readthedocs.io/zh_CN/latest/)._

_CITA is developed on Linux, the current installation guide will just focus on Linux(Ubuntu/Debian). For more systems like Mac or other Unix systems will be update soon. It's also very good if you could contribute the documents to us._

### Build dependencies

Install dependencies on Ubuntu:

```
sudo apt-get update
sudo apt-get build-dep build-essential
sudo apt-get install --force-yes pkg-config libsnappy1v5 libsnappy-dev  capnproto  libgoogle-perftools-dev  \
    libssl-dev  libudev-dev  rabbitmq-server  google-perftools jq libsodium* libzmq3-dev
```

### Install rust
CITA requires Rust nightly, we recommend installing Rust through [rustup](https://www.rustup.rs/)
```
curl https://sh.rustup.rs -sSf | sh -s -- -y --default-toolchain nightly-2017-08-04
```
After rustup installed, please run
```
source ~/.cargo/env
```
Speed up by mirrors(for china).  
[crates mirror](https://mirrors.ustc.edu.cn/help/rust-crates.html)  
[toolchain mirror](https://mirrors.ustc.edu.cn/help/rust-static.html) 

### Install rustfmt  
```
cargo install --force --vers 0.9.0 rustfmt 
```

### Checkout CITA
```
git clone git@github.com:cryptape/cita.git -b master
```

### Build CITA

If you're using distribution (e.g. Archlinux) with openssl newer than 1.0, please export env vars below before build:
```
export OPENSSL_INCLUDE_DIR=/path/to/openssl-1.0
export OPENSSL_LIB_DIR=/path/to/openssl-1.0
```

Setup:

```
make setup
```

Please select the way for building CITA, use debug or release.

```
make debug
```
or
```
make release
```

### Setup CITA

Install admintool
```
cd admintool
./setup.sh
```
Generate node configuration with admintool
```
cd admintool
./admintool -h  #see usage
./admintool     #generate configuration for demo
```
Nodes files were generated in `admintool/release/node{...}`

### Run CITA

After node initialized, it will generate several folders for different nodes under "admintool/release/" like below:

```
admintool/release/node0
admintool/release/node1
admintool/release/node2
admintool/release/node3
```
Operation with node
```
./cita           #see usage
./cita setup 0   #setup node0
./cita start 0   #start node0
./cita stop 0    #stop node0
```
Scripts to start/stop all Demo nodes
```
./tests/integrate_test/cita_start.sh
./tests/integrate_test/cita_start.sh debug
./tests/integrate_test/cita_stop.sh
```

### Unit Test
```
make test
```

### Integrate Test
```
./tests/integrate_test/cita_basic.sh
./tests/integrate_test/cita_transactiontest.sh
./tests/integrate_test/cita_byzantinetest.sh
```

### Bench
```
make bench
```

### Code Coverage
```
make cov
```
### code style&format
```
make fmt
```
