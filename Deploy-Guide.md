Deploy Guide
---

Deploy with cargo sewup command line tool

#### Providing deployment information
Following deploy configure should provide in `Cargo.toml`.
Besides, you may optionally chagne the `gas` and the `gas_price` as you need.
```toml
[deploy]
url = "http://localhost:8545"
private = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
address = "0xXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
# gas = 5000000  # optional
# gas_price = 1  # optional
```

#### Install sewup tool and deploy
Install deploy tool 
1. Install `wasm2wat`
2. Install cargo-sewup
  `cargo install cargo-sewup`
3. Deploy
  `cargo sewup`
