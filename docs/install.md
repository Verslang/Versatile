# Install

vtile needs two programs:

| Program | Comes from | Used for |
|---|---|---|
| `vtile.exe` / `verss.exe` | the Versscript installer | runs the file and the Versscript blocks |
| `verslang.exe` | the Verslang installer | compiles the Verslang blocks |

Install both (Versscript first or second, it does not matter) and open a new terminal:

```text norun
> vtile --version
Versscript v2.0.0
> verslang --version
Verslang v2.0.0
```

`vtile.exe` is the same program as `verss.exe`; started under the name `vtile` it treats its argument as a `.vtile` file.

## How vtile finds the compiler

In this order:

1. a `verslang.exe` next to `vtile.exe`,
2. the Verslang installation next to the Versscript one (`Program Files\Verslang\bin`), or a development build in a sibling `Verslang\build` folder,
3. `verslang` on `PATH`.

If none is found, a file with Verslang blocks stops with `[vtile] verslang not found (install Verslang or add it to PATH)`. Files with only `versscript { }` blocks run without it.

## Platform

The native side is loaded as a Windows DLL, so `.vtile` files with Verslang blocks run on **Windows x64**. Versscript-only `.vtile` files run wherever Versscript runs.
