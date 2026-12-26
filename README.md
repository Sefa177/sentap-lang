# SENTAP

*[Türkçe okumak için README.tr.md](README.tr.md)*

**SENTAP** is a bilingual (Turkish / English) programming language with a zero-dependency Rust compiler, interpreter, C transpiler, and pure x86-64 NASM code generator. Source files use the `.seap` extension (`.stp` and `.sen` remain supported for backward compatibility).

## Features

- **Bilingual syntax**: Turkish and English keywords can be mixed freely (`tanımla` / `let`, `yazdır` / `print`, `eğer ... ise:` / `if ... then:`, `iken` / `while`, `tekrarla ... kez:` / `repeat ... times:`, `her ... içinde ...:` / `for ... in ...:`, `işlev` / `fn`, `döndür` / `return`, `dur` / `break`, `devam et` / `continue`, `dene:` / `try:`, `hata varsa:` / `catch:`, `ve` / `and`, `veya` / `or`, `değil` / `not`).
- **Bilingual CLI & diagnostics**: `--lang tr|en` overrides automatic `LANG` detection.
- **Four backends**:
  - default: tree-walking interpreter
  - `--c`: generates C and compiles a native Linux executable (via `tcc` / `gcc` / `clang`)
  - `--nasm`: generates pure x86-64 NASM assembly and links with `ld` (no C runtime)
  - `--winc`: generates a Windows `.exe` (via `zig cc` or MinGW)
- **Pure Rust core**: `std` only, no crates, fast optimized release build.
- **Bilingual IDE**: `ide/sentap_editor.py` (Tkinter) with TR/EN UI toggle, syntax highlighting, and tooltips.
- **Windows double-click wizard**: Launch `sentap` with no arguments to start a native Win32 GUI wizard (`MessageBoxW` FFI) for language selection, feature overview, and one-click starter file generation.
- **`--tutorial` flag**: Show an interactive bilingual CLI tutorial and REPL on any OS.

## Build

```sh
cargo build --release
sudo install -m 0755 target/release/sentap /usr/local/bin/sentap
```

Release profile: `opt-level = 3`, `lto = true`, `codegen-units = 1`, `strip = true`.

## Usage

```sh
sentap examples/hello.seap
sentap --lang tr examples/merhaba.seap
sentap --c examples/hello.seap
sentap --nasm examples/hello.seap
sentap --winc examples/hello.seap
sentap --help
sentap --tutorial
```

Diagnostic/help language follows `LANG` (Turkish when it starts with `tr`, English otherwise) and can be overridden with `--lang tr|en`.

## Language basics

```seap
import matematik

let x = 2 ^^ 3          # tetration (2^(2^2) = 16)
print x
print "x = " + str(x)

if 0 < x < 100 and x != 10 then:
    print "in range"
elif x == 10:
    print "ten"
else:
    print "out of range"

for i in range(3):
    print i

fn square(n):
    return n * n

print square(7)
```

`ekle matematik` / `import matematik` enables math mode (`^` power, `^^` tetration, `:` division, `.` implicit multiplication). Standard library hooks include `matematik`, `isletim`, `kaydet`, `bağlam`, and `bildirim`; external GUI/data modules are delegated to the compatible Python runtime (`SENTAP_PY`, default `/usr/local/bin/sentap.py`).

## IDE

Run `python3 ide/sentap_editor.py` to open Sentap Studio. Use the **TR / EN** selector to switch menus, tooltips, status bar, and syntax highlighting.

## License

MIT
