## Overview

Kmder uses _sources_ to manage collections of commands. A source can be:

- A folder (or folder of folders) containing commands
- A single command file

Kmder will detect all `.js` and `.json` files in a source and attempt to parse and load them as commands. 

## CLI Usage

```shell
$ kmd source help
  add <name> <path>  Add new kmd source
  ls                 List current sources
  rm  <name>         Remove kmd source
```

### Add a source

A new source can be added to Kmder with `kmd source add <name> <path>` where:

- `<name>` is a unique identifier for the source
- `<path>` is the location of the source

Once added, all commands in the source will be available via Kmder. 

### List sources

To list all currently installed sources, use `kmd source ls`.

### Remove a source

To remove a source that you've added with `kmd source add`, run `kmd source rm <name>` where:

- `<name>` is the unique identifier provided to the `add` command. 