## Install

Install with yarn:

```shell
yarn global add kmder
```

or with npm:

```shell
npm install kmder --global
```

## Getting Started

Get started by adding a new [source](Sources) and writing your first [command](Commands). 

Alternatively, get started with [kmder-kmds](https://github.com/brandon93s/kmder-kmds) which provides a set of pre-built commands to get you started.

Finally, kmder's builtin commands (`help`, `ls`, `source`, `version`) are all [implemented as custom commands](https://github.com/brandon93s/kmder/tree/master/src/builtins). Kmder isn't directly aware of these commands. Builtins are injects as a [default source](https://github.com/brandon93s/kmder/blob/a3f5d3e01dccfad221e500bf5c18079bab9a6277/cli.js#L8-L12) and function in the same way as commands users would implemented!

