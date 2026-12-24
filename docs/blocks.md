# Blocks and how a file runs

A `.vtile` file is a sequence of blocks:

```text norun
verslang {
    ... Verslang code ...
}

versscript {
    ... Versscript code ...
}
```

A block starts on a line that begins with `verslang` or `versscript` and contains `{`, and ends at the matching `}`. Braces inside strings and comments do not count.

## Order of execution

1. **All `verslang` blocks** are joined, in file order, into one Verslang program and compiled into a DLL. This happens first, wherever the blocks are in the file.
2. **All `versscript` blocks** are joined, in file order, into one script, which then runs. Variables and functions from an earlier block are visible in a later one:

```vtile
versscript {
    var greeting = "hello"
    func twice(s) { return s + " " + s }
}

versscript {
    println(twice(greeting))
}
```

```text
hello hello
```

The same holds for the Verslang side: a function in one `verslang` block can call one defined in another.

## Line numbers stay right

Lines that belong to the other language are replaced by empty lines, so error messages point at the right line of the `.vtile` file:

```vtile
versscript {
    println("line 2 runs")
    println(missing_name)
}
```

```text error
missing_name
ex.vs:3
```

The error above is reported at line 3, the line it has in the `.vtile` file (the file name shown is the generated script, `ex.vs` for `ex.vtile`).

## Outside the blocks

Empty lines and comment lines (`§ ...` or `// ...`) may sit between blocks. Any other text outside a block is ignored with a warning:

```text norun
warning[vtile]: app.vtile:12: code outside a block is ignored
```

## Writing blocks

- Put the code on the lines **between** the braces. Code written on the opening line after `{` is not part of the block.
- Code on the closing line before the final `}` is kept.
- Each language uses its own comment style inside its blocks; `§` works in both.
- A Versscript `<settings: ...>` line and a `Permissions { }` block go at the top of the first `versscript` block.
- A file may have only `versscript` blocks (no compiler needed) or only `verslang` blocks (it is then only compiled, which checks it).
