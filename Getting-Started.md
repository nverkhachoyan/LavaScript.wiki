# Getting Started
To get started with LavaScript, first ensure that you have [Rust](https://www.rust-lang.org/) installed on your computer and have configured your terminal environment such that the `cargo` command is available to you from the command line.\
After this, clone this repository and navigate to it with your terminal. from there, you may compile any LavaScript code held in .lava files using the following command:\
`cargo run -- <path-to-source-file>`\
This will output the resultant compiled code to a .js file with the same path as the source file. If you would like to manually specify the output destination, use the command:\
`cargo run -- <path-to-source-file> <path-to-output-file>` 
