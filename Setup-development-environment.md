# Installation
1. Rust (verison 1.57.0)
> `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh  `
2. near api
> `npm install -g near-cli`
3. build lock_unlock_account_contract (run command in lock_unlock_account_contract dir)
> `./build.sh`
4. build contract
> 
> `rustup +nightly target add wasm32-unknown-unknown`
> or
> `rustup target add wasm32-unknown-unknown`
> `./build.sh`
5. build frontend
> ```
> yarn install
> npm install
> yarn deploy:contract:dev
> yarn start
> ```

# Dev tools
1. Rust code formatting
- installation:  `rustup component add rustfmt`
- usage: `cargo fmt`