# Installation
1. Rust (verison 1.57.0)
> `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh  `
2. near api
> `npm install -g near-cli`
3. build lock_unlock_account_contract
> `./build.sh`
4. build contract
> ```
> rustup +nightly target add wasm32-unknown-unknown
> rustup target add wasm32-unknown-unknown
> ```
5. build frontend
> ```
> yarn install
> yarn deploy:contract:dev
> yarn start
> ```

# Dev tools
1. Rust code formatting
- installation:  `rustup component add rustfmt`
- usage: `cargo fmt`