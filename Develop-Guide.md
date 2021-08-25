Develop Guide
---

Sewup helps you develop ewasm contract easier, and providing a lot of macros to make things smooth.  
Here is the guide to help you using this macro.

## Test the contract 
In traditional block chain contract developing, developers need to deploy the compiled contract on test net.
We want the developing experience follows the Rust way, 
and developer can test the contract as normal Rust project without handling the deploying issues.

To do this, we are using [WasmEdge](https://github.com/WasmEdge/WasmEdge) as the runtime environment,
WasmEdge also is a VM/runtime for several block chain network, edge computing platform and AI platform, for example, [ParaState](https://www.parastate.io/)
Besides, the test frame will automatically setup the contract caller, which still can be customized I will mentions in details later.

### A quick view to running test for contract

You can go to [example/default-contract](https://github.com/second-state/SewUp/tree/main/examples/default-contract), and run `Cargo test`
Here is the test result you will see.

```text
running 3 tests
test tests::_compile_runtime_test ... ok
test tests::_compile_constructor_test ... ok
test tests::test_execute_basic_operations ... ok
```

The test `mod` and the test case are decorated by [wasm_test](https://second-state.github.io/SewUp/sewup_derive/attr.ewasm_test.html), 
namely thing normally decorated by `#[cfg(test)]` are changed to `#[wasm_test]`.
This macro will setup the runtime for you and also add these two test case, `_compile_runtime_test` and `_compile_constructor_test`.
These two test cases will help you to check on the constructor ewasm and the runtime ewasm can build correctly or not.

```mermaid
graph TD

A[Cargo test] -->|compile| B[Constructor ewasm]
A[Cargo test] -->|compile| C[Runtime ewasm]
subgraph handle by Sewup macros
B --> |execute once at first| D[Setup runtime]
C --> |execute in each assert macro|D[Setup runtime]
end
D --> |run| E(Test Case)
```
[View flow chart](https://mermaid-js.github.io/mermaid-live-editor/view/#eyJjb2RlIjoiZ3JhcGggVERcblxuQVtDYXJnbyB0ZXN0XSAtLT58Y29tcGlsZXwgQltDb25zdHJ1Y3RvciBld2FzbV1cbkFbQ2FyZ28gdGVzdF0gLS0-fGNvbXBpbGV8IENbUnVudGltZSBld2FzbV1cbnN1YmdyYXBoIGhhbmRsZSBieSBTZXd1cCBtYWNyb3NcbkIgLS0-IHxleGVjdXRlIG9uY2UgYXQgZmlyc3R8IERbU2V0dXAgcnVudGltZV1cbkMgLS0-IHxleGVjdXRlIGluIGVhY2ggYXNzZXJ0IG1hY3JvfERbU2V0dXAgcnVudGltZV1cbmVuZFxuRCAtLT4gfHJ1bnwgRShUZXN0IENhc2UpIiwibWVybWFpZCI6IntcbiAgXCJ0aGVtZVwiOiBcImRlZmF1bHRcIlxufSIsInVwZGF0ZUVkaXRvciI6dHJ1ZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOnRydWV9)

When testing on the `test_execute_basic_operations` test case, the runtime will be setup and run the constructor ewasm at first for each test case,
And then following assert macros will call the one of the handlers of the runtime ewasm and assert the result in different way:
[ewasm_assert_eq](https://second-state.github.io/SewUp/sewup_derive/macro.ewasm_assert_eq.html),
[ewasm_assert_ok](https://second-state.github.io/SewUp/sewup_derive/macro.ewasm_assert_ok.html),
[ewasm_auto_assert_eq](https://second-state.github.io/SewUp/sewup_derive/macro.ewasm_auto_assert_eq.html),
[ewasm_rusty_assert_ok](https://second-state.github.io/SewUp/sewup_derive/macro.ewasm_rusty_assert_ok.html).

Choosing the macro based on the macro attribute you provide in [ewasm_main](https://second-state.github.io/SewUp/sewup_derive/attr.ewasm_main.html), you can follow the one of the examples, and the basic ideal on running test case is still the same.
