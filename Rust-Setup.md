# Install Rust

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Use option 1) Proceed with installation

Confirm this has been added to your `~/.profile`:  
`source $HOME/.cargo/env`

(Or `export PATH="$HOME/.cargo/bin:$PATH"` if you had installed Rust in the past).

You *might* need to run `source $HOME/.cargo/env` in new terminals on some OSe/environment, until the next reboot (eg: GNOME).

`rustc --version` should show 1.47.0 (as of 2020/10/21).


# Know your utiliies
 - cargo: to format, check and fix code, to build test and benchmark projects
 - rustup: to install and update rust and utilities, to change default version or run with a different version than default (nightly, stable),  lookup documentation

# Test it!
```
cd /tmp
cargo new yo
tree
cd yo
cargo run # compiles and runs your program

cargo build --release
ls -lh target/release/yo
# you just built the fastest of all memory-safe hello-world (zig folks might disagree)

# cargo creates the required git files by default:
git status

rm -rf yo # if you like
```
Note: If you wonder why this work, `cargo new` sets up your project with the minimum required to create a small working binary, a "hello world".
