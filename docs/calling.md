# Calling Verslang from Versscript

## On the Verslang side: export

Only functions marked `export` can be called from the script. Every exported function has the same shape:

```text norun
export function name(args: ptr<u8>) -> ptr<u8>
```

- `args` is a text that holds **all** arguments as a JSON array of strings, for example `["hello","42"]`.
- The return value is a null-terminated string. Versscript receives it as a string.

`std/vtile` reads the arguments for you:

| Function | Gives |
|---|---|
| `vtile_arg(args, i)` | argument `i` (from 0) as a new string, escapes decoded |
| `vtile_int(args, i)` | argument `i` as `i64` |
| `vtile_count(args)` | number of arguments |
| `vtile_from_int(n)` | a number as a new string, to return it |

## On the Versscript side: load and call

```vtile
verslang {
    import "std/string"
    import "std/vtile"

    export function describe(args: ptr<u8>) -> ptr<u8> {
        declare b = buffer_new()
        b.append("got ")
        b.append_int(vtile_count(args))
        b.append(" args, first is '")
        b.append(vtile_arg(args, 0))
        b.append("'")
        return b.cstr()
    }
}

versscript {
    var lib = cpp.load(env.get("VTILE_DLL"))
    println(cpp.call(lib, "describe", "alpha", 2, true))
    println(cpp.hasFunction(lib, "describe") + " " + cpp.hasFunction(lib, "nope"))
}
```

```text
got 3 args, first is 'alpha'
true false
```

| Versscript | Does |
|---|---|
| `cpp.load(path)` | load the DLL; returns a handle, or an object with `error` and `code` when it fails. The file's own `VTILE_DLL` needs no permission; other DLLs need `allow cpp` |
| `cpp.call(handle, "name", a, b, ...)` | call an exported function; every argument is converted to text |
| `cpp.hasFunction(handle, "name")` | whether the DLL exports that name |
| `cpp.unload(handle)` | unload the DLL |

Calling a name that is not exported returns the string `Error: function 'name' not found in library` instead of throwing; check with `cpp.hasFunction` when unsure.

## Wrapping it

Calls read best behind small Versscript functions:

```vtile
verslang {
    import "std/vtile"
    export function gcd(args: ptr<u8>) -> ptr<u8> {
        mutable a: i64 = vtile_int(args, 0)
        mutable b: i64 = vtile_int(args, 1)
        while b != 0 {
            declare t: i64 = a % b
            a = b
            b = t
        }
        return vtile_from_int(a)
    }
}

versscript {
    var native = cpp.load(env.get("VTILE_DLL"))
    func gcd(a, b) { return toInt(cpp.call(native, "gcd", a, b)) }

    println(gcd(84, 36) + gcd(17, 5))
}
```

```text
13
```

`toInt` turns the returned text back into a number, so `gcd(84, 36) + gcd(17, 5)` adds 12 and 1.

## Memory of returned strings

The string you return must stay valid until Versscript has copied it, which happens right after the call. Returning a freshly allocated string (as `vtile_from_int` and `buffer` do) is always safe; it is never freed, which is fine for occasional calls. For a function called very often, keep one global result pointer and free the previous result at the start of each call:

```text norun
mutable last: ptr<u8> = null

export function step(args: ptr<u8>) -> ptr<u8> {
    if last != null { memory.free(last) }
    last = vtile_from_int(vtile_int(args, 0) * 2)
    return last
}
```
