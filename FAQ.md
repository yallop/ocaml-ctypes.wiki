* [What's the best way to bind C functions that act on strings?](#strings)
* [How can I access global C variables?](#globals)
* [Who is using ctypes?](#who-using)
* [How can I call variadic functions?](#variadic)
* [How can I call C macros?](#macros)
* [How can I call compiler builtins?](#builtins)
* [What's the build process for code that uses stub generation ?](#stubs-build)
* [Why does stub generation use functors?](#stubs-functors)
* [How can I install ctypes?](#installing)
* [How can I build ctypes with debug support?](#debug-build)
* [How can I deal with null pointers?](#null-pointers)
* [What's the purpose of views?](#views)
* [How can I pass OCaml functions to C?](#passing-ocaml-functions-to-c)
* [What is the lifetime of an OCaml function passed to C?](#function-lifetime)
* [How can I declare an incomplete type?](#incomplete-types)
* [How can I represent structures with bit-field members?](#bit-fields)
* [How does ctypes handle struct layout?](#struct-layout)
* [How can I represent packed structs?](#packed-structs)
* [How can represent structs that use the "struct hack"?](#struct-hack)
* [How can I represent enums?](#enums)
* [How should I install libffi on Mac OS X?](#libffi-install)
* [What's the purpose of the `-Wl,-no-as-needed` flag?](#no-as-needed)
* [How can I attach finalisers to objects created by ctypes?](#finalisers-how)
* [When should I use finalisers?](#finalisers-when)
* [How can I bind to C++ code?](#c-plus-plus)
* [How can I bind to functions that set errno?](#reading-errno)
* [What ctypes documentation is available?](#documentation)
* [Where can I get ctypes support?](#support)
* [When does ctypes copy objects?](#object-copying)
* [Does stub generation support the "noalloc" and "float" flags?](#noalloc-and-float)
* [Does ctypes work on Windows?](#windows)
* [How can I cast between types?](#casts)
* [What do I need to know about the garbage collector?](#garbage-collection)
* [How can I expose OCaml code to C?](#exposing-ocaml-code-to-c)
* [Does ctypes support bigarrays?](#bigarrays)
* [How can I print ctypes values in the toplevel?](#toplevel-support)
* [How can I improve the performance of my Ctypes code?](#improving-performance)


### <a name="strings"/> What's the best way to bind C functions that act on strings?
### <a name="globals"/> How can I access global C variables?
### <a name="who-using"/> Who is using ctypes?
### <a name="variadic"/> How can I call variadic functions?
### <a name="macros"/> How can I call C macros?
### <a name="builtins"/> How can I call compiler builtins?
### <a name="stubs-build"/> What's the build process for code that uses stub generation ?
### <a name="stubs-functors"/> Why does stub generation use functors?
### <a name="installing"/> How can I install ctypes?
### <a name="debug-build"/> How can I build ctypes with debug support?
### <a name="null-pointers"/> How can I deal with null pointers?
### <a name="views"/> What's the purpose of views?
### <a name="passing-ocaml-functions-to-c"/> How can I pass OCaml functions to C?
### <a name="function-lifetime"/> What is the lifetime of an OCaml function passed to C?
### <a name="incomplete-types"/> How can I declare an incomplete type?
### <a name="bit-fields"/> How can I represent structures with bit-field members?
### <a name="struct-layout"/> How does ctypes handle struct layout?
### <a name="packed-structs"/> How can I represent packed structs?
### <a name="struct-hack"/> How can represent structs that use the "struct hack"?
### <a name="enums"/> How can I represent enums?
### <a name="libffi-install"/> How should I install libffi on Mac OS X?
### <a name="no-as-needed"/> What's the purpose of the `-Wl,-no-as-needed` flag?
### <a name="finalisers-how"/> How can I attach finalisers to objects created by ctypes?
### <a name="finalisers-when"/> When should I use finalisers?
### <a name="c-plus-plus"/> How can I bind to C++ code?
### <a name="reading-errno"/> How can I bind to functions that set errno?
### <a name="documentation"/> What ctypes documentation is available?
### <a name="support"/> Where can I get ctypes support?
### <a name="object-copying"/> When does ctypes copy objects?
### <a name="noalloc-and-float"/> Does stub generation support the "noalloc" and "float" flags?
### <a name="windows"/> Does ctypes work on Windows?
### <a name="casts"/> How can I cast between types?
### <a name="garbage-collection"/> What do I need to know about the garbage collector?
### <a name="exposing-ocaml-code-to-c"/> How can I expose OCaml code to C?
### <a name="bigarrays"/> Does ctypes support bigarrays?
### <a name="toplevel-support"/> How can I print ctypes values in the toplevel?
### <a name="improving-performance"/> How can I improve the performance of my Ctypes code?

