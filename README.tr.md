# SENTAP

*[Read in English: README.md](README.md)*

**SENTAP**, sıfır bağımlılıklı Rust derleyicisi, yorumlayıcısı, C çeviricisi ve saf x86-64 NASM makine kodu üreteci ile çift dilli (Türkçe / İngilizce) bir programlama dilidir. Kaynak dosyalar `.seap` uzantısını kullanır (`.stp` ve `.sen` geriye dönük uyumluluk için desteklenir).

## Özellikler

- **Çift dilli sözdizimi**: Türkçe ve İngilizce anahtar kelimeler serbestçe karıştırılabilir (`tanımla` / `let`, `yazdır` / `print`, `eğer ... ise:` / `if ... then:`, `iken` / `while`, `tekrarla ... kez:` / `repeat ... times:`, `her ... içinde ...:` / `for ... in ...:`, `işlev` / `fn`, `döndür` / `return`, `dur` / `break`, `devam et` / `continue`, `dene:` / `try:`, `hata varsa:` / `catch:`, `ve` / `and`, `veya` / `or`, `değil` / `not`).
- **Çift dilli komut satırı ve hata mesajları**: `--lang tr|en` ile `LANG` otomatik algılaması geçersiz kılınabilir.
- **Dört arka uç**:
  - varsayılan: ağaç yürüyüşlü yorumlayıcı
  - `--c`: C kodu üretir ve Linux native ikilisi derler (`tcc` / `gcc` / `clang`)
  - `--nasm`: saf x86-64 Linux NASM assembly üretir ve `ld` ile bağlar (C çalışma zamanı yok)
  - `--winc`: Windows `.exe` üretir (`zig cc` veya MinGW)
- **Saf Rust çekirdek**: yalnızca `std`, harici crate yok, optimize edilmiş hızlı derleme.
- **Çift dilli IDE**: `ide/sentap_editor.py` (Tkinter); TR/EN arayüz, sözdizimi renklendirme ve ipuçları.
- **Windows tık tık sihirbazı**: `sentap`ı hiç argümanmadan çalıştırarak native Win32 GUI sihirbazı (`MessageBoxW` FFI) ile dil seçimi, özellik genel bakış ve tek tık starter dosyası oluşturma başlatın.
- **`--tutorial` bayrağı**: Her OS üzerinde interaktif iki dilli CLI eğitim ve REPL gösterin.

## Derleme

```sh
cargo build --release
sudo install -m 0755 target/release/sentap /usr/local/bin/sentap
```

Yayın profili: `opt-level = 3`, `lto = true`, `codegen-units = 1`, `strip = true`.

## Kullanım

```sh
sentap examples/merhaba.seap
sentap --lang en examples/hello.seap
sentap --c examples/merhaba.seap
sentap --nasm examples/merhaba.seap
sentap --winc examples/merhaba.seap
sentap --help
sentap --tutorial
```

Yardım ve hata dili `LANG` değişkeninden algılanır (`tr` ile başlıyorsa Türkçe, aksi halde İngilizce); `--lang tr|en` ile değiştirilebilir.

## Dil temelleri

```seap
ekle matematik

tanımla x = 2 ^^ 3       # tetrasyon (2^(2^2) = 16)
yazdır x
yazdır "x = " + str(x)

eğer 0 < x < 100 ve x != 10 ise:
    yazdır "aralıkta"
yoksa eğer x == 10 ise:
    yazdır "on"
değilse:
    yazdır "aralık dışında"

her i içinde range(3):
    yazdır i

işlev kare(n):
    döndür n * n

yazdır kare(7)
```

`ekle matematik` / `import matematik` matematik modunu açar (`^` üs, `^^` tetrasyon, `:` bölme, `.` örtük çarpma). Standart kütüphane kancaları: `matematik`, `isletim`, `kaydet`, `bağlam`, `bildirim`. Harici GUI/veri modülleri uyumlu Python çalışma zamanına (`SENTAP_PY`, varsayılan `/usr/local/bin/sentap.py`) devredilir.

## IDE

Sentap Studio'yu açmak için `python3 ide/sentap_editor.py` komutunu çalıştırın. **TR / EN** seçicisi ile menüler, ipuçları, durum çubuğu ve sözdizimi renklendirmesi değiştirilebilir.

## Lisans

MIT
