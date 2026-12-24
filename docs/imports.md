# Imports and files

## Verslang imports

`import "std/..."` loads the Verslang standard library as usual. `import "file.vlang"` loads a file **relative to the `.vtile` file**, so a project can keep its native code in ordinary `.vlang` files next to it:

```text norun
my-tool/
  tool.vtile          verslang { import "parser.vlang" ... }  versscript { ... }
  parser.vlang
```

The docs site does exactly this: its `main.vtile` imports `md.vlang`, the same Markdown renderer the Verslang docs site uses.

## Versscript imports

`import server`, `import json` and the other built-in modules work as in any script. `import file:"helpers.vs"` is resolved against the `.vtile` file's folder. `require("./helpers")` is not rewritten, so give it a path built from `VTILE_DIR`.

## Files at run time

The script runs from the folder you started it in, not from the `.vtile` file's folder. To open files that sit next to the `.vtile` file, build the path from `VTILE_DIR`:

```vtile
versscript {
    Permissions { allow file.read }
    var here = env.get("VTILE_DIR")
    var me = file.read(here + "/ex.vtile")
    println(contains(me, "VTILE_DIR"))
}
```

```text
true
```

When the file runs as a module (`vtile module ...`), `VERS_MODULE_DIR` is the module folder; the docs site takes `VERS_MODULE_DIR` and falls back to `VTILE_DIR` when it is not set, so it works both ways.

## Where the generated files go

vtile writes the extracted script, the extracted Verslang program and the DLL to a cache folder per `.vtile` file:

```text norun
%LOCALAPPDATA%\Versscript\vtile-cache\<name>_<hash>\
    <name>.vlang     the joined verslang blocks
    <name>.dll       the compiled native part
    <name>.vs        the joined versscript blocks
```

So a `.vtile` file can live in a read-only folder (such as `Program Files`). The DLL is rebuilt only when the `.vtile` file is newer than it, or when `VTILE_REBUILD` is set. If you change a `.vlang` file it imports without touching the `.vtile` file, set `VTILE_REBUILD=1` once.
