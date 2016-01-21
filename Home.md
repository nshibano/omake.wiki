# List of build patterns of OMake for testing

|Name|Host|Target|OCaml Compiler|CC used by ocamlopt|CC used to compile clib of OMake|Make|Shell|Build command|
|---|---|---|---|---|---|---|---|---|
|MinGW|Cygwin|Win32|OCaml for Windows|i686-w64-mingw32-gcc-4.9.2.exe(Cygwin)|i686-w64-mingw32-gcc-4.9.2.exe(Cygwin)|GNU Make(Cygwin)|Cygwin console(bash)| make bootstrap-mingw; edit .config ... ? |
|MSVC|Cygwin|Win32|OCaml for Windows|i686-w64-mingw32-gcc-4.9.2.exe(Cygwin)|cl.exe(VS2015)|nmake|Command Prompt|nmake ???|
|Cygwin|Cygwin|Cygwin|OCaml package of Cygwin| |gcc of Cygwin| gcc of Cygwin|GNU Make(cygwin)|Cygwin Console(bash)|./configure -PREFIX=/cygdrive/c/Program Files(x86)/OMake; ...? |
|Unix|||||||||
