# Sıfırdan Rust: Türkçe Rust Programlama Eğitimi

**Hiç bilmeden başlayıp gerçek sistem araçları, Web API ve Python hızlandırıcıları yazmaya kadar adım adım tamamen Türkçe Rust eğitim seti.**

[![Etkileşimli Web Sürümü](https://img.shields.io/badge/web-behcet.tr%2Fedu%2Frust-ffb300?style=flat)](https://behcet.tr/edu/rust)
[![Ünite](https://img.shields.io/badge/ünite-25-b93815?style=flat)](https://behcet.tr/edu/rust)
[![Bitirme Projesi](https://img.shields.io/badge/bitirme%20projesi-3-1d5f9a?style=flat)](https://behcet.tr/edu/rust/bitirme-1)
[![Derleyici Hata Rehberi](https://img.shields.io/badge/rustc%20hata%20çözümü-42-13704c?style=flat)](https://behcet.tr/edu/rust/hatalar)
[![Dil](https://img.shields.io/badge/dil-Türkçe-334155?style=flat)](https://behcet.tr/edu/rust)

Bu eğitim seti **25 ünite**, **3 bitirme projesi**, **382 çalıştırılabilir Playground örneği**, **1.123 kod bloğu**, **217 alıştırma**, **140 ünite sonu test sorusu** ve **42 `rustc` derleyici hata çözümünden** oluşur. Üniteleri sırayla takip edin; her birim bir öncekinin üzerine kurulur.

> **Etkileşimli Web Sürümü:** Çalıştırılabilir kod örnekleri, Stack/Heap ve Borrow Checker simülasyonları, ünite sonu mini testler, derleyici hata çözümleri ve tarayıcı içi ilerleme takibi için [**behcet.tr/edu/rust**](https://behcet.tr/edu/rust) adresini kullanın. Bu depodaki PDF dosyaları çevrimdışı okuma ve arşiv içindir.

> **Çevrimdışı Başlangıç:** PDF sürümüne başlamak için [**Kurs Rehberi (Index.pdf)**](pdf/Index.pdf) dosyasını açın. Tüm PDF dosyaları `pdf/` klasöründe birlikte tutulduğunda iç bağlantılar çalışır.

---

## Müfredat ve Ders Bağlantıları

### Bölüm A · Rust Dünyası ve Temeller

| # | Ünite | Etkileşimli Ders | PDF |
|---|---|---|---|
| 00 | Rust'a Giriş: Neden Rust, Nerede Rust? | [Web'de Oku](https://behcet.tr/edu/rust/unite-00) | [Unite-00.pdf](pdf/Unite-00.pdf) |
| 01 | Kurulum, Cargo ve İlk Program | [Web'de Oku](https://behcet.tr/edu/rust/unite-01) | [Unite-01.pdf](pdf/Unite-01.pdf) |
| 02 | Değişkenler ve Veri Tipleri | [Web'de Oku](https://behcet.tr/edu/rust/unite-02) | [Unite-02.pdf](pdf/Unite-02.pdf) |
| 03 | Fonksiyonlar ve Kontrol Akışı | [Web'de Oku](https://behcet.tr/edu/rust/unite-03) | [Unite-03.pdf](pdf/Unite-03.pdf) |
| 04 | Mini Proje: Sayı Tahmin Oyunu | [Web'de Oku](https://behcet.tr/edu/rust/unite-04) | [Unite-04.pdf](pdf/Unite-04.pdf) |

### Bölüm B · Bellek ve Sahiplik

| # | Ünite | Etkileşimli Ders | PDF |
|---|---|---|---|
| 05 | Bellek: Stack, Heap ve Çöp Toplama | [Web'de Oku](https://behcet.tr/edu/rust/unite-05) | [Unite-05.pdf](pdf/Unite-05.pdf) |
| 06 | Ownership: Sahiplik | [Web'de Oku](https://behcet.tr/edu/rust/unite-06) | [Unite-06.pdf](pdf/Unite-06.pdf) |
| 07 | Borrowing (Ödünç Alma) ve Referanslar | [Web'de Oku](https://behcet.tr/edu/rust/unite-07) | [Unite-07.pdf](pdf/Unite-07.pdf) |
| 08 | Slice ve String | [Web'de Oku](https://behcet.tr/edu/rust/unite-08) | [Unite-08.pdf](pdf/Unite-08.pdf) |

### Bölüm C · Veri Modelleme ve Hata Yönetimi

| # | Ünite | Etkileşimli Ders | PDF |
|---|---|---|---|
| 09 | Struct ve Metotlar | [Web'de Oku](https://behcet.tr/edu/rust/unite-09) | [Unite-09.pdf](pdf/Unite-09.pdf) |
| 10 | Enum, Option ve Pattern Matching | [Web'de Oku](https://behcet.tr/edu/rust/unite-10) | [Unite-10.pdf](pdf/Unite-10.pdf) |
| 11 | Hata Yönetimi (`Result`, `?`, `thiserror`) | [Web'de Oku](https://behcet.tr/edu/rust/unite-11) | [Unite-11.pdf](pdf/Unite-11.pdf) |
| 12 | Koleksiyonlar (`Vec`, `HashMap`, `HashSet`) | [Web'de Oku](https://behcet.tr/edu/rust/unite-12) | [Unite-12.pdf](pdf/Unite-12.pdf) |

### Bölüm D · Soyutlama ve Tekrar Kullanılabilir Kod

| # | Ünite | Etkileşimli Ders | PDF |
|---|---|---|---|
| 13 | Generics | [Web'de Oku](https://behcet.tr/edu/rust/unite-13) | [Unite-13.pdf](pdf/Unite-13.pdf) |
| 14 | Trait'ler | [Web'de Oku](https://behcet.tr/edu/rust/unite-14) | [Unite-14.pdf](pdf/Unite-14.pdf) |
| 15 | Lifetime'lar (Ömürler) | [Web'de Oku](https://behcet.tr/edu/rust/unite-15) | [Unite-15.pdf](pdf/Unite-15.pdf) |
| 16 | Modüller, Crate'ler ve Proje Organizasyonu | [Web'de Oku](https://behcet.tr/edu/rust/unite-16) | [Unite-16.pdf](pdf/Unite-16.pdf) |

### Bölüm E · İfadeli ve Kaliteli Rust

| # | Ünite | Etkileşimli Ders | PDF |
|---|---|---|---|
| 17 | Closure'lar | [Web'de Oku](https://behcet.tr/edu/rust/unite-17) | [Unite-17.pdf](pdf/Unite-17.pdf) |
| 18 | Iterator'lar | [Web'de Oku](https://behcet.tr/edu/rust/unite-18) | [Unite-18.pdf](pdf/Unite-18.pdf) |
| 19 | Akıllı İşaretçiler (`Box`, `Rc`, `Arc`, `RefCell`) | [Web'de Oku](https://behcet.tr/edu/rust/unite-19) | [Unite-19.pdf](pdf/Unite-19.pdf) |
| 20 | Test, Doküman ve Kod Kalitesi | [Web'de Oku](https://behcet.tr/edu/rust/unite-20) | [Unite-20.pdf](pdf/Unite-20.pdf) |

### Bölüm F · Eşzamanlılık ve İleri Konular

| # | Ünite | Etkileşimli Ders | PDF |
|---|---|---|---|
| 21 | Thread'ler ve Eşzamanlılık | [Web'de Oku](https://behcet.tr/edu/rust/unite-21) | [Unite-21.pdf](pdf/Unite-21.pdf) |
| 22 | Async Programlama ve Tokio | [Web'de Oku](https://behcet.tr/edu/rust/unite-22) | [Unite-22.pdf](pdf/Unite-22.pdf) |
| 23 | Unsafe, FFI ve Makrolar | [Web'de Oku](https://behcet.tr/edu/rust/unite-23) | [Unite-23.pdf](pdf/Unite-23.pdf) |
| 24 | Rust ve Python Birlikte (PyO3, Maturin) | [Web'de Oku](https://behcet.tr/edu/rust/unite-24) | [Unite-24.pdf](pdf/Unite-24.pdf) |

### Bölüm G · Ekosistem ve Bitirme Projeleri

| # | Bitirme Projesi | Etkileşimli Ders | PDF |
|---|---|---|---|
| B1 | Komut Satırı Aracı (`serde`, `clap`, yapısal hata yönetimi) | [Web'de Oku](https://behcet.tr/edu/rust/bitirme-1) | [Bitirme-1.pdf](pdf/Bitirme-1.pdf) |
| B2 | Web API Servisi (veritabanı ve JSON uçları) | [Web'de Oku](https://behcet.tr/edu/rust/bitirme-2) | [Bitirme-2.pdf](pdf/Bitirme-2.pdf) |
| B3 | Python Hızlandırıcı (`PyO3`, `maturin`, `Rayon`) | [Web'de Oku](https://behcet.tr/edu/rust/bitirme-3) | [Bitirme-3.pdf](pdf/Bitirme-3.pdf) |

---

## Türkçe Rust Derleyici Hata Çözümleri (`rustc`)

Eğitim boyunca ele alınan **42 derleyici hata kodunun** tamamı hatalı örnek, neden analizi ve çalışan çözümüyle [**behcet.tr/edu/rust/hatalar**](https://behcet.tr/edu/rust/hatalar) sayfasında yer alır. En sık aranan hatalara doğrudan erişebilirsiniz:

| Kod | Hata Mesajı | Türkçe Çözüm Rehberi |
|---|---|---|
| `E0382` | `borrow of moved value` | [Taşınmış değerin tekrar kullanılması](https://behcet.tr/edu/rust/hata/e0382) |
| `E0502` | `cannot borrow as mutable while immutable borrow active` | [Hem okuma hem yazma ödünç alma çakışması](https://behcet.tr/edu/rust/hata/e0502) |
| `E0597` | `does not live long enough` | [Değer yeterince uzun yaşamıyor](https://behcet.tr/edu/rust/hata/e0597) |
| `E0499` | `cannot borrow as mutable more than once` | [Aynı anda birden fazla `&mut` ödünç alma](https://behcet.tr/edu/rust/hata/e0499) |
| `E0308` | `mismatched types` | [Uyuşmayan tipler](https://behcet.tr/edu/rust/hata/e0308) |
| `E0277` | `the trait bound is not satisfied` | [Trait kısıtı sağlanmıyor](https://behcet.tr/edu/rust/hata/e0277) |
| `E0106` | `missing lifetime specifier` | [Eksik ömür belirteci](https://behcet.tr/edu/rust/hata/e0106) |
| `E0373` | `closure may outlive the current function` | [Closure yakaladığı referanstan uzun yaşayabilir](https://behcet.tr/edu/rust/hata/e0373) |

Tüm 42 hata kodu ve çözümleri: [**behcet.tr/edu/rust/hatalar**](https://behcet.tr/edu/rust/hatalar)

---

## Çevrimdışı Kullanım

```bash
git clone https://github.com/taskhostw/sifirdan-rust.git
cd sifirdan-rust/pdf
```

- Etkileşimli web sürümü: <https://behcet.tr/edu/rust>
- Hata çözümleri rehberi: <https://behcet.tr/edu/rust/hatalar>
- PDF'leri `pdf/` klasöründe birlikte tutun; `Index.pdf` içindeki bağlantılar bu klasör yapısına göre çalışır.

## Lisans

© 2026 Behçet Akbulut. Tüm hakları saklıdır. İçerik yazarın önceden verdiği yazılı izin olmadan kopyalanamaz, dağıtılamaz veya değiştirilemez. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın; izin ve iletişim için [behcet.tr/iletisim](https://behcet.tr/iletisim) adresini kullanabilirsiniz.

## Yazar

**Behçet Akbulut**, yapay zekâ ve full-stack yazılım geliştirici.

- Web sitesi: [behcet.tr](https://behcet.tr)
- Projeler: [behcet.tr/projeler](https://behcet.tr/projeler)
- Hakkımda: [behcet.tr/hakkimda](https://behcet.tr/hakkimda)
- Özgeçmiş: [behcet.tr/ozgecmis](https://behcet.tr/ozgecmis)
- LinkedIn: [linkedin.com/in/behcet-akbulut](https://linkedin.com/in/behcet-akbulut)
- GitHub: [github.com/taskhostw](https://github.com/taskhostw)
