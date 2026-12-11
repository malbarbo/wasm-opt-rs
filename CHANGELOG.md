## 0.132.0

- Updated Binaryen to [version 132](https://github.com/WebAssembly/binaryen/blob/main/CHANGELOG.md#v132),
  from version 116.
- **Building now requires a C++20 compiler**, as required by Binaryen.
- New wasm features: `stack-switching`, `shared-everything`, `fp16`,
  `bulk-memory-opt`, `call-indirect-overlong`, `custom-descriptors`,
  `acquire-release-atomics`, `custom-page-sizes`, `multibyte`,
  `wide-arithmetic`, `compact-imports` and `relaxed-atomics`.
- `Feature::MultiMemory` is now spelled `multimemory` (was `multi-memory`),
  following Binaryen.
- Added the passes registered by Binaryen 132, and removed the passes it no
  longer registers: `generate-stack-ir`, `optimize-stack-ir`, `print-stack-ir`,
  `legalize-js-interface-minimally`, `jspi`, `mod-asyncify-never-unwind` and
  `mod-asyncify-always-and-only-unwind`.

  StackIR is no longer produced by passes; it is generated while writing the
  module, controlled by the new `PassOptions::allow_stack_ir` option
  (`--no-stack-ir` on the command line), and enabled by default at optimize
  level 2 or shrink level 1, as in the `wasm-opt` command line tool.
- Added `InliningOptions::max_combined_binary_size`
  (`--inline-max-combined-binary-size`).
- Added `ReaderOptions::preserve_type_order` (`--preserve-type-order`).
  As `wasm-opt` does, the type order of the input module is now discarded
  unless this is set.
- A pass argument named after a pass, e.g. `--pass-arg extract-function@NAME`,
  is now attached to that pass instance, as Binaryen requires.
- Added `CtorEvalOptions`, an API for Binaryen's `wasm-ctor-eval` tool, which
  executes exported functions at compile time and applies their effects to the
  module. It supports the same options as the command line tool, which is not
  itself installed by this crate.
- `CtorEvalOptions::run` returns a `CtorEvalOutcome`, which says where
  evaluation stopped: at a ctor it names, or before evaluating anything with no
  ctor to blame -- because the module could not be instantiated, say -- or not
  at all. The command line tool says this only on stdout, and without it a
  caller that sets the failing ctor aside and runs again cannot tell a ctor
  that failed from a start function that did.
- `CtorEvalOptions::run` can be called from several threads at once. Binaryen's
  tool keeps one evaluation's state in statics, which is safe in a process that
  evaluates one module, and those are now per thread: before, one call could
  read another's step limit, or the ctor it had stopped at.
- Fixed an abort when optimizing any module containing an exception. The C++ is
  now built with `-fno-rtti` and `-fno-omit-frame-pointer`, which is how
  Binaryen's own CMake builds it: at `-O3` with RTTI, gcc 14 leaves the
  `NonconstantException` that `Precompute` raises and catches with no handler,
  and the process aborts.
- The `binaryen` submodule is `malbarbo/binaryen`, branch `v132-patches`:
  version 132 and the changes below that are not upstream, a commit each.
- Optimizing takes less memory. What a function's default passes drop is
  freed when they end rather than with the module, a `Type` is 32 bits on a
  64-bit host, the IR's nodes are smaller, and StackIR is made one function at
  a time as the module is written. The written module is the same.
- A module whose code annotations are all functions' own, at offset 0, is
  read and written without a location for each expression. Any code
  annotation section made the reader note every expression's location and
  the writer track it, and kept the freeing above from applying: reading and
  writing again a module of 493 018 functions with 84 235 bytes of function
  hints took 104.7 s and 12.3 GB, against 31.4 s and 6.1 GB without them. The
  written module is the same.
- `stack-check` gives the call to its handler the handler's type, and takes a
  handler imported from any module.
- Ctor evaluation no longer gives up on a module whose memory cannot be
  flattened. Binaryen refuses to flatten a module with a passive data segment,
  or one where an expression names a segment -- `array.new_data`, which is how
  a GC language materialises a constant array -- so for those it used to
  evaluate nothing at all. Now only a ctor that *writes* linear memory fails,
  and the rest are evaluated. A module holding a `data.drop` is still refused:
  that effect never reaches the external interface, so it cannot be caught one
  ctor at a time.
- Added `MergeOptions`, an API for Binaryen's `wasm-merge` tool, which merges
  modules into the first, fusing each import that names another input's
  export to it. `MergeOptions::exports` says what the merged module exports,
  which the tool cannot be told: an export one input had only for another to
  import is removed, and what only it kept. Merges can run on several threads
  at once; the tool's state is per thread.
- Added `CtorEvalOptions::max_steps`, which bounds the instructions an
  evaluation may execute. Binaryen's evaluator cannot time out, so without this
  a ctor that does not terminate does not either. Running over it fails that
  ctor, the way reading an import does.
- Ctor evaluation no longer slows down with every ctor it evaluates. Each
  application of the evaluated state to the module serialized the whole GC
  heap into new globals and left the previous ones in place until the end, so
  every application scanned all the ones before it: the ctors of one call cost
  the square of their number. Now the globals the previous application made
  and nothing reads are dropped as it is put back. The written module is the
  same. On a module whose start function builds 87 000 objects, 284 ctors take
  nine minutes where the first 56 used to take 20.
- Added `CtorEvalOptions::keep_going`, which passes over a ctor that cannot be
  evaluated and goes on with the next, where the tool stops; the outcome names
  the ones passed over, as `CtorEvalOutcome::Skipped`. Each is left in the
  module as it would be had evaluation stopped there. It also applies the
  evaluated state to the module once for all the ctors between two failures
  rather than once per ctor, which is most of the time and memory a call takes
  when the start function builds a large heap: on one that builds 87 000
  objects, 284 ctors take 11 s and 6 GB where they took nine minutes and
  31 GB, and with 12 failing ctors among them one call takes 27 s.
- Ctor evaluation writes a module V8 can compile when the heap holds an array
  of more than 10 000 values. It wrote every array as an `array.new_fixed`,
  and V8 refuses one longer than that. Now such an array, if mutable, is made
  empty in its global and the start function copies its values in from a
  passive segment: a data segment for numbers, an element segment for
  references.
- An array of numbers that takes fewer bytes as data than as one constant per
  value, a string's bytes, is filled in the start function the same way,
  however short. V8 decodes a constant expression one instruction at a time as
  it compiles: on a module whose heap held 884 013 such bytes, its globals
  shrank from 4.4 MB to 2.3 MB and compiling it takes 17 % fewer instructions.
- Fixed a start function that writes a memory which cannot be flattened: its
  stores were kept in the evaluator's image of memory, the start function was
  removed as evaluated, and the image was not written back, so what it wrote
  was lost. Such a store is refused now, which fails the instantiation, and
  nothing is evaluated, as with a start function that calls an import.
- A memory that cannot be flattened is written back now, so a ctor or a start
  function that stores into it is evaluated rather than refused. What changed
  since the active segments seeded it becomes active segments of its own,
  after every other, and the module's segments are left alone; a module of
  several memories is written back the same way, each memory on its own. A GC
  program merged with a C module, whose `_initialize` always stores, was
  evaluated not at all, and now is entirely.
- A `data.drop` or an `elem.drop` that evaluation runs empties the passive
  segment it drops, as the drop does; before, the segment was written back
  whole. A module whose memory cannot be flattened is no longer refused for
  holding a `data.drop`, so one this tool evaluated, whose start function
  drops each fill's segment, can be evaluated again.
- Fixed a ctor evaluated in part whose locals held an object: the global it was
  written to was dropped as soon as it was made, and the module could not be
  written.
- `merge-blocks` merges every child block of a block in one pass over it,
  rather than one child per pass with the whole list copied into the arena
  each time. A function of thousands of statements whose operands Binaryen
  reads as blocks -- a stack value consumed after a local set -- took
  gigabytes: 29 GB on one module, which `wasm-ctor-eval` runs the pass over
  after evaluating; now 6.4 GB, and the same module out.
- The arrays of numbers `wasm-ctor-eval` fills from the start function now
  share one passive data segment, each `array.init_data` reading at its own
  offset, with one `data.drop` at the end. Each fill had a segment of its own,
  and a module with 116 440 of them was refused by V8, which accepts at most
  100 000; that module now has 13 segments and is 689 KB smaller. Fills of
  references keep an element segment each.

## 0.116.1

- [Fixed build on wasm32-wasmi](https://github.com/brson/wasm-opt-rs/pull/165).

## 0.116.0

- The "dwarf" feature is enabled by default.
  This feature activates DWARF-related passes in Binaryen.
  It builds C++ code from the LLVM project.
  Disable it to avoid linkage errors with LLVM.
- [Binaryen changelog for 116](https://github.com/WebAssembly/binaryen/blob/main/CHANGELOG.md#v116).
- [Binaryen changelog for 115](https://github.com/WebAssembly/binaryen/blob/main/CHANGELOG.md#v115).

## 0.114.2

- Added the "dwarf" cargo feature, disabled by default.
- [Fixed link-time regression in 0.114.1](https://github.com/brson/wasm-opt-rs/issues/154)

  0.114.1 added missing DWARF passes. Unfortunately these passes, taken from
  LLVM code, cause duplicate symbol linker errors when linked into a program
  that links to LLVM. For now we have put the compilation of these passes under
  the "dwarf" flag and made them non-default. In a future release "dwarf" will
  be a default feature. Version 0.114.1 has been yanked.

## 0.114.1

- [Compiled missing DWARF passes](https://github.com/brson/wasm-opt-rs/pull/151).

## 0.114.0

- Upgraded to Binaryen 114.

## 0.113.0

- Upgraded to Binaryen 113.

## 0.112.0

- Upgraded to Binaryen 112.
- [Fixed the displayed version number in `wasm-opt` bin](https://github.com/brson/wasm-opt-rs/pull/133)

## 0.111.0

- Upgraded to Binaryen 111.
- [Fixed bugs in feature selection via the API](https://github.com/brson/wasm-opt-rs/issues/123).
- Binaryen now enables the `SignExt` and `MutableGlobals` features by default,
  which are also enabled in the LLVM backend.
  In the future Binaryen will align its default feature selection with the LLVM backend.
  To get the same feature selection as Binaryen 110, call

  ```rust
      opts.mvp_features_only()
  ```
- The `TypedFunctionReferences` feature has been removed. The CLI still accepts
  `--enable-typed-function-references` and `--disabled-type-function-references`
  as no-ops. The `integration` module does not accept these command line arguments.

## 0.110.2

- [Backported Binaryen patch to remove empty memories sections from output](https://github.com/brson/wasm-opt-rs/pull/111).

## 0.110.1

- [Removed Binaryen test suite from published source](https://github.com/brson/wasm-opt-rs/issues/98).
- [Removed duplicate Binaryen source from `wasm-opt-cxx-sys`](https://github.com/brson/wasm-opt-rs/pull/90).
- [Fixed exception handling in bin](https://github.com/brson/wasm-opt-rs/issues/89).

## 0.110.0

- Initial release
