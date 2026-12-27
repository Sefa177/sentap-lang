# SENTAP

*Türkçe okumak için [README.tr.md](README.tr.md)*

**SENTAP** is a bilingual (English / Turkish) programming language designed to combine **Python-level readability** with **pure x86-64 NASM Assembly execution speed**.

Built with a zero-dependency Rust core, SENTAP compiles `.seap` source files (`.stp` and `.sen` remain supported for backward compatibility) directly into standalone, libc-free machine binaries.

## Benchmarks

### 34-Language ENIAC Addition Benchmark (5,000 Additions)
- **01. SENTAP (`--nasm`):** `1.6341 ms` (612x faster)
- **02. Zero:** `1.6362 ms`
- **03. B (BCause):** `1.6705 ms`
- **04. Assembly (NASM):** `1.7002 ms`
- **09. C (`gcc -O2`):** `2.3008 ms`
- **10. Rust (`rustc -O`):** `2.4848 ms`
- **24. Python 3.15:** `28.7814 ms`

### 100,000,000 Loop Benchmark (In-Place Peephole Optimization)
- **Hand-written NASM Assembly:** `239.89 ms`
- **SENTAP (`--nasm`):** `240.41 ms`
- **B (`bcause`):** `549.04 ms`

## Installation

Download the standalone binaries from [Releases](https://github.com/Sefa177/sentap-lang/releases):

### Linux (`x86_64`)
    curl -sL https://github.com/Sefa177/sentap-lang/releases/latest/download/sentap-linux-x86_64 -o sentap
    chmod +x sentap && sudo mv sentap /usr/local/bin/

### Windows (`x86_64`)
1. Download `sentap-windows-x86_64.exe` from [Releases](https://github.com/Sefa177/sentap-lang/releases).
2. Double-click the `.exe` to launch the native Windows setup wizard, or run it in terminal.

*(Note: Running `sentap file.seap` requires zero dependencies. Compiling native executables requires `nasm` + `ld` for `--nasm`, `tcc`/`gcc`/`clang` for `--c`, and `zig` or MinGW for `--winc`.)*

## Usage

    sentap examples/hello.seap            # Built-in interpreter
    sentap --nasm examples/hello.seap     # Pure x86-64 NASM binary (./hello_nasm)
    sentap --c examples/hello.seap        # Native C binary (./hello)
    sentap --winc examples/hello.seap     # Windows binary (hello.exe)
    sentap --tutorial                     # Interactive tutorial & live REPL
    sentap --lang tr examples/merhaba.seap

## Language Basics

    import matematik
    let base = 2
    let power = 3
    print "2 ^^ 3 = " + str(base ^^ power)
    print "sqrt(16) = " + str(matematik.sqrt(16))

## License

Free-to-use compiled binaries, documentation, and examples under the [MIT License](LICENSE).
