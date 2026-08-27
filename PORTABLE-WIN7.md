# Experimental portable Win7 launcher

This branch adds a relative-path launch mode to `VxKexLdr`: launching the
built `VXKEX.exe` without arguments starts `./llama-server.exe` and sets the
working directory to the directory containing the launcher.

This is **not** a replacement for VxKex installation or IFEO configuration.
The VxKex DLL still has to be loaded into the launcher/target process by the
normal VxKex mechanism. It does not provide XP support.

Expected layout:

```
VXKEX.exe
llama-server.exe
KexDll.dll
KxBase.dll
KxUser.dll
...
models/
```
