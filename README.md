# SENTAP v2.1.0

*Türkçe okumak için [README.tr.md](README.tr.md)*

**SENTAP** is a bilingual (English / Turkish) programming language designed to combine **Python-level readability** with **direct x86-64 machine code execution speed** — now with **zero external toolchain dependencies** and a **built-in native IDE**.

Built with a zero-dependency Rust core, SENTAP v2.1.0 includes a built-in x86-64 machine code encoder plus native **ELF64 (Linux)** and **PE32+ (Windows `.exe`)** binary emitters. Compile `.seap` source files (`.stp` and `.sen` remain supported for backward compatibility) directly into standalone, libc-free executables in under 1 millisecond — no `nasm`, `ld`, `gcc`, `tcc`, `zig`, or `mingw` required. The standalone binary now also embeds **Sentap Studio**, a bilingual IDE that needs no Python, Tkinter, or external editor.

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
2. Double-click the `.exe` to open the native Win32 launcher with a **TR / EN** toggle:
   - **`1. Tutorial`** — guided setup & starter file wizard
   - **`2. IDE`** — built-in **Sentap Studio** Win32 IDE
3. Or run it in a terminal to use the CLI directly.

*(Note: Running and natively compiling `sentap file.seap` with `--build`, `--elf`, or `--exe` requires **zero external tools**. Optional backends `--nasm`, `--c`, and `--winc` automatically fall back to the built-in emitter when external toolchains are missing.)*

## Usage

    sentap --ide [file.seap]              # Built-in IDE (Win32 GUI / ANSI terminal TUI)
    sentap --build examples/hello.seap    # Zero-toolchain native binary (ELF64 / PE32+ .exe)
    sentap --elf examples/hello.seap      # Zero-toolchain static Linux x86-64 ELF64 (./hello)
    sentap --exe examples/hello.seap      # Zero-toolchain Windows x86-64 PE32+ (hello.exe)
    sentap examples/hello.seap            # Built-in interpreter
    sentap --nasm examples/hello.seap     # x86-64 NASM backend (falls back to built-in ELF64)
    sentap --c examples/hello.seap        # Native C backend (./hello)
    sentap --winc examples/hello.seap     # Windows C backend (falls back to built-in PE32+)
    sentap --tutorial                     # Interactive tutorial, live REPL & built-in IDE
    sentap --lang tr examples/merhaba.seap

## Built-in IDE (Sentap Studio)

No Python, Tkinter, or external editor required — the IDE lives inside the standalone `sentap` binary.

- **Windows:** double-click `sentap-windows-x86_64.exe`, choose **`2. IDE`** (or **`1. Tutorial`** for guided setup), then use the toolbar: **`▶ Run`**, **`⚙ Build .exe`**, **`💾 Save .seap`**, **`TR / EN`**, with an editable code pane and a read-only output console.
- **Linux / terminal:** run `sentap --ide [file.seap]`, or press **`I`** in the `sentap --tutorial` menu. The ANSI terminal TUI has a line-numbered editor and a bottom output pane:
  - **`Ctrl+R`** / **`F5`** — Run via the built-in interpreter
  - **`Ctrl+B`** — Compile a standalone native binary via the built-in emitter
  - **`Ctrl+S`** — Save `.seap` file
  - **`Ctrl+L`** — Toggle TR / EN UI
  - **`Esc`** / **`Ctrl+Q`** — Exit IDE back to menu/shell

## Language Basics

    import math
    let base = 2
    let power = 3
    print "2 ^^ 3 = " + str(base ^^ power)
    print "sqrt(16) = " + str(int(math.sqrt(16)))

## License

Free-to-use compiled binaries, documentation, and examples under the [MIT License](LICENSE).
