# vtile modules and the docs site

## Running a module

```text norun
vtile module docs:vtile               this site on http://localhost:4411
vtile module docs:vtile run 8000      on another port
vtile module docs:vtile build out     write static HTML into ./out
vtile module list                     everything installed
```

`module <author:name>` finds the module folder `@author/name` and runs its `main` file. A folder may contain `main.vs`, `main.vtile` or `main.vlang`; the right tool is chosen automatically, so `vtile module docs:vlang` starts the Verslang site and `vlang module docs:vtile` starts this one.

Module folders are searched in:

1. `%VERS_MODULE_PATH%` (if set),
2. `./vs_modules` and `./modules` in the current folder,
3. `%USERPROFILE%\.versscript\modules` and `%USERPROFILE%\.verslang\modules`,
4. the `modules` folder of the Versscript and Verslang installations.

Inside the module, `ARGV` holds the arguments after the name, and these variables are set:

| Variable | Value |
|---|---|
| `VERS_MODULE_DIR` | the module's folder |
| `VERS_MODULE_NAME` | `author:name` |
| `VTILE_DLL`, `VTILE_DIR` | as for any `.vtile` file |

## Writing your own

```text norun
%USERPROFILE%\.versscript\modules\@me\wc\main.vtile
```

```vtile
verslang {
    import "std/vtile"
    export function words(args: ptr<u8>) -> ptr<u8> {
        declare s = vtile_arg(args, 0)
        mutable n: i64 = 0
        mutable inword: bool = false
        mutable i: u64 = 0
        while s[i] != 0 {
            declare space: bool = s[i] == ' ' || s[i] == 10 || s[i] == 13 || s[i] == 9
            if !space && !inword { n = n + 1 }
            inword = !space
            i = i + 1
        }
        return vtile_from_int(n)
    }
}

versscript {
    Permissions { allow file.read }
    var lib = cpp.load(env.get("VTILE_DLL"))
    foreach (path in ARGV) {
        println(path + ": " + cpp.call(lib, "words", file.read(path)) + " words")
    }
}
```

Then `vtile module me:wc notes.txt` works from any folder. Because the module is installed globally, it behaves like a new command.

## How this site works

`modules/@docs/vtile/` contains:

| File | Role |
|---|---|
| `main.vtile` | the program: a `verslang` block that exports `render` and `escape`, and a `versscript` block with the layout and the HTTP server |
| `md.vlang` | the Markdown renderer in Verslang, shared with the Verslang docs site |
| `style.css` | the stylesheet shared by all three docs sites |
| `pages/` | these pages (in the repository they are read from `docs/`) |

For each request, the script calls `cpp.call(LIB, "render", path, flag)`; the native side reads the Markdown file, renders it and returns `title \x1F html`. The script splits that, wraps it in the layout and sends it. `build <dir>` does the same for every page in `nav.txt` and writes `.html` files with relative links.

The other two sites do the same job in a single language each: the Verslang site is pure Verslang (including the HTTP server, on Winsock), the Versscript site is pure Versscript. All three produce the same HTML from the same Markdown.
