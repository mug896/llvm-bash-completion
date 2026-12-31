# LLVM Bash Completion

This script dynamically generates completion values based on
the help output of each command.
This script was written for LLVM 23.1.7.
You can download pre-compiled LLVM binary packages from the URL below.  

https://github.com/llvm/llvm-project/releases

The completion scripts for the `clang` and `clang++` commands can be downloaded separately from the URL below.

https://github.com/mug896/clang-bash-completion



## Usage


This script requires the external command `fzf` to use.  
Therefore, first install the `fzf` command as follows.  

```sh
bash$ sudo apt install fzf
```

You can try to search for completion words using the glob characters 
`*`, `?`, `[]` while writing the command line like this:

```sh
bash$ opt -O1 foo.bc -*debug*[tab]

bash$ opt -O1 foo.bc -*[tab]
```


## Installation

Copy the contents of the llvm-bash-completion.sh to ~/.bash_completion  
Open new terminal and try auto completion !


