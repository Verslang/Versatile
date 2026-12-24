# Your first .vtile file

Save this as `hello.vtile`:

```vtile
verslang {
    import "std/string"
    import "std/vtile"

    § Returns the first argument in upper case.
    export function shout(args: ptr<u8>) -> ptr<u8> {
        declare text = vtile_arg(args, 0)
        str_upper(text)
        return text
    }
}

versscript {
    var lib = cpp.load(env.get("VTILE_DLL"))
    println(cpp.call(lib, "shout", "hello from versscript"))
}
```

```text
HELLO FROM VERSSCRIPT
```

Run it:

```text norun
> vtile hello.vtile
[vtile] compiling 1 verslang block(s) -> C:\Users\you\AppData\Local\Versscript\vtile-cache\hello_1a2b3c\hello.dll
HELLO FROM VERSSCRIPT
```

The `[vtile] compiling` line (on standard error) appears only when the Verslang part changed; the next run starts immediately.

## What happened

1. vtile split the file into its two languages.
2. The `verslang { }` block was compiled into a DLL. `export` makes `shout` callable from outside.
3. The `versscript { }` block ran as a script. `env.get("VTILE_DLL")` is the path of that DLL.
4. `cpp.load` loaded it, and `cpp.call(lib, "shout", ...)` called the native function with the argument and returned its result as a string.

## The rules in short

- Every exported function has the shape `export function name(args: ptr<u8>) -> ptr<u8>`.
- `args` holds all arguments; read them with `vtile_arg(args, i)` (text) and `vtile_int(args, i)` (numbers) from `std/vtile`.
- Return a string; for numbers use `vtile_from_int(n)`. Versscript turns it back into a number with `toInt(...)`.

Next: [Blocks and how a file runs](blocks.md).
