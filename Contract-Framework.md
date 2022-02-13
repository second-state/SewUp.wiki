# Contract Framework

Sewup is one of Rust contract frameworks, there are also others in different domain.
Here is the summary help you know the different.

| \                    | Sewup              | Ink!                     | Solana                         |
|----------------------|--------------------|--------------------------|--------------------------------|
| Blockchain Ecosystem | Ethereum based     | Substrate based          | Solana base                    |
| Binary format *i*    | ethereum WASM      | ink WASM                 | solana eBPF                    |
| Low level api        | ethereum\_api      | seal0                    | BPF helper calls               |
| Executor             | Ewasm runtime      | Wasmtime VM              | Kernel mode service            |
|----------------------|--------------------|--------------------------|--------------------------------|
| build tool           | cargo-sewup        | cargo-contract           | cargo-builbpf                  |
| test environment     | Test runtime *ii*  | Native *iii*             | Solana Runtime                 |
| Develope environment | Linux/Windows *iv* | Linux/Windows            | Linux                          |
|----------------------|--------------------|--------------------------|--------------------------------|
| client tools         | web3.js *v*        | polkadot.js              |                                |
| client language      | Raw Rust           | SDK :JS/Go/C#/RustPython | JSON PRC API SDK (Rust/JS SDK) |

- 1. There are abi in wasm and bpf, so these format still can use with other program using wasm and bpf.
- 2. Test runtime is based on Wasmedge(SSVM) 6.3.1 
- 3. Test does not realy running environment on chain, only for bussiness logic testing.
- 4. Windows possible after upgrade wasmedge, and the test runtime can work on windows.
- 5. token feature is supported, and need to provide abi\_json and parsing correctly.
