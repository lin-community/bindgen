# bindgen

[English](README.md) | 简体中文

纯 Lin 编写的 C 头文件到 Lin FFI 绑定生成器，同时提供可复用库 API 与独立 CLI 可执行文件。生成代码基于 `core.ffi` C ABI 类型（`CChar`..`CVoid`、`CFunc`、`CStr`）、`core.alloc` 与 `std.ffi` C 字符串辅助函数（`ToCString`/`StringFromC`/`StringFromBytes`）。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/bindgen" = "0.1.9"
```

## 特性

- **双输入前端**
  - **内置 C 头文件解析器**（零外部依赖）：支持 `#define` 整数/十六进制/二进制/移位/位运算/强转/字符串常量、`enum`（命名/匿名/`typedef enum`，含显式/自增/负数/位运算值）、`typedef`、`struct`、`union`、不透明前置声明、定长数组字段（`Array[T, N]`）、函数原型、嵌套函数指针与多级指针、常见修饰符与调用约定宏（`RLAPI`、`SDL_DECLSPEC`、`SDLCALL`、`ZSTDLIB_API`、`WINAPI`、`__cdecl`、`extern "C"` 等）、注释以及基础 `#ifdef`/`#ifndef`/`#if 0`/`#endif`。含位域的记录类型输出为不透明类型以避免布局错误；匿名嵌套 `struct`/`union` 成员会合成为 `@ReprC` 记录以保留内存布局重叠；`long double` 会明确报错而非静默映射。
  - **Clang AST JSON 前端**（`clang -Xclang -ast-dump=json`）：可直接读取离线 `.json` 转储文件（无需安装 `clang`），也可通过 `--clang` 调用 `std.process` 执行 `clang`；支持匿名嵌套 `struct`/`union` 成员与大无符号枚举值。支持在多个 `--input` 参数中混用 `.h` 和 `.json`，缺失的本地 `#include "..."` 文件会直接报错；溢出 64 位范围的整型常量会被诊断拒绝，超大无符号常量输出为 `U64` 十六进制字面量。
- **跨 ABI 布局校验（`src/layout.lin`）**：校验生成记录类型的跨平台 ABI 布局一致性，降低 FFI 结构体错位风险。
- **双输出模式**
  - `--mode static`：生成 `@ReprC` 结构体/联合体、常量、类型别名、不透明句柄及 `@Extern("c_name")` 函数声明。
  - `--mode dynamic`：生成 `Api` `ffi.CFunc[...]` 函数表、跨平台 `LoadLibraryA`/`dlopen` 动态加载器（支持候选库列表与环境变量覆盖）及类型安全包装方法。无法以 `ffi.CFunc` 表示的 C 可变参函数会在注释中列出而非静默丢弃；`LoadLibraryFrom` 在解析替换库成功后原子切换默认 API 表，通过 `Channel[Bool]` 信号量串行化加载状态并保留旧句柄至进程退出，避免热切换 UAF；重命名冲突符号按 `FooBar_2` 等确定性规则加后缀。
- **开箱即用**：生成的 `.lin` 文件直接通过 `lin fmt --check` 与 `lin check --deny-warnings`（含 `>=120` 列签名换行规范）。

## CLI 用法

构建 CLI 可执行文件：

```bash
lin build cmd/bindgen -o bin/bindgen.exe
```

> `cmd/bindgen/lin.toml` 为仅限本地构建的子命令清单，其 `path = "../.."` 依赖不属于根包发布依赖。

为 C 头文件生成动态绑定：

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

从 Clang AST JSON 转储生成静态绑定：

```bash
./bin/bindgen.exe \
  --mode static \
  --input ast.json \
  --output src/bindings.lin \
  --lib mylib \
  --rename keep
```

## 库用法

```lin
import bindgen

var cfg = bindgen.BindgenConfig.Default()
cfg.mode = .Dynamic
cfg.libName = "zstd"
cfg.allowPrefixes = ["ZSTD_"]
cfg.stripPrefixes = ["ZSTD_"]

let code = try bindgen.GenerateFromHeader(headerSource, cfg)
```

## 已知上游限制说明

- **ARM64 macOS 16 字节 `@ReprC` 回调 Trampoline（[`linlang-dev/lin#152`](https://github.com/linlang-dev/lin/issues/152)）**：在 `aarch64-macos` 目标上，通过 `ffi.CFunc.Of(...)` 将 16 字节 `@ReprC` 结构体**按值传递**给 C 回调 trampoline 存在已知开放上游 ABI 解包缺陷。生成动态绑定（`--mode dynamic`）时，`bindgen` 会自动识别接受按值结构体回调参数的 C 函数，并在生成代码中标注 `WARNING(lin#152)` 提示。在上游 `#152` 修复前，建议回调签名优先使用指针参数（`*T`）或在 Apple Silicon 上做实测验证。

## 许可证

Apache-2.0
