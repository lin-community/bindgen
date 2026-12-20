# bindgen

Pure-Lin C header to `std.ffi` binding generator with both a reusable library API and a standalone CLI executable.

## Features

- **Dual Input Frontends**
  - **Built-in C Header Parser** (zero external dependencies): supports `#define` integer/hex/binary/shift/bitwise/cast/string constants, `enum` (named/anonymous/`typedef enum` with explicit/auto-increment/negative/bitwise values), `typedef`, `struct`, `union`, opaque forward declarations, fixed-size array fields (`Array[T, N]`), function prototypes, function pointers (`?ffi.CFunc[...]`), common qualifiers and API/calling-convention macros (`RLAPI`, `SDL_DECLSPEC`, `SDLCALL`, `ZSTDLIB_API`, `WINAPI`, `__cdecl`, `extern "C"`, etc.), comments, and basic `#ifdef`/`#ifndef`/`#if 0`/`#endif`.
  - **Clang AST JSON Frontend** (`clang -Xclang -ast-dump=json`): accepts `.json` AST dumps directly (offline, no `clang` needed) or invokes `clang` via `std.process` with `--clang`.
- **Dual Output Modes**
  - `--mode static`: generates `@ReprC` structs/unions, constants, type aliases, opaque handles, and `@Extern("c_name")` function declarations.
  - `--mode dynamic`: generates an `Api` `ffi.CFunc[...]` vtable, cross-platform `LoadLibraryA`/`dlopen` dynamic loader with candidate library resolution and environment variable override, and type-safe wrapper methods on `Api`.
- **Clean Output**: generated `.lin` files pass `lin fmt --check` and `lin check --deny-warnings` directly.

## CLI Usage

Build the CLI binary:

```bash
lin build cmd/bindgen -o bin/bindgen.exe
```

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

## License

Apache-2.0
