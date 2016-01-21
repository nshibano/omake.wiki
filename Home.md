List of build patterns of OMake for testing

|Host|Target|OCaml|CC|Shell|Build command|
|---|---|---|---|---|---|
|Win32|Win32|OCaml for Windows|i686-w64-mingw32-gcc-4.9.2.exe(Cygwin)|Cygwin console(bash)| make bootstrap-mingw; ...  |
|Win32|Cygwin|OCaml from Cygwin| |Cygwin Console(bash)|./configure -PREFIX=/cygdrive/c/Program Files(x86)/OMake; ...? |
