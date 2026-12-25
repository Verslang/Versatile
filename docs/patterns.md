# Patterns

## Native core, scripted shell

Keep the part that loops over many bytes or numbers in Verslang, and everything else (arguments, files, output, error handling) in Versscript.

```vtile
verslang {
    import "std/vtile"

    § Count how many numbers below the limit are prime (sieve of Eratosthenes).
    export function count_primes(args: ptr<u8>) -> ptr<u8> {
        declare limit: u64 = vtile_int(args, 0)
        declare flags: ptr<u8> = memory.allocate(limit + 1)
        mutable count: i64 = 0
        mutable i: u64 = 2
        while i < limit {
            if flags[i] == 0 {
                count = count + 1
                mutable j: u64 = i * i
                while j < limit { flags[j] = 1; j = j + i }
            }
            i = i + 1
        }
        memory.free(flags)
        return vtile_from_int(count)
    }
}

versscript {
    var lib = cpp.load(env.get("VTILE_DLL"))
    foreach (limit in [100, 10000, 1000000]) {
        println("primes below " + limit + ": " + cpp.call(lib, "count_primes", limit))
    }
}
```

```text
primes below 100: 25
primes below 10000: 1229
primes below 1000000: 78498
```

## Script-side tests for native code

Versscript's `test()` and `assertEqual()` make a quick test bench for the Verslang functions:

```vtile
verslang {
    import "std/string"
    import "std/vtile"
    export function reverse(args: ptr<u8>) -> ptr<u8> {
        declare s = vtile_arg(args, 0)
        declare n: u64 = str_len(s)
        mutable i: u64 = 0
        while i < n / 2 {
            declare t: u8 = s[i]
            s[i] = s[n - 1 - i]
            s[n - 1 - i] = t
            i = i + 1
        }
        return s
    }
}

versscript {
    var lib = cpp.load(env.get("VTILE_DLL"))
    func rev(s) { return cpp.call(lib, "reverse", s) }
    test("empty", () => { assertEqual(rev(""), "") })
    test("odd", () => { assertEqual(rev("abc"), "cba") })
    test("quotes", () => { assertEqual(rev("a\"b"), "b\"a") })
}
```

```text
  PASS empty
  PASS odd
  PASS quotes
```

## Fail early when the native part is missing

Loading the file's own part (`VTILE_DLL`) needs no permission. Any other DLL needs `allow cpp`:

```vtile
versscript {
    try { cpp.load("other.dll") } catch (e) { println("without permission: denied") }

    Permissions { allow cpp }
    var lib = cpp.load("does-not-exist.dll")
    if (lib.error != null) {
        println("could not load: code " + lib.code)
    }
}
```

```text
without permission: denied
could not load: code 126
```

Windows error 126 means "module not found".

## A server with a native renderer

The vtile docs site (`modules/@docs/vtile/main.vtile`) is the complete version of this pattern: Verslang renders Markdown to HTML, Versscript reads `nav.txt`, builds the page layout and answers HTTP requests with the `server` module. See [vtile modules and the docs site](modules.md).
