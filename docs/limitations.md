# Known limitations

- **Windows x64 only** for files with Verslang blocks: the native part is a Windows DLL loaded with `LoadLibrary`. On other systems `cpp.load` returns a "not supported" message.
- **Text only across the boundary.** Arguments and results are strings; numbers are converted both ways. See [Passing data](data.md).
- **One direction.** Versscript calls Verslang; Verslang cannot call back into the script.
- **Opening line of a block.** Code written on the same line as `verslang {` or `versscript {` is not part of the block; start the code on the next line.
- **Rebuild detection** compares the DLL with the `.vtile` file only. After editing an imported `.vlang` file, run once with `VTILE_REBUILD=1`.
- **Other DLLs need permission.** A `.vtile` file loads its own compiled part freely; loading any other DLL needs `Permissions { allow cpp }`. Native code in your own part is not sandboxed, so only run `.vtile` files you trust.
- **Errors in native code** (a bad pointer, an endless loop) are not caught by Versscript: they end or hang the whole process, as in any native program.
- **Returned strings** must stay valid until the call returns; see "Memory of returned strings" in [Calling Verslang from Versscript](calling.md).
