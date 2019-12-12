Some settings make more sense if tied to a particular *project*, GDB natively supports [autoloading][] files named `.gdbinit` just make sure to enable this feature by placing the following in a [personal][] configuration file:

```
add-auto-load-safe-path /path/to/my/projects/
```

[autoloading]: https://sourceware.org/gdb/current/onlinedocs/gdb/Auto_002dloading-safe-path.html
[personal]: Use-personal-configuration-files
