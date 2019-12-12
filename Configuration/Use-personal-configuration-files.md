Personal configuration files can be placed in the `~/.gdbinit.d/` directory, those files can be used to customize GDB or the dashboard.

For example:

```
set breakpoint pending on
set confirm off
set disassembly-flavor intel
dashboard registers -style column-major True
```
