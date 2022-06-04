#### Adding Rust Nightly

To check if you already have the nightly channel added for Rust, use:

```sh
rustup show
```

This will give you infomation about which build channels you have for rust and which one is active. If you have the nightly, you should see something like this:

```sh
Default host: x86_64-unknown-linux-gnu
rustup home:  /home/<username>/.rustup

installed toolchains
--------------------

stable-x86_64-unknown-linux-gnu (default)
nightly-x86_64-unknown-linux-gnu

active toolchain
----------------

stable-x86_64-unknown-linux-gnu (default)
rustc 1.61.0 (fe5b13d68 2022-05-18)
```

If you don't see the nightly build you can add it using the following command:

```sh
rustup install nightly
```

This will add the option to use the nightly build of Rust for this and any other projects.
Note you don't have to switch to the nightly to be the active toolchain but can use it specific projects, see below.

```sh
cargo +nightly install --git https://github.com/Champii/Rock --locked
rock -V
```