# Getting Started
LavaScript is a lightweight OOPL, and as such, setting up the compiler is equally lightweight.
## Installation
To get started with LavaScript, first ensure that you have [Rust](https://www.rust-lang.org/) installed on your computer and have configured your terminal environment such that the `cargo` command is available to you from the command line.\
After this, clone this repository and navigate to it with your terminal. 

## Usage
In order to use the compiler, you must first have a LavaScript source file stored in a .lava file.\
Compiling code from a source file can be accomplished using the following command:\
`cargo run -- <path-to-source-file>`\
This will output the resultant compiled code to a .js file with the same path as the source file. If you would like to manually specify the output destination, use the command:\
`cargo run -- <path-to-source-file> <path-to-output-file>` 
