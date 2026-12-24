# Passing data

Everything crosses the boundary as **text**. That keeps the interface simple; these are the patterns for the common kinds of data.

## Numbers

Send them as they are (they become text automatically), read them with `vtile_int`, return them with `vtile_from_int` and convert back with `toInt`:

```vtile
verslang {
    import "std/vtile"
    export function square(args: ptr<u8>) -> ptr<u8> {
        declare n: i64 = vtile_int(args, 0)
        return vtile_from_int(n * n)
    }
}

versscript {
    var lib = cpp.load(env.get("VTILE_DLL"))
    var r = toInt(cpp.call(lib, "square", 12))
    println(r + 1)
}
```

```text
145
```

## Text with any characters

Quotes, backslashes, tabs and newlines are escaped by `cpp.call` and decoded by `vtile_arg`, so text arrives exactly as it was sent:

```vtile
verslang {
    import "std/string"
    import "std/vtile"
    export function size(args: ptr<u8>) -> ptr<u8> {
        declare s = vtile_arg(args, 0)
        return vtile_from_int(str_len(s))
    }
}

versscript {
    var lib = cpp.load(env.get("VTILE_DLL"))
    println(cpp.call(lib, "size", "say \"hi\"\n\\end"))
}
```

```text
13
```

## Lists

Join a list into one text and split it again on the other side. Here Verslang sums a comma-separated list:

```vtile
verslang {
    import "std/vtile"
    export function sum_csv(args: ptr<u8>) -> ptr<u8> {
        declare s = vtile_arg(args, 0)
        mutable total: i64 = 0
        mutable cur: i64 = 0
        mutable i: u64 = 0
        while s[i] != 0 {
            if s[i] == ',' { total = total + cur; cur = 0 }
            else { cur = cur * 10 + (s[i] - '0') }
            i = i + 1
        }
        return vtile_from_int(total + cur)
    }
}

versscript {
    var lib = cpp.load(env.get("VTILE_DLL"))
    var nums = range(1, 101)
    println(cpp.call(lib, "sum_csv", join(nums, ",")))
}
```

```text
5050
```

## Several results

Return them separated by a character that cannot appear in the values and split in Versscript. The docs site uses the unit separator `\x1F` (character 31) to return a page title and its HTML in one call:

```vtile
verslang {
    import "std/vtile"
    export function minmax(args: ptr<u8>) -> ptr<u8> {
        declare a: i64 = vtile_int(args, 0)
        declare b: i64 = vtile_int(args, 1)
        declare out = buffer_new()
        if a < b { out.append_int(a); out.append(","); out.append_int(b) }
        else { out.append_int(b); out.append(","); out.append_int(a) }
        return out.cstr()
    }
}

versscript {
    var lib = cpp.load(env.get("VTILE_DLL"))
    var parts = split(cpp.call(lib, "minmax", 9, 4), ",")
    println("min " + parts[0] + ", max " + parts[1])
}
```

```text
min 4, max 9
```

## Structured data

For objects, send `JSON.stringify(value)` and return JSON that the script reads with `JSON.parse`. For large data (files, images), pass a **path** and let Verslang read the file itself: that avoids copying the data through text at all.
