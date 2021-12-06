Following script help you setup up an developing docker environment for sewup project

```bash
docker pull wasmedge/wasmedge:ubuntu-build-clang
docker run -it <image id of wasmedge/wasmedge> bash
apt-get update
apt-get install cmake pkg-config openssl libssl-dev
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
rustup default nightly-2021-11-29
rustup target add wasm32-unknown-unknown
git clone https://github.com/second-state/SewUp.git
cd SewUp/examples/hello-contract/
cargo test
```
