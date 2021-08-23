Deploy Guide
---

Deploy with cargo sewup command line tool

#### Providing deployment information
Following deploy configure should provide in `Cargo.toml`.
Besides, you may optionally change the `gas` and the `gas_price` as you need.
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
1. Install cargo-sewup
  `cargo install cargo-sewup`
2. Provide deploy section in the `Cargo.toml` of the contract
3. Deploy
  `cargo sewup`

#### Generate abi.json
It is not required to use sewup be complied with web3.js, 
and the token apis of sewup are complied with web3.js.
You may use following command to generate the abi.json for web.js client.
`cargo sewup -g`
