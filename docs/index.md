# vtile

A `.vtile` file holds **Versscript and Verslang in one file**. The Verslang blocks are compiled to native machine code, the Versscript blocks run as a script, and the script calls the native functions by name.

```vtile
verslang {
    import "std/vtile"

    export function triangle(args: ptr<u8>) -> ptr<u8> {
        declare n: i64 = vtile_int(args, 0)
        mutable sum: i64 = 0
        mutable i: i64 = 1
        while i <= n { sum = sum + i; i = i + 1 }
        return vtile_from_int(sum)
    }
}

versscript {
    var lib = cpp.load(env.get("VTILE_DLL"))
    foreach (n in [10, 100, 1000000]) {
        println("1 + ... + " + n + " = " + cpp.call(lib, "triangle", n))
    }
}
```

```text
1 + ... + 10 = 55
1 + ... + 100 = 5050
1 + ... + 1000000 = 500000500000
```

The loop over a million numbers runs as native code; everything around it (the list, the text, the output) is ordinary Versscript.

## Why

- **Versscript** is quick to write: classes, closures, JSON, HTTP servers, files, a big library.
- **Verslang** compiles to x86-64 machine code: tight loops, byte-level parsing, memory you control.
- A **.vtile** file lets one program use both, without a build system, a C compiler or a separate project.

## What you need

vtile is part of Versscript. The `vtile` command (or `verss file.vtile`) runs the file, and it calls the Verslang compiler for the native part, so **install both Versscript and Verslang**. See [Install](install.md).

## Where to go next

1. [Your first .vtile file](first-file.md)
2. [Blocks and how a file runs](blocks.md)
3. [Calling Verslang from Versscript](calling.md) and [Passing data](data.md)

The languages themselves are documented on their own sites: `verss module docs:verss` (port 4412) and `vlang module docs:vlang` (port 4410).

> This site is itself a `.vtile` program: Verslang renders the Markdown, Versscript serves the pages. Run `vtile module docs:vtile` and open http://localhost:4411. See [vtile modules and the docs site](modules.md).
