# Running vtile files

```text norun
vtile file.vtile [options] [-- arguments]
verss file.vtile [options] [-- arguments]          same thing
vtile module <author:name> [arguments]             run an installed module
```

All Versscript options work, because the Versscript blocks run as a normal script: `--debug`, `--trace`, `--step`, `--break=file:line`, `--strict`, `-nowarn`, `-key:value`. Arguments after `--` arrive in `ARGV`:

```vtile
versscript {
    println("got " + length(ARGV) + " argument(s)")
}
```

```text
got 0 argument(s)
```

## Environment variables

| Variable | Meaning |
|---|---|
| `VTILE_DLL` | set by vtile: path of the compiled Verslang part |
| `VTILE_DIR` | set by vtile: the folder of the `.vtile` file |
| `VTILE_REBUILD` | set it yourself (any value) to recompile even when nothing changed |

```vtile
versscript {
    var dir = env.get("VTILE_DIR")
    println(length(dir) > 0)
}
```

```text
true
```

## Exit code

The exit code is the script's exit code, or 1 when the Verslang part does not compile. Compile errors use line numbers of the `.vtile` file itself.
