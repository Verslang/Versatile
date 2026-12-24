# std/vtile reference

`import "std/vtile"` in a `verslang` block. It also imports `std/string` and `std/buffer`.

## The calling convention

`cpp.call(lib, "name", a, b, ...)` calls

```text norun
export function name(args: ptr<u8>) -> ptr<u8>
```

with `args` = the arguments as a JSON array of strings. Each argument is converted to text with Versscript's `toString`, then `"`, `\`, newline, carriage return and tab are escaped (`\"`, `\\`, `\n`, `\r`, `\t`). Example: `cpp.call(lib, "f", 42, "a\"b")` passes `["42","a\"b"]`.

The returned pointer is read as a null-terminated string and copied right away.

## Functions

| Function | Returns |
|---|---|
| `vtile_arg(args: ptr<u8>, index: u64) -> ptr<u8>` | argument `index` (0 = first) as a new heap string with escapes decoded; `""` when there is no such argument. Free it with `memory.free` when you are done, or return it. |
| `vtile_int(args: ptr<u8>, index: u64) -> i64` | argument `index` parsed with `str_to_int` (0 when missing or not a number) |
| `vtile_count(args: ptr<u8>) -> u64` | the number of arguments |
| `vtile_from_int(value: i64) -> ptr<u8>` | `value` as a new heap string, ready to return |
| `vtile_skip_string(args: ptr<u8>, start: u64) -> u64` | low-level: index after the JSON string that starts after `start` |

```vtile
verslang {
    import "std/vtile"
    export function info(args: ptr<u8>) -> ptr<u8> {
        declare out = buffer_new()
        mutable i: u64 = 0
        while i < vtile_count(args) {
            if i > 0 { out.append("|") }
            out.append(vtile_arg(args, i))
            i = i + 1
        }
        return out.cstr()
    }
}

versscript {
    var lib = cpp.load(env.get("VTILE_DLL"))
    println(cpp.call(lib, "info", 1, "two", 3.5, null, [1, 2]))
}
```

```text
1|two|3.5|null|[1, 2]
```

Arrays and objects arrive in their printed form (`[1, 2]`); for real structure, send `JSON.stringify(value)`.
