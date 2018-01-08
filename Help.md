# CLI Usage
```shell
$ kmd help
  <kmd> <..args>     Execute kmd
  ls                 List available kmd(s)
  help               Display help
  source             Manage kmd sources
  version            List kmd version
  reset              Reset sources and settings
```

### Execute a kmd

A `kmder` command can be executed with the following syntax:

`<kmd> <..args>`

The first argument is the command to execute. The remaining arguments are delegated as arguments to the command.

### List kmd(s)

The `ls` kmd lists every available command from the configured sources:

```shell
$ kmd ls
kmder-kmds:
 btc
 delete
 fx
 get
 google
 set
```

### Manage Sources

The `source` command is used to manage sources:

```shell
$ kmd source help
  add <name> <path>  Add new kmd source
  ls                 List current sources
  rm  <name>         Remove kmd source
```
See the [source](../Sources) overview for more information.

### Version

The `version` command logs the version of `kmder` that is installed.

### Reset kmder

The `reset` command will reset the kmder [Conf](https://github.com/sindresorhus/conf), clearing all persisted data including configured source.

_Warning: Use with caution. This will delete your sources and any persistence kmds may be relining upon._