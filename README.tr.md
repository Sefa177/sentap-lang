# SENTAP

*Read in English: [README.md](README.md)*

**SENTAP**, **Python düzeyinde okunabilirliği** doğrudan **saf x86-64 NASM Assembly hızıyla** birleştiren çift dilli (Türkçe / İngilizce) bir programlama dilidir.

Sıfır bağımlılıklı Rust çekirdeğiyle geliştirilen SENTAP, `.seap` dosyalarını (`.stp` ve `.sen` geriye dönük desteklenir) doğrudan hiçbir dış kütüphaneye (libc) ihtiyaç duymayan bağımsız makine ikililerine derler.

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
2. Doğrudan `.exe` dosyasına çift tıklayarak yerel Windows kurulum sihirbazını başlatın.

*(Not: `sentap dosya.seap` çalıştırmak için hiçbir kurulum gerekmez. Yerel derleme için `--nasm` modunda `nasm` ve `ld`, `--c` modunda `tcc`/`gcc`/`clang`, `--winc` modunda `zig` veya MinGW kullanılır.)*

## Kullanım

    sentap examples/merhaba.seap          # Yerleşik yorumlayıcı
    sentap --nasm examples/merhaba.seap   # Saf x86-64 NASM ikilisi (./merhaba_nasm)
    sentap --c examples/merhaba.seap      # C arka ucu (./merhaba)
    sentap --winc examples/merhaba.seap   # Windows .exe (merhaba.exe)
    sentap --tutorial                     # Etkileşimli eğitim ve canlı REPL
    sentap --lang en examples/hello.seap

## Dil Temelleri

    ekle matematik
    tanımla taban = 2
    tanımla us = 3
    yazdır "2 ^^ 3 = " + str(taban ^^ us)
    yazdır "karekok(16) = " + str(matematik.karekok(16))

## Lisans

Ücretsiz kullanıma açık derlenmiş ikililer, dokümantasyon ve örnekler [MIT Lisansı](LICENSE) ile sunulmaktadır.
