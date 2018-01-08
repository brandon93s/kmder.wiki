**Q: Why kmder with a "k"?**

**A:** [Commander](https://www.npmjs.com/package/commander) is an existing npm package. [Cmd.exe](https://www.microsoft.com/resources/documentation/windows/xp/all/proddocs/en-us/cmd.mspx?mfr=true) is the command interpreter on Microsoft, Windows. 

**Q: Why does kmder expose a `kmd` global and not a `kmder` global?**

It actually exposes both! `kmd` is shorter, and more direct (e.g. "command get ...args")