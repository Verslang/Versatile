# How it works

What `vtile app.vtile` does, step by step (the code is `runVtile` in Versscript's `src/main.cpp`):

1. **Read and split.** Every line is assigned to the `verslang` side, the `versscript` side, or neither. Each side gets a full-length copy of the file in which the other side's lines are empty, so line numbers match the original.
2. **Fix imports.** In both copies, `import "x"` lines whose target exists next to the `.vtile` file are rewritten to absolute paths, because the copies are compiled and run from the cache folder.
3. **Compile the native part.** The Verslang copy is written to `%LOCALAPPDATA%\Versscript\vtile-cache\<name>_<hash>\<name>.vlang` and compiled with `verslang <file> --format dll -q -o <name>.dll`, unless the DLL is already newer than the `.vtile` file. The DLL exports the functions marked `export`; its entry point returns success, and it carries base relocations, so Windows can load it at any address.
4. **Set the environment.** `VTILE_DLL` = the DLL path, `VTILE_DIR` = the `.vtile` file's folder.
5. **Run the script.** The Versscript copy is written next to the DLL as `<name>.vs` and run like any script, with the same command-line options.

`cpp.call` is a plain function-pointer call: it looks up the exported name with `GetProcAddress`, builds the JSON argument text, calls `const char* f(const char*)` and copies the returned string. There is no separate runtime or marshalling layer, so a call costs about as much as a Versscript function call plus the text conversion.

## Exported functions in the DLL

Verslang compiles `export function f(args: ptr<u8>) -> ptr<u8>` with the Windows x64 calling convention: the argument arrives in `rcx`, the result is returned in `rax`, which is exactly the `const char* (*)(const char*)` that `cpp.call` expects.

## Checking what a DLL exports

`cpp.hasFunction(lib, "name")` answers it from the script. From a terminal, `dumpbin /exports <name>.dll` (Visual Studio tools) lists the exported names.
