# List of build patterns of OMake for testing

|Host|Target|OCaml Compiler|C Compiler|Shell|Build command|
|---|---|---|---|---|---|
|Cygwin|Win32|OCaml for Windows()|i686-w64-mingw32-gcc-4.9.2.exe(Cygwin)|Cygwin console(bash)| make bootstrap-mingw; edit .config ... ? |
|Cygwin|Cygwin|OCaml package of Cygwin| |Cygwin Console(bash)|./configure -PREFIX=/cygdrive/c/Program Files(x86)/OMake; ...? |
|
