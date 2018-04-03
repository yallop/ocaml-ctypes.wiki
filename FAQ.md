### Building and installing ctypes
* [How can I install ctypes?](#installing)
* [How should I install libffi on Mac OS X?](#libffi-install)
* [How can I build ctypes with debug support?](#debug-build)
* [Does ctypes work on Windows?](#windows)

### Using ctypes
* [How can I print ctypes values in the toplevel?](#toplevel-support)
* [What's the build process for code that uses stub generation ?](#stubs-build)
* [Why does stub generation use functors?](#stubs-functors)
* [Does stub generation support the "noalloc" and "float" flags?](#noalloc-and-float)
* [What's the purpose of the `-Wl,-no-as-needed` flag?](#no-as-needed)

### Support and documentation
* [What ctypes documentation is available?](#documentation)
* [Where can I get support for ctypes?](#support)
* [Who is using ctypes?](#who-using)

### Questions about C types

#### Pointers, strings and arrays
* [What's the best way to bind C functions that act on strings?](#strings)
* [How can I deal with null pointers?](#null-pointers)
* [Does ctypes support bigarrays?](#bigarrays)

#### Calling functions
* [How can I call variadic functions?](#variadic)
* [How can I call C macros?](#macros)
* [How can I call compiler builtins?](#builtins)
* [How can I bind to functions that set errno?](#reading-errno)

#### Function pointers
* [How can I pass OCaml functions to C?](#passing-ocaml-functions-to-c)
* [What is the lifetime of an OCaml function passed to C?](#function-lifetime)

#### Structs and unions
* [How can I declare an incomplete type?](#incomplete-types)
* [How can I define a type that refers to itself?](#cyclic-definitions)
* [How can I represent structures with bit-field members?](#bit-fields)
* [How does ctypes handle struct layout?](#struct-layout)
* [How can I represent packed structs?](#packed-structs)
* [How can represent structs that use the "struct hack"?](#struct-hack)

#### Enums
* [How can I represent enums?](#enums)

### Memory management
* [How can I attach finalisers to objects created by ctypes?](#finalisers-how)
* [When should I use finalisers?](#finalisers-when)
* [What do I need to know about the garbage collector?](#garbage-collection)
* [When does ctypes copy objects?](#object-copying)

### Miscellaneous questions
* [What's the purpose of views?](#views)
* [How can I cast between types?](#casts)
* [How can I access global C variables?](#globals)
* [How can I bind to C++ code?](#c-plus-plus)
* [How can I expose OCaml code to C?](#exposing-ocaml-code-to-c)
* [How can I improve the performance of my ctypes code?](#improving-performance)

***

## Building and installing ctypes
#### <a name="installing"/> How can I install ctypes?

The easiest way to install ctypes is to use [the OPAM package manager](http://opam.ocaml.org/). You should first ensure that [libffi](https://sourceware.org/libffi/) is installed using your operating system's package manager. You'll also need some distribution-specific packages, see [below](#distribution-specific-dep). Then type

```bash
opam install ctypes
```

If you'd prefer not to use OPAM then you can obtain the source for ctypes from the [releases page](https://github.com/ocamllabs/ocaml-ctypes/releases).  In order to build the source you'll need libffi, [findlib](http://projects.camlcity.org/projects/findlib.html) and a basic Unix-like environment with GNU Make.  In order to run the tests you'll also need [OUnit](http://ounit.forge.ocamlcore.org/).

##### <a name="distribution-specific-dep"/> Debian and derivatives - Ubuntu, Mint, etc.

You'll need [pkg-config](https://packages.debian.org/sid/pkg-config).

##### Fedora 

You'll need [redhat-rpm-config](https://apps.fedoraproject.org/packages/redhat-rpm-config).

#### <a name="libffi-install"/> How should I install libffi on Mac OS X?

The default version of libffi on Mac OS X 10.8 is too old.   Use [Homebrew](http://brew.sh/) to install a later version.

#### <a name="debug-build"/> How can I build ctypes with debug support?

Build one of the [release packages](https://github.com/ocamllabs/ocaml-ctypes/releases) or the [trunk](https://github.com/ocamllabs/ocaml-ctypes/) from source using the following command:

```
make DEBUG=true
```

#### <a name="windows"/> Does ctypes work on Windows?

Ctypes is written in OCaml and standard C, and is intended to work on all common platforms, including Windows.  If you run into problems using ctypes on Windows, please give details on the [issue tracker](https://github.com/ocamllabs/ocaml-ctypes/issues/44).

## Using ctypes
#### <a name="toplevel-support"/> How can I print ctypes values in the toplevel?

Use the `ctypes.top` package.  Loading the package installs printers for various ctypes values.  You can load the package using Findlib's `#require` directive:

```ocaml
# #use "topfind";;
- : unit = ()
Findlib has been successfully loaded. Additional directives:
  #require "package";;      to load a package
  #list;;                   to list the available packages
  #camlp4o;;                to load camlp4 (standard syntax)
  #camlp4r;;                to load camlp4 (revised syntax)
  #predicates "p,q,...";;   to set these predicates
  Topfind.reset();;         to force that packages will be reloaded
  #thread;;                 to enable threads

- : unit = ()
# #require "ctypes.top";;
$HOME/.opam/4.01.0/lib/ocaml/unix.cma: loaded
$HOME/.opam/4.01.0/lib/ocaml/bigarray.cma: loaded
$HOME/.opam/4.01.0/lib/ocaml/str.cma: loaded
$HOME/.opam/4.01.0/lib/ctypes: added to search path
$HOME/.opam/4.01.0/lib/ctypes/ctypes.cma: loaded
$HOME/.opam/4.01.0/lib/ctypes/ctypes-top.cma: loaded
# open Ctypes;;
```

Once the package is loaded, the results of expressions that evaluate to C type descriptions are printed using C declaration syntax.  For example, the type "array of 10 floats" is printed as `float[10]`:

```ocaml
# array 10 float;;
- : float carray typ = float[10]
```

and the type "function accepting two ints and returning a pointer to an array of 10 chars" is printed as follows:

```ocaml
# int @-> int @-> returning (ptr (array 10 char));;
- : (int -> int -> char carray ptr) fn = char(*(int, int))[10]
```

C values are also printed out, in a form similar to C's initializer syntax.  Here's how ctypes prints an array of three floats:

```ocaml
# CArray.of_list float [1.0; 2.0; 3.0];;
- : float carray = { 1, 2, 3 }
```


#### <a name="stubs-build"/> What's the build process for code that uses stub generation ?

There are examples in the [async_ssl][async_ssl] (using jbuilder) and [lz4][ocaml-lz4] (using ocamlbuild) packages.

[async_ssl]: https://github.com/janestreet/async_ssl/blob/master/stubgen/jbuild
[ocaml-lz4]: https://github.com/whitequark/ocaml-lz4/blob/master/myocamlbuild.ml

#### <a name="stubs-functors"/> Why does stub generation use functors?
#### <a name="noalloc-and-float"/> Does stub generation support the "noalloc" and "float" flags?
#### <a name="no-as-needed"/> What's the purpose of the `-Wl,-no-as-needed` flag?


## Support and documentation
#### <a name="documentation"/> What ctypes documentation is available?

* There is a [tutorial on the wiki](https://github.com/ocamllabs/ocaml-ctypes/wiki/ctypes-tutorial)
* [Real World OCaml Chapter 19](https://realworldocaml.org/v1/en/html/foreign-function-interface.html) has a more extensive tutorial.
* The [API documentation](http://ocamllabs.github.io/ocaml-ctypes/) describes each ctypes type and function. 
* If you want to understand a particular feature the [unit tests](https://github.com/ocamllabs/ocaml-ctypes/tree/master/tests) are often a useful starting point.
* The [examples in the distribution](https://github.com/ocamllabs/ocaml-ctypes/tree/master/examples) show how to write larger-scale bindings to C code.
* A number of real-world examples of ctypes bindings are available: see [Who is using ctypes?](#who-using)

#### <a name="support"/> Where can I get support for ctypes?

There's a mailing list hosted on [lists.ocaml.org](http://lists.ocaml.org) and mirrored on [gmane](http://gmane.org/):

* [http://lists.ocaml.org/listinfo/ctypes](http://lists.ocaml.org/listinfo/ctypes)
* [http://news.gmane.org/gmane.comp.lang.ocaml.ctypes](http://news.gmane.org/gmane.comp.lang.ocaml.ctypes)

If you find a bug, or would like to propose or contribute a new feature, please visit the [GitHub issue tracker](https://github.com/ocamllabs/ocaml-ctypes/issues)

#### <a name="who-using"/> Who is using ctypes?

The [ctypes OPAM page](http://opam.ocaml.org/packages/ctypes/ctypes.0.2.3/) lists a number of packages that use ctypes.

## Questions about C types

### Pointers, strings and arrays
#### <a name="strings"/> What's the best way to bind C functions that act on strings?

There are a number of options available; which one is best depends on your situation.  Let's consider the standard C `puts` function as an example.

1. The easiest approach is to use the [`string`](http://ocamllabs.github.io/ocaml-ctypes/Ctypes.html#VALstring) type descriptor, which converts between OCaml strings and `char *`:

  ```ocaml
  let puts = foreign "puts"
     (string @-> returning int)
  ```

  In order to avoid [problems with the garbage collector](#garbage-collection), `string` copies OCaml strings into immovable storage when passing them to C.  The copying means that it's unlikely that you'll run into unexpected interactions with the GC, but makes `string` unsuitable for binding to C functions that write into the string, or for cases where performance is critical.

When the memory is owned by C code -- for example, when a C function passes a struct to OCaml with fields already initialized -- then using the `string` view works well: reading a string field creates an OCaml copy, which persists as long as needed.

However, when things are the other way round -- i.e. when you're creating or initializing the struct in OCaml before passing it to C -- then the string view isn't a good choice, because there's no way to manage the lifetime of the C copy of the OCaml string that's written to the struct field.

2. A second alternative is to use [Bigarrays](#bigarrays):

  ```ocaml
  let puts_ = foreign "puts"
     (ptr char @-> returning int)
  let puts arr = puts_ (bigarray_start array1 arr)
  ```

  Bigarray values are stored outside the OCaml heap, so there's no possibility of the garbage collector unexpectedly moving the memory around.  There isn't any support in the standard library for converting between strings and bigarrays.  However, [Core's bigstring module](https://ocaml.janestreet.com/ocaml-core/latest/doc/core/Bigstring.html) has conversion functions that may make interoperability easier.

3. A third alternative is to use [CArray](http://ocamllabs.github.io/ocaml-ctypes/Ctypes.CArray.html):

  ```ocaml
  let puts_ = foreign "puts"
     (ptr char @-> returning int)
  let puts arr = puts_ (CArray.start arr)
  ```

  As with bigarrays, `CArray` values are stored outside the OCaml heap.  For code that deals strings, or other arrays of primitive types, `CArray` offers few advantages over bigarrays; its real benefits are seen in more complex situations involving arrays of structs, pointers, or other non-arithmetic types.

4. The final alternative is to use [`ocaml_string`](http://ocamllabs.github.io/ocaml-ctypes/Ctypes.html#VALocaml_string):

  ```ocaml
  let puts = foreign "puts"
     (ocaml_string @-> returning int)
  ```

  The `ocaml_string` descriptor acts very much like `string`, except that no copying takes place; instead, `ocaml_string` passes a pointer into the OCaml heap directly to C.  This behaviour is more appropriate for binding C functions that write into the string, but there are a number of caveats.  If the garbage collector runs between the time that you pass the pointer to C and the time that C accesses the memory then the accesses may be invalid.  More concretely, you must be confident that the C code doesn't capture the passed pointer to be accessed later and that no OCaml code can run during the C call.  More concretely, `ocaml_string` is unsuitable for binding to functions that [call back into OCaml](#passing-ocaml-functions-to-c), or that [release the runtime lock](http://caml.inria.fr/pub/docs/manual-ocaml-400/manual033.html#htoc293).  The introduction of [multicore](http://www.cl.cam.ac.uk/~sd601/multicore.md) is likely to introduce further subtleties.

#### <a name="null-pointers"/> How can I deal with null pointers?
#### <a name="bigarrays"/> Does ctypes support bigarrays?

### Calling functions
#### <a name="variadic"/> How can I call variadic functions?
#### <a name="macros"/> How can I call C macros?
#### <a name="builtins"/> How can I call compiler builtins?
#### <a name="reading-errno"/> How can I bind to functions that set errno?

### Function pointers
#### <a name="passing-ocaml-functions-to-c"/> How can I pass OCaml functions to C?

The [`funptr`](http://ocamllabs.github.io/ocaml-ctypes/Foreign.html#VALfunptr) constructor describes a value that appears as a function in OCaml and a function pointer in C.  For example, consider the `qsort` sorting function from the C standard library.  The fourth argument to `qsort` is a function pointer denoting the comparison function to use in the sort:


```C
void qsort(void *base, size_t nmemb, size_t size,
           int (*compar)(const void *, const void *));
```

You can describe `qsort` with ctypes as follows: 

```ocaml
let qsort = foreign "qsort"
      (ptr void @-> size_t @-> size_t @->
       funptr (ptr void @-> ptr void @-> returning int) @->
       returning void)
```

As the inferred type indicates, the fourth argument on the OCaml side is a regular OCaml function:

```ocaml
val qsort : unit ptr -> Unsigned.size_t -> Unsigned.size_t ->
           (unit ptr -> unit ptr -> int) ->
           unit
```

The tutorials [on the wiki](tutorial) and in [Real World OCaml](https://realworldocaml.org/v1/en/html/foreign-function-interface.html#passing-functions-to-c) give further details.  There are also complete examples in the [test-cstdlib](https://github.com/ocamllabs/ocaml-ctypes/tree/master/tests/test-cstdlib) and [test-higher_order](https://github.com/ocamllabs/ocaml-ctypes/tree/master/tests/test-higher_order) directories and in [the FTS binding](https://github.com/ocamllabs/ocaml-ctypes/blob/master/examples/fts/foreign/fts.ml) (see `fts_compar`) in the distribution.

#### <a name="function-lifetime"/> What is the lifetime of an OCaml function passed to C?


### Structs and unions
#### <a name="incomplete-types"/> How can I declare an incomplete type?

Incomplete types are the closest thing C has to abstract types.  The following declaration declares an incomplete type `struct foo`:

```C
struct foo;
```

If this is the only declaration in scope for `struct foo` then the C compiler will reject code that attempts to make use of the representation.  For example, without a full declaration in scope there's no way to access members, depend on the size (whether directly as with `sizeof`, or indirectly as with pointer arithmetic), or allocate objects of type `struct foo` "on the stack".

The ctypes equivalent of the incomplete declaration above is a call to [`structure`](http://ocamllabs.github.io/ocaml-ctypes/Ctypes.html#VALstructure) without a corresponding call to [`seal`](http://ocamllabs.github.io/ocaml-ctypes/Ctypes.html#VALseal):

```ocaml
let foo = structure "foo"
```

As in C, you won't be able to access members or compute the size of an incomplete type such as `foo`.

See also [How can I define a type that refers to itself?](#cyclic-definitions)

#### <a name="cyclic-definitions"/> How can I define a type that refers to itself?

This works much the same as in C.  Here's a typical C definition of a type which refers to itself:

```C
struct node {
  struct node *next;
  int payload;
};
```

Breaking this down a little, the first line declares an incomplete type `struct node`, which is in scope for the rest of the definition (and subsequently).  The closing right brace `}` completes the type.  Here's an equivalent ctypes definition:

```C
let node : [`node] structure typ = structure "node"
let next = field node "next" (ptr node)
let payload = field node "payload" int
let () = seal node
```

The first line calls [`structure`](http://ocamllabs.github.io/ocaml-ctypes/Ctypes.html#VALstructure) to create an incomplete type and binds it to `node`, which is in scope for the rest of the definition (and subsequently).  The closing call to [`seal`](http://ocamllabs.github.io/ocaml-ctypes/Ctypes.html#VALseal) completes the type.

See also [How can I declare an incomplete type?](#incomplete-types).

#### <a name="bit-fields"/> How can I represent structures with bit-field members?
#### <a name="struct-layout"/> How does ctypes handle struct layout?
#### <a name="packed-structs"/> How can I represent packed structs?
#### <a name="struct-hack"/> How can represent structs that use the "struct hack"?

### Enums
#### <a name="enums"/> How can I represent enums?

## Memory management
#### <a name="finalisers-how"/> How can I attach finalisers to objects created by ctypes?
#### <a name="finalisers-when"/> When should I use finalisers?
#### <a name="garbage-collection"/> What do I need to know about the garbage collector?
#### <a name="object-copying"/> When does ctypes copy objects?

## Miscellaneous questions
#### <a name="views"/> What's the purpose of views?
#### <a name="casts"/> How can I cast between types?
#### <a name="globals"/> How can I access global C variables?
#### <a name="c-plus-plus"/> How can I bind to C++ code?

The easiest approach is to provide a C-compatible interface by using [extern "C"](http://c-faq.com/misc/mixlang.html) declarations in your C++ code.  If you're not able to modify the C++ code you may be able to perform [name mangling by hand](http://lists.xenproject.org/archives/html/mirageos-devel/2014-05/msg00062.html).  There is an [issue open](https://github.com/ocamllabs/ocaml-ctypes/issues/32) proposing adding support for binding C++ libraries to ctypes.

#### <a name="exposing-ocaml-code-to-c"/> How can I expose OCaml code to C?
#### <a name="improving-performance"/> How can I improve the performance of my ctypes code?






















