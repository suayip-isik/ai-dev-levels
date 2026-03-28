# ai-dev-levels

[![Lisans: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PR'lar Kabul Ediliyor](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![English](https://img.shields.io/badge/lang-EN-blue.svg)](README.md)

> Her seviyedeki geliştirici için pratik bir kılavuz serisi — ilk otomatik tamamlamadan tamamen otonom yazılım fabrikalarına.

---

## Arka Plan

Ocak 2026'da Glowforge CEO'su Dan Shapiro, [**"The Five Levels: from Spicy Autocomplete to the Dark Factory"**](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) başlıklı bir yazı yayımladı. Bu yazı, geliştiricilerin AI ile ilişkilerinin nasıl evrildiğini açıklayan en çok tartışılan çerçevelerden biri haline geldi.

Shapiro, çerçevesini NHTSA'nın sürücüsüz araç otomasyon seviyelerinden esinlenerek tasarladı. Analoji birebir oturuyor: Tesla Autopilot'un (Seviye 2) "neredeyse otonom sürüş" gibi hissetmesi nasıl yanıltıcıysa, bugünkü geliştiricilerin büyük çoğunluğu da Seviye 2'de bitirdiklerini sanıyor. Bitirmediler.

Bu depo, o çerçeveyi her seviye için uygulanabilir, production-ready kılavuzlara dönüştürür.

---

## Beş Seviye

| Seviye | Rol                    | Bottleneck        | Temel Soru                         |
| ------ | ---------------------- | ----------------- | ---------------------------------- |
| **1**  | Geliştirici, AI araç   | Bilgi erişim hızı | "AI bana ne yapabilir?"            |
| **2**  | Geliştirici + AI       | Yazma hızı        | "AI ile nasıl birlikte çalışırım?" |
| **3**  | Geliştirici → Yönetici | Review kapasitesi | "AI ne üretti?"                    |
| **4**  | Yönetici → PM          | Spec netliği      | "Ne olmasını istiyorum?"           |
| **5**  | PM → Executive         | Doğrulama sistemi | "Ne var olmalı?"                   |

Her seviye kategorik bir değişimdir — bir öncekinin daha hızlı versiyonu değil. Seviye 2'den Seviye 3'e geçiş tamamen farklı bir iş akışı gerektirir. Sonraki her geçiş de öyle.

---

## Kılavuzlar

| Kılavuz                                                                     | Seviye    | Durum    |
| --------------------------------------------------------------------------- | --------- | -------- |
| [Seviye 1 — Spicy Autocomplete](guides/level1-ai-guideline.tr.md)           | Başlangıç | ✅ Hazır |
| [Seviye 2 — Junior Geliştirici Ortaklığı](guides/level2-ai-guideline.tr.md) | Orta      | ✅ Hazır |
| [Seviye 3 — AI Geliştiricisini Yönetmek](guides/level3-ai-guideline.tr.md)  | İleri     | ✅ Hazır |
| [Seviye 4 — PM Modu: Spec Odaklı Geliştirme](guides/level4-ai-guideline.tr.md) | Uzman  | ✅ Hazır |
| [Seviye 5 — Dark Factory](guides/level5-ai-guideline.tr.md)                 | Sınır     | ✅ Hazır |

### Nerede Duruyorsun?

Hangi seviyede olduğundan emin değilsen her kılavuz, kendi kendini değerlendirme kontrol listesiyle başlar. En tanıdık gelen seviyeden başla ve yukarı doğru çalış.

**Hızlı değerlendirme:**

- Kodun büyük bölümünü kendin yazıyorsun, AI boşlukları dolduruyor → **Seviye 1–2**
- AI kod yazıyor, her diff'i okuyorsun → **Seviye 3**
- Spec yazıyorsun, AI implement ediyor, test sonuçlarına bakıyorsun → **Seviye 4**
- İş amacını tanımlıyorsun, sistem ship ediyor → **Seviye 5**

---

## Her Kılavuzda Ne Var

Serideki her kılavuz aynı yapıyı takip eder:

- **Zihin Modu** — Bu seviyede ne değişiyor, ne değişmiyor
- **Araç Kurulumu** — Bu seviye için kurulum ve yapılandırma
- **Temel Kalıplar** — Nasıl etkili çalışılır
- **Başarısızlık Modları** — Neler ters gider ve nasıl kurtarılır
- **Tuzaklar** — Geliştiricileri takılı tutan senaryolar
- **Geçiş Kontrol Listesi** — Bir sonraki seviyeye geçiş kriterleri
- **Olgunluk Kontrol Listesi** — Gerçekten bu seviyede misin?

---

## Repo Yapısı

```
ai-dev-levels/
├── guides/
│   ├── level1-ai-guideline.md
│   ├── level1-ai-guideline.tr.md
│   ├── level2-ai-guideline.md
│   ├── level2-ai-guideline.tr.md
│   ├── level3-ai-guideline.md
│   ├── level3-ai-guideline.tr.md
│   ├── level4-ai-guideline.md
│   ├── level4-ai-guideline.tr.md
│   ├── level5-ai-guideline.md
│   └── level5-ai-guideline.tr.md
├── README.md          ← İngilizce
└── README.tr.md       ← Türkçe
```

---

## Katkı

Katkılar memnuniyetle karşılanır. Herhangi bir seviyede gerçek dünya deneyimine sahipsen — işe yarayan pattern'lar, kapsanmayan başarısızlık modları, eklemeye değer araçlar — lütfen bir issue aç veya pull request gönder.

Kılavuzlar için [CONTRIBUTING.md](CONTRIBUTING.md) dosyasına bak.

---

## Kaynak

Bu kılavuz serisi Dan Shapiro'nun çerçevesine dayanmaktadır:

> Shapiro, Dan (2026). _The Five Levels: from Spicy Autocomplete to the Software Factory._ [danshapiro.com](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/)

Bu depodaki kılavuzlar, söz konusu çerçevenin özgün bir yorumu ve genişletmesidir — orijinal yazının çevirisi veya kopyası değildir.

---

## Lisans

[MIT](LICENSE) — kaynak göstererek serbestçe kullanabilir, paylaşabilir ve uyarlayabilirsiniz.
