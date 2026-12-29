# bindgen

English | [简体中文](README.zh-CN.md)

Pure-Lin C header to Lin FFI binding generator with both a reusable library API and a standalone CLI executable. Generated bindings use `core.ffi` for C ABI types (`CChar`..`CVoid`, `CFunc`, `CStr`), `core.alloc`, and `std.ffi` for C-string helpers (`ToCString`/`StringFromC`/`StringFromBytes`).

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## Installation

```toml
[dependencies]
"lin-community/bindgen" = "0.1.6"
```

## Features

- **Dual Input Frontends**
  - **Built-in C Header Parser** (zero external dependencies): supports `#define` integer/hex/binary/shift/bitwise/cast/string constants, `enum` (named/anonymous/`typedef enum` with explicit/auto-increment/negative/bitwise values), `typedef`, `struct`, `union`, opaque forward declarations, fixed-size array fields (`Array[T, N]`), function prototypes, nested function pointers and multi-level pointers (`?ffi.CFunc[...]`), common qualifiers and API/calling-convention macros (`RLAPI`, `SDL_DECLSPEC`, `SDLCALL`, `ZSTDLIB_API`, `WINAPI`, `__cdecl`, `extern "C"`, etc.), comments, and basic `#ifdef`/`#ifndef`/`#if 0`/`#endif`. Bitfield records are emitted as opaque types instead of wrong layouts, and anonymous nested struct/union members become synthetic `@ReprC` records so union overlap is preserved. `long double` is rejected with an explicit unsupported-type diagnostic instead of being silently mapped.
  - **Clang AST JSON Frontend** (`clang -Xclang -ast-dump=json`): accepts `.json` AST dumps directly (offline, no `clang` needed) or invokes `clang` via `std.process` with `--clang`, including anonymous nested struct/union members (synthesized `@ReprC`/`@Union` records preserving layout) and huge unsigned enum values. Multiple `--input` files may mix `.h` and `.json`; missing local `#include "..."` files are reported as errors. Enum/macro/static-const integer constants that overflow 64-bit ranges are rejected with diagnostics instead of silently wrapping; huge unsigned constants are emitted as `U64` hex values.
- **Cross-ABI Layout Validator (`src/layout.lin`)**: validates generated record layouts across target ABIs to catch struct misalignment early.
- **Dual Output Modes**
  - `--mode static`: generates `@ReprC` structs/unions, constants, type aliases, opaque handles, and `@Extern("c_name")` function declarations.
  - `--mode dynamic`: generates an `Api` `ffi.CFunc[...]` vtable, cross-platform `LoadLibraryA`/`dlopen` dynamic loader with candidate library resolution and environment variable override, and type-safe wrapper methods on `Api`. Variadic C functions cannot be represented by `ffi.CFunc` and are listed in a generated comment instead of being silently omitted; `LoadLibraryFrom` resolves the replacement library before atomically switching the default API table, serializes loader state with a `Channel[Bool]` semaphore, and retains replaced handles until process exit instead of calling `dlclose` immediately (preventing hot-swap use-after-free). Colliding renamed symbols are deterministically suffixed (`FooBar_2`, ...) rather than dropped.
- **Clean Output**: generated `.lin` files pass `lin fmt --check` and `lin check --deny-warnings` directly.

## CLI Usage

Build the CLI binary:

```bash
lin build cmd/bindgen -o bin/bindgen.exe
```

> `cmd/bindgen/lin.toml` is a local-only subcommand manifest; its `path = "../.."` dependency is used for local builds and is not part of the root package's published dependencies.

Generate dynamic bindings for a C header:

```bash
./bin/bindgen.exe \
  --mode dynamic \
  --input path/to/zstd.h \
  --output src/zstd_ffi.lin \
  --lib zstd \
  --env LIN_ZSTD_LIB \
  --allow-prefix ZSTD_ \
  --strip-prefix ZSTD_ \
  --rename pascal
```

Generate static bindings from a Clang AST JSON dump:

```bash
./bin/bindgen.exe \
  --mode static \
  --input ast.json \
  --output src/bindings.lin \
  --lib mylib \
  --rename keep
```

## Library Usage

```lin
import bindgen

var cfg = bindgen.BindgenConfig.Default()
cfg.mode = .Dynamic
cfg.libName = "zstd"
cfg.allowPrefixes = ["ZSTD_"]
cfg.stripPrefixes = ["ZSTD_"]

let code = try bindgen.GenerateFromHeader(headerSource, cfg)
```

## Known Upstream Notes

- **ARM64 macOS 16-Byte `@ReprC` Callback Trampoline ([`linlang-dev/lin#152`](https://github.com/linlang-dev/lin/issues/152))**: On `aarch64-macos`, passing a 16-byte `@ReprC` struct **by value** as a parameter to a `ffi.CFunc.Of(...)` callback trampoline is affected by an open upstream compiler ABI unpacking bug. When generating dynamic bindings (`--mode dynamic`), `bindgen` detects C functions taking callbacks with by-value `@ReprC` struct parameters and emits a `WARNING(lin#152)` annotation in the generated file. Prefer passing structs by pointer (`*T`) in callback signatures or verify ABI behavior on Apple Silicon until upstream `#152` is resolved.

## License

Apache-2.0
