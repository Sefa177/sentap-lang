# SENTAP v2.1.0

*Read in English: [README.md](README.md)*

**SENTAP**, **Python düzeyinde okunabilirliği** doğrudan **yerel x86-64 makine kodu hızıyla** birleştiren çift dilli (Türkçe / İngilizce) bir programlama dilidir — artık **hiçbir harici araç zinciri gerektirmez** ve **yerleşik yerel IDE'sini** içerir.

Sıfır bağımlılıklı Rust çekirdeğiyle geliştirilen SENTAP v2.1.0, yerleşik bir x86-64 makine kodu kodlayıcısı ve doğrudan **ELF64 (Linux)** ile **PE32+ (Windows `.exe`)** ikili üreticisi içerir. `.seap` dosyalarını (`.stp` ve `.sen` geriye dönük desteklenir) `nasm`, `ld`, `gcc`, `tcc`, `zig` veya `mingw` olmadan 1 milisaniyenin altında doğrudan bağımsız, libc gerektirmeyen çalıştırılabilir dosyalara derler. Bağımsız ikili artık Python, Tkinter veya harici editör gerektirmeyen çift dilli **Sentap Studio** IDE'sini de bünyesinde barındırır.

## Performans Testleri

### 34 Dilli ENIAC Toplama Testi (5.000 Toplama)
- **01. SENTAP (`--nasm`):** `1.6341 ms` (612x daha hızlı)
- **02. Zero:** `1.6362 ms`
- **03. B (BCause):** `1.6705 ms`
- **04. Assembly (NASM):** `1.7002 ms`
- **09. C (`gcc -O2`):** `2.3008 ms`
- **10. Rust (`rustc -O`):** `2.4848 ms`
- **24. Python 3.15:** `28.7814 ms`

### 100.000.000 Döngü Testi
- **El Yazması NASM Assembly:** `239.89 ms`
- **SENTAP (`--nasm`):** `240.41 ms`
- **B (`bcause`):** `549.04 ms`

## Kurulum

Bağımsız ikili dosyaları [Releases](https://github.com/Sefa177/sentap-lang/releases) sayfasından indirin:

### Linux (`x86_64`)
    curl -sL https://github.com/Sefa177/sentap-lang/releases/latest/download/sentap-linux-x86_64 -o sentap
    chmod +x sentap && sudo mv sentap /usr/local/bin/

### Windows (`x86_64`)
1. [Releases](https://github.com/Sefa177/sentap-lang/releases) sayfasından `sentap-windows-x86_64.exe` dosyasını indirin.
2. `.exe` dosyasına çift tıklayın; **TR / EN** dil değiştiricili yerel Win32 başlatıcı açılır:
   - **`1. Tutorial`** — rehberli kurulum ve başlangıç dosyası sihirbazı
   - **`2. IDE`** — yerleşik **Sentap Studio** Win32 IDE
3. veya terminalde çalıştırarak CLI'yi kullanın.

*(Not: `sentap dosya.seap` çalıştırmak ve `--build`, `--elf`, `--exe` ile native ikili derlemek için **hiçbir harici araç gerekmez**. İsteğe bağlı `--nasm` ve `--winc` arka uçları, harici araçlar bulunmadığında otomatik olarak yerleşik üreticiye geçer.)*

## Kullanım

    sentap --ide [dosya.seap]             # Yerleşik IDE (Win32 GUI / ANSI terminal TUI)
    sentap --build examples/merhaba.seap  # Araçsız native ikili (ELF64 / PE32+ .exe)
    sentap --elf examples/merhaba.seap    # Araçsız statik Linux x86-64 ELF64 (./merhaba)
    sentap --exe examples/merhaba.seap    # Araçsız Windows x86-64 PE32+ (merhaba.exe)
    sentap examples/merhaba.seap          # Yerleşik yorumlayıcı
    sentap --nasm examples/merhaba.seap   # x86-64 NASM arka ucu (yoksa yerleşik ELF64)
    sentap --c examples/merhaba.seap      # C arka ucu (./merhaba)
    sentap --winc examples/merhaba.seap   # Windows C arka ucu (yoksa yerleşik PE32+)
    sentap --tutorial                     # Etkileşimli eğitim, REPL ve yerleşik IDE
    sentap --lang en examples/hello.seap

## Yerleşik IDE (Sentap Studio)

Python, Tkinter veya harici editör gerekmez — IDE bağımsız `sentap` ikilisinin içindedir.

- **Windows:** `sentap-windows-x86_64.exe` dosyasına çift tıklayın ve **`2. IDE`**'yi seçin (rehberli kurulum için **`1. Tutorial`**). Araç çubuğu: **`▶ Çalıştır`**, **`⚙ .exe Derle`**, **`💾 .seap Kaydet`**, **`TR / EN`**; düzenlenebilir kod alanı ve salt okunur çıktı konsolu.
- **Linux / terminal:** `sentap --ide [dosya.seap]` komutunu çalıştırın veya `sentap --tutorial` menüsünde **`I`** tuşuna basın. Satır numaralı editör ve alt çıktı bölmesi sunar:
  - **`Ctrl+R`** / **`F5`** — Yerleşik yorumlayıcıyla çalıştır
  - **`Ctrl+B`** — Yerleşik üreticiyle bağımsız native ikili derle
  - **`Ctrl+S`** — `.seap` dosyasını kaydet
  - **`Ctrl+L`** — TR / EN arayüzünü değiştir
  - **`Esc`** / **`Ctrl+Q`** — IDE'den menüye/kabuğa dön

## Dil Temelleri

    ekle matematik
    tanımla taban = 2
    tanımla us = 3
    yazdır "2 ^^ 3 = " + str(taban ^^ us)
    yazdır "karekok(16) = " + str(matematik.karekok(16))

## Lisans

Ücretsiz kullanıma açık derlenmiş ikililer, dokümantasyon ve örnekler [MIT Lisansı](LICENSE) ile sunulmaktadır.
