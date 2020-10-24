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


# Know your utilities
 - cargo: to format, check and fix code, to build test and benchmark projects
 - rustup: to install and update rust and utilities, to change default version or run with a different version than default (nightly, stable),  lookup documentation

# Test it!
```
cd /tmp
cargo new yo
tree
cd yo
# compile and run your program:
cargo run

cargo build --release
ls -lh target/release/yo

# You just built the fastest of all memory-safe hello-world (zig folks might disagree)!

# cargo creates the required git files by default:
git status
```
Note: If you wonder why this works, `cargo new` sets up your project with the minimum required to create a small working binary, a "hello world".

# Other tools
* `cargo install cargo-edit`: To add/rm dependencies without having to edit Cargo.toml (like npm). It makes a big difference early in a project, no need to lookup the cargo.toml syntax.
* `cargo install cargo-watch`: run builds and/or tests continually!

# Editors / IDEs
## vim
There are different options, this is probably one of the highest friction/useful ratio setup:
1. Install rust-analyser manually https://rust-analyzer.github.io/manual.html#rust-analyzer-language-server-binary
2. Add the following to your ~/.vimrc, note:
    1. If you already use vim-plug, you won't need the `call...begin/end` lines
    1. If you already use ALE, you might already have some of the config
    1. The nmap bindings are just mine, which ones you use has no relevance to functionalities
    1. There is more to ALE, find definitions, find references etc...
```
" ALE
let g:ale_completion_enabled = 1 
let g:ale_linters = {'rust': ['analyzer', 'cargo']}
let g:ale_fixers = {'rust': ['rustfmt']}
let g:ale_rust_cargo_use_clippy = 1 
" /ALE
" .../...
call plug#begin('~/.vim/plugged')
Plug 'dense-analysis/ale'
call plug#end()
" .../...
nmap <silent> <C-f> <Plug>(ale_fix)
nmap <silent> <C-l> <Plug>(ale_lint)
nmap <silent> <C-k> <Plug>(ale_previous_wrap)
nmap <silent> <C-j> <Plug>(ale_next_wrap)
```

## VSCode
### Extensions
Search and add the following extensions:
* Rust
* rust-analyser



### Run from menu
I lost patience, I'm happy to run it from the terminal directly, but:
https://stackoverflow.com/questions/46885292/how-to-launch-a-rust-application-from-visual-studio-code

## Intellij IDEA
Install the plugin: https://intellij-rust.github.io/docs/quick-start.html  
File ➞ Settings/Preferences ➞ Plugins ➞ Rust

# Check your config
To check that your editor/IDE is set properly and recognize errors, add the following two lines to your hello world:
```
  let x =3;
  x += 4;
```
By default, Rust variables are immutable, therefore, therefore above code is not valid, your editor should point this out. Both VSCode and IDEA are able to fix it. Also, note for some type of errors, rust-analyser works from files, and you will need to save your code after you fix errors in vim, or in VSCode if you have configure it not to save automatically.