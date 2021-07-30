Deploy Guide
---

Deploy with cargo sewup command line tool

#### Providing deployment information
Following deploy configure should provide in `Cargo.toml`.
```
[deploy]
url = "http://localhost:8545"
private = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
address = "0xXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
```

#### Install sewup tool and deploy
Install deploy tool 
1. Install `wat2wasm`
2. Install cargo-sewup
  `cargo install cargo-sewup`
3. Deploy
  `cargo sewup`
