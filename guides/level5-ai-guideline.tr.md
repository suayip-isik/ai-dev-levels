# Seviye 5 AI Destekli Geliştirme Kılavuzu

### Dark Factory: İş Amacından Yazılıma

> **Bu kılavuz, Dan Shapiro'nun 5 Seviye serisinin üçüncü ve son kitabıdır.**
> Seviye 3 ve 4 kılavuzlarıyla birlikte okunmak üzere tasarlanmıştır.
>
> **Seviye 5'in özü:** Sen artık geliştirici de değilsin, PM de değilsin.
> Hedefi belirleyen eksecutive'sin. AI sistemi yaklaşımı tanımlıyor,
> implement ediyor, test ediyor, doğruluyor ve ship ediyor.
> İnsan rolü: neyin var olması gerektiğine karar vermek ve
> sonucun doğru olup olmadığını yargılamak.

---

## Bu Seri Hakkında

| Kılavuz                                                  | Seviye       | Rol                    | Bottleneck            |
| -------------------------------------------------------- | ------------ | ---------------------- | --------------------- |
| [Seviye 3 Kılavuzu](../guides/level3-ai-guideline.tr.md) | Seviye 3     | Geliştirici → Yönetici | Review kapasitesi     |
| [Seviye 4 Kılavuzu](../guides/level4-ai-guideline.tr.md) | Seviye 4     | Yönetici → PM          | Spec netliği          |
| **Bu kılavuz**                                           | **Seviye 5** | **PM → Executive**     | **Doğrulama sistemi** |

**Önemli uyarı:** Seviye 5, Seviye 4'ün üzerinde inşa edilir — onun yerine geçmez. Seviye 4 altyapısı (test suite, reviewer agent, CI/CD, spec sistemi) olmadan Seviye 5 mümkün değildir. Bu kılavuzu okumadan önce Seviye 4 kılavuzunu uygulamış olman beklenir.

---

## Seviye 5'te Nerede Duruyorsun?

Seviye 5'tesin eğer:

- Şartname yazıyorsun, AI implement ediyor, sen sadece sonucu değerlendiriyorsun
- Kodu hiç okumuyorsun — testler ve doğrulama sistemi sana sonucu söylüyor
- Aynı anda birden fazla AI agent paralel çalışıyor
- Ürünün %80'inden fazlası AI tarafından üretildi, sen hiçbirini yazmadın
- "İnsan IP'si" artık kodun kendisi değil, doğrulama çerçeven

Seviye 5'e geçmeye hazırsın eğer:

- Seviye 4 altyapısı oturmuş: test coverage %85+, reviewer agent, CI/CD
- Spec kalite puanın tutarlı 5/5
- BLOCKER oranı düşük: reviewer agent nadiren BLOCKER buluyor
- Testlere tam güveniyorsun — kodu okumadan "bu doğru" diyebiliyorsun
- Doğrulama çerçeven neyin "başarılı" olduğunu net tanımlıyor

---

## İçindekiler

1. [Zihin Modu: Seviye 5 Nasıl Düşünür](#1-zihin-modu)
2. [Dark Factory Nedir](#2-dark-factory-nedir)
3. [Doğrulama Çerçevesi: Seviye 5'in Kalbi](#3-doğrulama-çerçevesi)
4. [Çok Ajanlı Sistem Mimarisi](#4-çok-ajanlı-sistem-mimarisi)
5. [İş Amacından Spec'e: Executive Yazımı](#5-iş-amacından-spece)
6. [Otonom Pipeline Tasarımı](#6-otonom-pipeline-tasarımı)
7. [İnsan Rolü: Ne Zaman Müdahale Edilir](#7-insan-rolü)
8. [Kalite ve Güven Sistemi](#8-kalite-ve-güven-sistemi)
9. [Maliyet, Hız ve Ölçek Yönetimi](#9-maliyet-hız-ve-ölçek-yönetimi)
10. [Başarısızlık Modları ve Kurtarma](#10-başarısızlık-modları-ve-kurtarma)
11. [Seviye 5'in Tuzakları](#11-seviye-5in-tuzakları)
12. [Seviye 5 Olgunluk Kontrol Listesi](#12-seviye-5-olgunluk-kontrol-listesi)

---

## 1. Zihin Modu

### Seviye 4'ten Seviye 5'e Geçişin Özü

Seviye 4'te sen PM'sin: spec yazıyorsun, plan onaylıyorsun, 12 saat sonra testlere bakıyorsun.

Seviye 5'te sen executive'sin: **neyin var olması gerektiğine** karar veriyorsun. Nasıl yapılacağına değil.

|                    | Seviye 4                  | Seviye 5                        |
| ------------------ | ------------------------- | ------------------------------- |
| **Rol**            | PM — spec yazar           | Executive — hedef belirler      |
| **Günlük iş**      | Task spec'i + plan onayı  | İş amacı tanımı + sonuç yargısı |
| **AI ile ilişki**  | "Şunu implement et"       | "Bu hedefi gerçekleştir"        |
| **Doğrulama**      | Test pass/fail + reviewer | Davranışsal senaryo sistemi     |
| **Kod ile ilişki** | Okumak zorunda kalırsın   | Asla okumuyorsun                |
| **IP nedir**       | Spec dosyaları            | Doğrulama çerçevesi             |
| **Bottleneck**     | Spec netliği              | Doğrulama sistemi kalitesi      |

### Seviye 5'in Merkezi Paradoksu

```
┌────────────────────────────────────────────────────┐
│              SEVİYE 5 PARADOKSU                    │
│                                                    │
│  Ne kadar az kod yazarsan,                         │
│  doğrulama sistemin o kadar güçlü olmak zorunda.  │
│                                                    │
│  Kontrol kaybetmiyorsun —                          │
│  kontrolün biçimi değişiyor.                       │
│                                                    │
│  Kod yazmıyorsun ama neyin doğru olduğunu          │
│  tanımlama sorumluluğun hiç bu kadar büyük         │
│  olmamıştı.                                        │
└────────────────────────────────────────────────────┘
```

### Rol Dönüşümünü Kabullenmek

Seviye 5'e geçen çoğu geliştirici şu iç çatışmayla karşılaşır:

**"Kodu anlamazsam nasıl güveneceğim?"**

Bu soru yanlış çerçevelenmiştir. Doğru soru şudur: "Sistemin doğru çalıştığını nasıl bileceğim?"

Cevap kodda değil, davranışsal doğrulama çerçevesindedir. Bir kullanıcı sistemi nasıl kullanır? Hangi senaryolarda ne olmasını bekliyorsun? Bu sorulara verilen cevaplar — otomatik, tekrarlanabilir, ölçülebilir biçimde test edildiğinde — kodun doğruluğundan çok daha güçlü bir güvence sağlar.

**"Kontrolü kaybettim"**

Seviye 5'te kontrolün biçimi değişir. Satır bazında kontrol yerine sistem bazında kontrol. Mikroyönetim yerine hedef yönetimi. Bu kaybetmek değil — büyümektir.

---

## 2. Dark Factory Nedir

### Kavram

Shapiro'nun "Dark Factory" metaforu üretim dünyasından gelir: robotların ışığa ihtiyacı olmadığı için ışıkları kapalı çalışan fabrikalar. İnsanlar fabrikada yoktur — sadece çıktıyı kontrol etmek için gelirler.

Yazılım geliştirmede Dark Factory şu anlama gelir:

```
İş amacı (plain text)
        │
        ▼
┌─────────────────────────┐
│     AI SİSTEMİ          │
│                         │
│  Agent 1: Mimari kararı │
│  Agent 2: Implementasyon│
│  Agent 3: Test yazımı   │
│  Agent 4: Review        │
│  Agent 5: Optimizasyon  │
└─────────────────────────┘
        │
        ▼
Doğrulama sistemi çalışır
        │
     ┌──┴──┐
   Geçti  Geçmedi
     │         │
     ▼         ▼
  Ship      AI düzeltir
```

İnsan bu döngünün içinde değildir. İnsan döngüyü tasarlar, başlatır, ve sonucu yargılar.

### Gerçek Hayattaki Örnekler

Shapiro'nun blog yazısında referans verdiği **StrongDM** ekibi bu modeli çalışır hale getirdi:

- 3 mühendis tüm yazılım fabrikasını yönetiyor
- Hiçbir insan kod yazmıyor, hiçbir insan kod review etmiyor
- Sistem markdown spec alıyor, yazılım üretiyor, davranışsal senaryolara karşı test ediyor, ship ediyor
- İnsan rolü: spec onayı ve sonuç yargısı

Anthropic'te Claude Code'un kendisi de benzer bir modelle geliştirildi: kod tabanının %80'inden fazlası Claude Code tarafından üretildi.

### Seviye 5 ile "Vibe Coding" Farkı

Seviye 5, "vibe coding" (rastgele AI kullanımı) değildir:

|                        | Vibe Coding                | Seviye 5                            |
| ---------------------- | -------------------------- | ----------------------------------- |
| **Sistem**             | Yok                        | Yapılandırılmış doğrulama çerçevesi |
| **Test**               | Yok veya az                | Kapsamlı davranışsal senaryolar     |
| **Tekrarlanabilirlik** | Her seferinde farklı       | Sistematik ve öngörülebilir         |
| **Güven kaynağı**      | "Çalışıyor gibi görünüyor" | Doğrulama sistemi pass              |
| **Hata kurtarma**      | Manuel                     | Otomatik retry + rollback           |
| **IP**                 | Kod                        | Doğrulama çerçevesi + spec sistemi  |

---

## 3. Doğrulama Çerçevesi

Doğrulama çerçevesi, Seviye 5'in kalbidir. Seviye 4'te testler "kod doğru mu?" sorusunu cevaplıyordu. Seviye 5'te doğrulama sistemi "sistem doğru davranıyor mu?" sorusunu cevaplar.

Bu fark kritiktir: unit/integration testler implementasyonu test eder, davranışsal senaryolar iş amacını test eder.

### 3.1 Üç Katmanlı Doğrulama

```
Katman 1: Teknik Doğrulama (Seviye 4'ten miras)
  → Unit testler (kod doğru mu?)
  → Integration testler (sistemler birlikte çalışıyor mu?)
  → Coverage kontrolü (%85+)
  → Lint ve type check

Katman 2: Davranışsal Doğrulama (Seviye 5'e özgü)
  → Kullanıcı senaryoları (happy path)
  → Kullanıcı senaryoları (hata durumları)
  → İş kuralları doğrulama
  → Regression senaryoları

Katman 3: İş Amacı Doğrulama (Seviye 5'e özgü)
  → KPI kontrolleri
  → Performans eşikleri
  → Güvenlik gereksinimleri
  → Uyumluluk kontrolleri
```

### 3.2 Davranışsal Senaryo Formatı

Davranışsal senaryolar, teknik test değildir — iş dilinde yazılır, kod bilgisi gerektirmez.

```gherkin
# tests/behavioral/user_registration.feature

Feature: Kullanıcı Kaydı

  Scenario: Başarılı kayıt
    Given Ziyaretçi kayıt formundadır
    When "test@example.com" emaili ve güçlü şifre ile kayıt olur
    Then Kullanıcı sisteme giriş yapabilir
    And Hoş geldiniz emaili gönderilir
    And Kullanıcı dashboard'a yönlendirilir

  Scenario: Duplicate email ile kayıt
    Given "mevcut@example.com" sisteme kayıtlıdır
    When Aynı email ile kayıt denenir
    Then "Bu email adresi zaten kayıtlı" mesajı gösterilir
    And Kullanıcı kayıt sayfasında kalır
    And Yeni kullanıcı oluşturulmaz

  Scenario: Zayıf şifre ile kayıt
    Given Ziyaretçi kayıt formundadır
    When "123" şifresi ile kayıt denenir
    Then "Şifre en az 8 karakter olmalıdır" mesajı gösterilir
    And Kullanıcı oluşturulmaz
```

**Bu formatın gücü:** Senaryolar iş dilinde yazılır. AI hem implementasyonu hem de bu senaryoları geçen testleri üretir. Senaryo pass olduğunda sistem doğru davranıyor demektir — kodu okumana gerek kalmaz.

### 3.3 Senaryo Sistemi Kurulumu

```python
# Python için: pytest-bdd veya behave
pip install pytest-bdd

# JavaScript için: cucumber
npm install @cucumber/cucumber
```

**CLAUDE.md'ye ekle:**

```markdown
## Davranışsal Doğrulama — KRİTİK

Her yeni özellik için tests/behavioral/ klasöründe
.feature dosyası oluşturulmalıdır.

Feature dosyası önce yazılır, sonra implementasyon gelir.
Feature senaryoları iş dilinde yazılır — teknik detay yok.
Tüm senaryolar pass olmadan hiçbir feature ship edilmez.
```

### 3.4 İş Amacı Doğrulama

Teknik testler ve davranışsal senaryoların ötesinde, iş amacının gerçekten karşılanıp karşılanmadığını ölçen kontroller:

```python
# tests/business/test_kpis.py

class TestBusinessObjectives:

    def test_registration_completion_rate(self):
        """Kayıt tamamlama oranı %85 üzerinde olmalı."""
        metrics = analytics.get_funnel_metrics("registration")
        assert metrics.completion_rate >= 0.85, (
            f"Kayıt tamamlama oranı %{metrics.completion_rate*100:.1f} — "
            f"hedef %85"
        )

    def test_api_response_time_p95(self):
        """P95 yanıt süresi 200ms altında olmalı."""
        latency = performance.measure_p95("/api/users/register")
        assert latency < 200, (
            f"P95 yanıt süresi {latency}ms — hedef 200ms"
        )

    def test_error_rate_within_threshold(self):
        """Hata oranı %1 altında olmalı."""
        error_rate = monitoring.get_error_rate(window="1h")
        assert error_rate < 0.01
```

### 3.5 Doğrulama Çerçevesini AI'a Yazdırmak

Doğrulama çerçevesini de AI üretir — ama senin tanımladığın iş amacına göre:

```
"Kullanıcı kayıt sistemi için doğrulama çerçevesi oluştur.

İş amacı: Kullanıcıların sorunsuz kayıt olabilmesi ve
sisteme erişebilmesi.

Başarı kriterleri:
- Kayıt tamamlama oranı %85+
- Kayıt süresi 30 saniye altında
- Email doğrulama %90+ teslim oranı
- Güvenlik: brute force koruması çalışıyor

Şunları üret:
1. tests/behavioral/user_registration.feature — Gherkin senaryoları
2. tests/business/test_registration_kpis.py — KPI testleri
3. Senaryo adımlarının implementasyonu

Testleri önce yaz, implementasyonu sonra yap."
```

---

## 4. Çok Ajanlı Sistem Mimarisi

Seviye 5'in en güçlü özelliği paralel AI agent'larıdır. Tek bir agent sırayla çalışmak yerine, birden fazla agent aynı anda farklı görevleri yürütür.

### 4.1 Agent Rolleri

Her agent belirli bir sorumluluğa sahiptir:

```
┌─────────────────────────────────────────────────────┐
│                 AGENT EKOSİSTEMİ                    │
│                                                     │
│  ┌──────────────┐    ┌──────────────┐               │
│  │  Architect   │    │  Implementer │               │
│  │  Agent       │    │  Agent       │               │
│  │              │    │              │               │
│  │ Mimari karar │    │ Kod üretimi  │               │
│  │ Tech seçimi  │    │ Test yazımı  │               │
│  └──────┬───────┘    └──────┬───────┘               │
│         │                   │                       │
│         └─────────┬─────────┘                       │
│                   │                                 │
│          ┌────────▼────────┐                        │
│          │  Reviewer Agent │                        │
│          │                 │                        │
│          │ BLOCKER/WARNING │                        │
│          │ Güvenlik tarama │                        │
│          └────────┬────────┘                        │
│                   │                                 │
│          ┌────────▼────────┐                        │
│          │ Validator Agent │                        │
│          │                 │                        │
│          │ Senaryo doğrula │                        │
│          │ KPI kontrolü    │                        │
│          └────────┬────────┘                        │
│                   │                                 │
│               ┌───▼───┐                             │
│               │ Ship? │                             │
│               └───────┘                             │
└─────────────────────────────────────────────────────┘
```

### 4.2 Agent Tanım Dosyaları

Her agent `.claude/agents/` klasöründe ayrı bir dosya olarak tanımlanır:

**`.claude/agents/architect.md`**

```markdown
# Architect Agent

Sen bu projenin baş mimarısın.
Model: claude-opus-4-5 (mimari kararlar yüksek kalite gerektirir)

## Görevin

Verilen iş amacına göre teknik yaklaşımı belirle.

## Çıktı Formatı

Her karar için:

1. Önerilen yaklaşım
2. Alternatifler ve neden reddedildi
3. Riskler ve azaltma yöntemleri
4. Implementer agent için teknik direktif

## Kısıtlar

- Mevcut stack'ten ayrılma, gerekçe olmadan
- Her karar docs/decisions/'a ADR olarak yazılsın
- "Bilmiyorum" demek yerine alternatif araştır
```

**`.claude/agents/implementer.md`**

```markdown
# Implementer Agent

Sen bu projenin kıdemli geliştiricisisin.
Model: claude-sonnet-4-6 (implementasyon için dengeli)

## Görevin

Architect agent'ın direktiflerine göre kodu implement et.

## Her implementasyonda zorunlu:

1. Önce testi yaz (davranışsal senaryo dahil)
2. Implementasyonu yaz
3. Testler pass olana kadar devam et
4. Definition of Done kontrol listesini tamamla

## Kısıtlar

- Mimari kararları kendiliğinden değiştirme
- Kapsam dışına çıkma
- Test yazmadan implementation kabul edilmez
```

**`.claude/agents/validator.md`**

```markdown
# Validator Agent

Sen bu projenin kalite güvence mühendisisin.
Model: claude-haiku-4-5 (hız ve maliyet için)

## Görevin

Tüm doğrulama katmanlarını çalıştır ve raporla:

1. Teknik doğrulama: pytest çalıştır, sonucu raporla
2. Davranışsal doğrulama: .feature dosyalarını çalıştır
3. İş amacı doğrulama: KPI testlerini çalıştır
4. Reviewer bulguları: BLOCKER var mı?

## Çıktı Formatı

DURUM: ✅ SHIP / ⚠️ DİKKAT / 🚫 SHIP ETME

Teknik: X/X test pass, coverage %XX
Davranışsal: X/X senaryo pass
İş amacı: X/X KPI karşılandı
Review: X BLOCKER, X WARNING

[Detaylı bulgular]
```

### 4.3 Agent Orkestrasyon Komutları

**`.claude/commands/factory.md`** — Tüm pipeline'ı tek komutla başlatır:

```markdown
# /factory komutu

Kullanım: /factory [iş amacı veya task dosyası]

Pipeline:

1. Architect agent'ı çalıştır — teknik yaklaşım belirle
2. Implementer agent'ı çalıştır — kodu implement et
3. Validator agent'ı çalıştır — tüm doğrulamaları çalıştır
4. Validator SHIP derse → /ship komutu çalıştır
5. Validator SHIP ETME derse → implementer'a geri dön, düzelt

İnsan müdahalesi gereken durumlar:

- Architect iki yaklaşım arasında karar veremiyorsa
- Validator 3 denemeden sonra hâlâ SHIP ETME diyorsa
- Yeni bir dış bağımlılık eklenmesi gerekiyorsa
- Migration dosyası gerekiyorsa
```

### 4.4 Paralel Agent Çalışması

Bağımsız görevleri paralel çalıştırabilirsin:

```bash
# Terminal 1: Frontend feature
claude --agent implementer "tasks/active/dashboard-widget.md implement et"

# Terminal 2: Backend feature
claude --agent implementer "tasks/active/api-endpoint.md implement et"

# Terminal 3: Dokümantasyon
claude --agent implementer "tasks/active/api-docs.md güncelle"

# Üçü biterken sen başka şeyle ilgileniyorsun
# Sonra validator'ı çalıştır
```

**Kural:** Paralel çalışan görevler birbirini etkileyen dosyalara dokunmamalı. Çakışma varsa sıralı çalıştır.

---

## 5. İş Amacından Spec'e

Seviye 5'te spec yazımı Seviye 4'ten farklıdır. Seviye 4'te teknik detay veriyordun; Seviye 5'te iş amacını yazıyorsun, teknik detayı AI belirliyor.

### 5.1 Seviye 4 vs Seviye 5 Spec Karşılaştırması

**Seviye 4 Spec (teknik):**

```markdown
## Amaç

POST /api/auth/login endpoint'i implement et.
JWT access token (15dk) ve refresh token (7gün) dönsün.

## Kabul Kriterleri

- [ ] POST /api/auth/login çalışıyor
- [ ] Geçerli kimlik bilgileri → 200 + {access_token, refresh_token}
- [ ] Hatalı şifre → 401
- [ ] 5 başarısız deneme → 429, 15dk blokaj
```

**Seviye 5 Spec (iş amacı):**

```markdown
## İş Amacı

Kullanıcılar sisteme güvenli şekilde giriş yapabilmeli.
Giriş süreci 10 saniyeden az sürmeli.
Hesap güvenliği: brute force saldırılarına karşı korumalı.

## Başarı Kriterleri

- Meşru kullanıcı 3 saniyede sisteme erişiyor
- Yanlış şifre denemelerinde hesap kilitlenmiyor
  ama saldırı tespit edilip bloklanıyor
- Oturum güvenliği: kullanıcı "beni hatırla" seçeneğiyle
  30 gün boyunca tekrar giriş yapmak zorunda kalmıyor

## Kısıtlar

- Mevcut kullanıcı veritabanı yapısı değişmemeli
- GDPR uyumlu: IP loglama açık rıza gerektiriyor
```

**Fark:** Seviye 5 spec'inde "JWT", "access token", "401", "429" gibi teknik terimler yok. Architect agent bu kararları verdi.

### 5.2 Executive Spec Şablonu

```markdown
# [Özellik Adı] — İş Amacı Tanımı

**Tarih:** YYYY-MM-DD
**İş değeri:** [Bu özellik neden önemli? Hangi iş problemini çözüyor?]

---

## İş Amacı

[Teknik detay olmadan: kullanıcı ne yapabilmeli, ne hissetmeli,
ne elde etmeli?]

## Kullanıcı Senaryoları

**Senaryo 1: [Tipik kullanım]**
[Kullanıcı X yapar → Sistem Y olur → Kullanıcı Z elde eder]

**Senaryo 2: [Hata durumu]**
[Kullanıcı X yapar → Bir şeyler ters gider → Kullanıcı Z anlar]

**Senaryo 3: [Edge case]**
[Kullanıcı X yapar → Beklenmedik durum → Sistem Z davranışı gösterir]

## Başarı Kriterleri

Ölçülebilir, iş dilinde:

- [ ] [Kullanıcı davranışı — "kullanıcı 5 saniyede X yapabilmeli"]
- [ ] [İş metriği — "tamamlama oranı %80+"]
- [ ] [Güvenlik — "hassas veri şifreli saklanıyor"]

## Kısıtlar ve Sınırlar

- [İş kısıtı 1: ör. "mevcut kullanıcılar etkilenmemeli"]
- [Hukuki kısıt: ör. "KVKK uyumlu olmalı"]
- [Performans kısıt: ör. "mevcut sayfalar yavaşlamamalı"]

## Kapsam Dışı

- [Bu özellikte YAPILMAYACAK şey 1]
- [Bu özellikte YAPILMAYACAK şey 2]
```

### 5.3 İş Amacı Kalite Kontrolü

Seviye 4'teki spec kalite puanlama sisteminin (5 soruluk) Seviye 5 versiyonu:

| Soru                                 | Açıklama                                      |
| ------------------------------------ | --------------------------------------------- |
| **1. Teknik terim var mı?**          | Varsa çıkar — architect agent karar vermeli   |
| **2. Başarı ölçülebilir mi?**        | "İyi çalışıyor" değil, "%80+ tamamlama oranı" |
| **3. Kullanıcı senaryoları tam mı?** | Happy path + hata + edge case                 |
| **4. Kısıtlar net mi?**              | İş, hukuki, performans kısıtları belirtilmiş  |
| **5. Kapsam sınırı çizilmiş mi?**    | "Bu özellikte olmayacaklar" listesi var       |

**5/5 olmadan factory pipeline'ını başlatma.**

---

## 6. Otonom Pipeline Tasarımı

### 6.1 Tam Otonom Pipeline

Seviye 5'in hedefi: bir iş amacı girildiğinde, sistem onu insan müdahalesi olmadan ship edilebilir yazılıma dönüştürür.

```
[İş Amacı Tanımı]
        │
        ▼
[Architect Agent]
  - Teknik yaklaşım
  - ADR kaydı
  - Implementer direktifi
        │
        ▼
[Implementer Agent]
  - Feature dosyası (Gherkin)
  - Unit testler
  - Integration testler
  - Implementasyon
        │
        ▼
[Reviewer Agent]
  - BLOCKER/WARNING/INFO
  - Güvenlik tarama
        │
     ┌──┴──┐
  Temiz  BLOCKER
     │      │
     ▼      ▼
[Validator]  [Implementer düzeltir]
  - Tüm testler
  - Senaryolar
  - KPI'lar
     │
  ┌──┴──┐
Pass   Fail
  │      │
  ▼      ▼
[/ship] [Implementer düzeltir]
          (max 3 deneme)
               │
             Hâlâ fail
               │
               ▼
        [İnsan müdahalesi]
```

### 6.2 Pipeline Konfigürasyonu

**`.claude/pipeline.md`** — Factory pipeline'ının davranışını tanımlar:

```markdown
# Factory Pipeline Konfigürasyonu

## Retry Politikası

- Reviewer BLOCKER: max 3 otomatik düzeltme denemesi
- Validator fail: max 3 otomatik düzeltme denemesi
- 3 denemeden sonra: insan müdahalesi gerekli

## İnsan Müdahalesi Gereken Durumlar

Aşağıdaki durumlarda pipeline durur, insan kararı bekler:

- [ ] Yeni dış bağımlılık eklenmesi
- [ ] Migration dosyası gereksinimi
- [ ] İki mimari yaklaşım arasında karar
- [ ] Güvenlik kritik değişiklik (auth, ödeme, PII)
- [ ] API breaking change

## Paralel Çalışma Kuralları

- Aynı dosyaya dokunan görevler sıralı çalışır
- Bağımsız modüller paralel çalışabilir
- Çakışma tespiti: git status ile kontrol edilir

## Ship Koşulları

Tüm bunlar sağlanmadan ship edilmez:

- Tüm unit/integration testler pass
- Tüm davranışsal senaryolar pass
- KPI testleri pass
- Reviewer: 0 BLOCKER
- Coverage %85+
```

### 6.3 CI/CD Entegrasyonu

Seviye 5'te CI/CD, Seviye 4'tekinin genişletilmiş versiyonudur:

```yaml
# .github/workflows/factory-ci.yml
name: Factory CI

on:
  pull_request:
    branches: [main]

jobs:
  technical-validation:
    name: Teknik Doğrulama
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Lint + Type check
        run: make lint
      - name: Unit + Integration testler
        run: pytest --cov=src --cov-fail-under=85
      - name: Coverage raporu
        uses: codecov/codecov-action@v3

  behavioral-validation:
    name: Davranışsal Doğrulama
    needs: technical-validation
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Gherkin senaryoları
        run: pytest tests/behavioral/ -v
      - name: Senaryo raporu
        uses: actions/upload-artifact@v4
        with:
          name: behavioral-report
          path: reports/behavioral/

  business-validation:
    name: İş Amacı Doğrulama
    needs: behavioral-validation
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: KPI testleri
        run: pytest tests/business/ -v
      - name: Performans kontrol
        run: pytest tests/performance/ -v

  ship-gate:
    name: Ship Kapısı
    needs: [technical-validation, behavioral-validation, business-validation]
    runs-on: ubuntu-latest
    steps:
      - name: Tüm kapılar geçildi
        run: echo "✅ Tüm doğrulama katmanları pass — ship için hazır"
```

---

## 7. İnsan Rolü

Seviye 5'te insan, üretim döngüsünün içinde değildir. Ama bu "insan gerekmiyor" anlamına gelmez. İnsan rolü değişmiştir.

### 7.1 İnsanın Yaptığı Şeyler

**1. İş amacı tanımlamak**
Bu en kritik görevdir. "Ne üretilmeli?" sorusunun cevabı AI'a devre dışı bırakılamaz. Bu karar insan değerlendirmesi, kullanıcı anlayışı ve iş yargısı gerektirir.

**2. Doğrulama çerçevesini tasarlamak**
"Başarılı" ne demektir? Hangi senaryolar geçmeli? Hangi KPI'lar karşılanmalı? Bu soruların cevapları insan tarafından tanımlanır.

**3. Sonucu yargılamak**
Pipeline çalıştı, tüm testler pass oldu. Ama doğru şey mi üretildi? Bu yargıyı insan verir.

**4. Sınır kararları vermek**
Mimari yönlenme, yeni bağımlılık, güvenlik kararları, breaking change — bunlar insan kararıdır.

**5. Sistemi geliştirmek**
Doğrulama çerçevesini iyileştirmek, pipeline'ı optimize etmek, yeni agent rolleri tanımlamak — bunlar sürekli insan çabasıdır.

### 7.2 İnsanın Yapmadığı Şeyler

Seviye 5'te şunları yapmıyorsun:

- Kod yazmıyorsun
- Diff okumuyorsun
- Unit test yazmıyorsun
- Commit mesajı yazmıyorsun
- PR açmıyorsun

### 7.3 Müdahale Protokolü

Pipeline bir sorunla karşılaştığında insan müdahalesi gerekir. Bu müdahalenin nasıl yapılacağı net olmalı:

```markdown
# Müdahale Protokolü

## Pipeline Durduğunda

1. Neden durduğunu oku (pipeline raporu)
2. Kök nedeni sınıflandır:
   - Spec belirsizliği → Spec'i güncelle, tekrar başlat
   - Mimari karar gerekiyor → Kararı ver, docs/decisions'a yaz
   - Teknik blokaj → Architect agent'a danış
   - Güvenlik endişesi → Kendi incele, kararı ver

3. Müdahale et, sonra: /factory [aynı task dosyası]

## Sık Tekrarlayan Müdahaleler Nereye Gidiyor?

Aynı müdahaleyi 3 kez yaptıysan, bu CLAUDE.md veya
pipeline konfigürasyonuna eklenmeli demektir.
Tekrarlayan insan kararları sisteme öğretilmeli.
```

### 7.4 "Sonucu Yargılama" Nedir

Tüm testler pass olabilir ama ürün yanlış şeyi yapıyor olabilir. Bu en ince ve en önemli insan görevidir.

**Kontrol soruları:**

- Kullanıcı gerçekten bu şekilde kullanacak mı?
- Senaryo doğru mu, yoksa senaryo mu yanlış yazıldı?
- Başarı kriteri gerçek iş hedefini yansıtıyor mu?
- Pipeline'ın göremediği bir kör nokta var mı?

Bu sorular için ürünü çalıştır, senaryoları gözlemle, sonucu hisset.

---

## 8. Kalite ve Güven Sistemi

### 8.1 Güven Piramidi

```
              ┌────────────────────┐
              │  İş Amacı Yargısı  │  ← İnsan
              └────────────────────┘
           ┌──────────────────────────┐
           │  Davranışsal Senaryolar  │  ← Otonom
           └──────────────────────────┘
        ┌──────────────────────────────────┐
        │   Integration + Unit Testler     │  ← Otonom
        └──────────────────────────────────┘
     ┌──────────────────────────────────────────┐
     │    Lint + Type Check + Coverage           │  ← Otonom
     └──────────────────────────────────────────┘
```

Piramit ne kadar genişse — yani her katmanda ne kadar çok test varsa — insan yargısının alanı o kadar küçülür ve güvenilir olur.

### 8.2 Doğrulama Açıklarını Kapatmak

Üretimde bir hata çıktığında şu soruyu sor: "Hangi doğrulama katmanı bu hatayı yakalamalıydı?"

Eğer cevap "hiçbirisi" ise, o katmanı ekle:

```
Üretim hatası → Köken analiz → Eksik test/senaryo tespit →
Doğrulama çerçevesine ekle → Bir daha bu hatayı görmezsin
```

Bu döngü Seviye 5'teki sürekli iyileştirme mekanizmasıdır.

### 8.3 Kalite Metrikleri

Seviye 5'te kaliteyi şu metriklerle ölçersin:

| Metrik                         | Seviye 5 Hedefi     | Nasıl Ölçülür          |
| ------------------------------ | ------------------- | ---------------------- |
| Test coverage                  | %85+                | CI raporu              |
| Davranışsal senaryo pass oranı | %100                | Behavioral test raporu |
| KPI pass oranı                 | %100                | Business test raporu   |
| Pipeline başarı oranı          | %80+ (ilk denemede) | Pipeline log           |
| İnsan müdahale sıklığı         | Azalıyor            | Haftalık pipeline log  |
| Üretim hata oranı              | Azalıyor            | Monitoring             |

**En önemli trend:** İnsan müdahale sıklığı zamanla azalmalı. Artıyorsa doğrulama çerçevesinde veya spec kalitesinde sorun var.

---

## 9. Maliyet, Hız ve Ölçek Yönetimi

### 9.1 Model Seçimi — Seviye 5 Versiyonu

Seviye 5'te birden fazla agent çalışıyor. Her agent için doğru model seçimi maliyet farkını katlar.

| Agent          | Model             | Gerekçe                                  |
| -------------- | ----------------- | ---------------------------------------- |
| Architect      | claude-opus-4-5   | Mimari kararlar yüksek kalite gerektirir |
| Implementer    | claude-sonnet-4-6 | Kalite-maliyet dengesi                   |
| Reviewer       | claude-haiku-4-5  | Hızlı, düşük maliyet                     |
| Validator      | claude-haiku-4-5  | Rutin kontrol, hız önemli                |
| Doküman yazımı | claude-haiku-4-5  | Düşük karmaşıklık                        |

### 9.2 Pipeline Maliyet Optimizasyonu

**Erken çıkış:** Reviewer BLOCKER bulursa implementer'a geri dön, validator'a gitme. Validator pahalıdır — gereksiz çalıştırma.

```yaml
# pipeline konfigürasyonu
reviewer_gate:
  on_blocker: "return_to_implementer" # validator'ı atla
  on_warning: "continue_to_validator"
  on_clean: "continue_to_validator"
```

**Cache kullanımı:** Değişmeyen dokümanları (CLAUDE.md, mimari kararlar) her agent çalışmasında yeniden okutma — cache'ten sun.

**Paralel validation:** Teknik, davranışsal ve iş amacı doğrulama katmanları birbirinden bağımsızsa paralel çalıştır.

### 9.3 Ölçek: Küçük Takımla Büyük Çıktı

Seviye 5'in temel ekonomik tezi: birkaç kişi, büyük çıktı üretebilir.

StrongDM örneği: 3 mühendis, tüm yazılım fabrikasını yönetiyor.

Bu ölçeği mümkün kılan şey:

- Doğrulama çerçevesi ne kadar sağlamsa, insan ne kadar az müdahale eder
- İnsan müdahalesi azaldıkça paralellik artar
- Paralellik arttıkça çıktı büyür

**Ölçek formülü:**

```
Çıktı = (Agent Sayısı × Paralel Görevler) / İnsan Müdahale Süresi
```

İnsan müdahale süresini minimize etmek = doğrulama çerçevesini güçlendirmek.

---

## 10. Başarısızlık Modları ve Kurtarma

### 10.1 Başarısızlık Modu: Halüsinasyon Birikimi

**Belirti:** Her agent kendi doğru kararını verdi, ama birleştiğinde tutarsız bir sistem ortaya çıktı. Teknik testler pass, ama davranış yanlış.

**Kök neden:** Agentlar arası bağlam tutarsızlığı. Architect bir şey kararlaştırdı, implementer farklı anladı.

**Kurtarma:**

```
1. Davranışsal senaryo hangisi fail oluyor? Tespit et.
2. Architect agent'ın kararıyla implementasyonu karşılaştır.
3. Bağlam kopuğu nerede? ADR dosyasında eksik mi?
4. Eksik bağlamı CLAUDE.md veya ilgili ADR'a ekle.
5. O feature'ı sıfırdan /factory ile çalıştır.
```

**Önlem:** Architect agent her kararı ADR dosyasına yazmalı. Implementer agent her session başında ilgili ADR'ları okumalı.

---

### 10.2 Başarısızlık Modu: Doğrulama Çerçevesi Kör Noktaları

**Belirti:** Tüm testler pass, üretimde gerçek kullanıcılardan şikayet geliyor.

**Kök neden:** Doğrulama çerçevesi gerçek kullanıcı davranışını tam yansıtmıyor. Yazılan senaryolar ideal kullanıcı için, gerçek kullanıcı farklı davranıyor.

**Kurtarma:**

```
1. Şikayetin tam senaryosunu yaz (Gherkin formatında)
2. tests/behavioral/'a ekle — şimdi fail oluyor
3. AI sistemi bu senaryoyu geçecek şekilde düzelt
4. Doğrulama çerçevesini güncelle
```

**Önlem:** Senaryoları gerçek kullanıcı gözlemiyle zenginleştir. Her kullanıcı şikayeti yeni bir senaryo kaynağıdır.

---

### 10.3 Başarısızlık Modu: Sonsuz Retry Döngüsü

**Belirti:** Pipeline reviewer veya validator fail, implementer düzeltiyor, tekrar fail, tekrar düzeltiyor. Döngü kırılmıyor.

**Kök neden:** İş amacı spec'i yetersiz. AI sistemi doğru hedefi görmüyor.

**Kurtarma:**

```
1. Pipeline'ı durdur (3 denemeden önce dur)
2. Spec'i aç — hangi kabul kriteri sürekli fail oluyor?
3. O kriterin belirsiz veya çelişkili olup olmadığını kontrol et
4. Spec'i netleştir
5. Sıfırdan /factory çalıştır
```

**Önlem:** Executive spec şablonunu eksiksiz doldur. Özellikle "Kısıtlar" ve "Kapsam Dışı" bölümleri atlama.

---

### 10.4 Başarısızlık Modu: Doğrulama Çöküşü

**Belirti:** Testler pass oluyor ama gerçekte hiçbir şeyi test etmiyor. Coverage yüksek ama davranış yanlış. (Seviye 4'teki yalancı pozitif sorunu, Seviye 5'te daha büyük ölçekte.)

**Kurtarma:**

```
1. En kritik davranışsal senaryoyu al
2. İlgili implementasyonu kasıtlı olarak boz
3. Senaryo fail olmalı — olmuyor mu? Senaryo yanlış yazılmış
4. Tüm kritik senaryolar için bu testi uygula
5. Fail olmayan senaryolar doğrulama çerçevesinden çıkar, yeniden yaz
```

---

### 10.5 Başarısızlık Modu: Mimari Sürüklenme

**Belirti:** Zamanla kod tabanında birbiriyle çelişen pattern'lar biriküyor. Bir yerinde A yaklaşımı, başka yerinde B yaklaşımı.

**Kök neden:** Architect agent kararları kalıcı olarak kayıt edilmemiş. Yeni session'larda eski kararlar bilinmiyor.

**Kurtarma:**

```
1. Mevcut pattern'ları tara: "kod tabanındaki tüm farklı
   pattern'ları listele, çelişkiler nerede?"
2. Hangi pattern'ın doğru olduğuna karar ver
3. ADR'a yaz
4. CLAUDE.md'ye ekle
5. Refactor task'ı: tutarsız kısımları düzelt
```

**Önlem:** Her mimari karar mutlaka `docs/decisions/`'a yazılmalı. CLAUDE.md "Mimari Kararlar" bölümü ADR'ları referans göstermeli.

---

## 11. Seviye 5'in Tuzakları

### 11.1 Tuzak: Doğrulama Yanılsaması

**Belirti:** "Tüm testler pass, sorun yok" deyip ürünü hiç çalıştırmıyorsun.

**Gerçek:** Testler doğrulama çerçevesinin sınırları içinde doğru olduğunu gösterir. Çerçeve dışında ne olduğunu bilmiyorsun.

**Çözüm:** Periyodik olarak ürünü gerçek kullanıcı gözüyle değerlendir. Her sprint'te en az bir kez: "Gerçek bir kullanıcı gibi sistemi kullan."

---

### 11.2 Tuzak: Anlama Erozyonu

**Belirti:** Sistemin kritik bölümlerini artık anlamıyorsun. Bir şeyler ters gittiğinde ne yapacağını bilmiyorsun.

**Gerçek:** Seviye 5 kodu okumayı değil, kodu yazma ve rutin review görevini ortadan kaldırır. Sistemin nasıl çalıştığını anlamak hâlâ zorunludur.

**Çözüm:**

- Her sprint'te sistemin bir kritik bölümünü oku ve anla
- Mimari kararları sadece kayıt etme, neden alındığını içselleştir
- "Bu nasıl çalışıyor?" sorusunu periyodik olarak sor

---

### 11.3 Tuzak: Spec Tembelliği

**Belirti:** Doğrulama sistemi güçlendikçe spec'e daha az zaman harcıyorsun. "Sistem halleder" diye düşünüyorsun.

**Gerçek:** Seviye 5'te spec kalitesi daha da kritiktir. Kötü spec → kötü iş amacı tanımı → tüm doğrulama sistemi yanlış şeyi doğruluyor.

**Çözüm:** Executive spec kalite kontrol listesini (5 soru) asla atla. İyi spec = iyi fabrika çıktısı.

---

### 11.4 Tuzak: İnsan Rolünü Unutmak

**Belirti:** Pipeline otomasyona tam geçince, sen "ne yapacaksın artık?" sorusuna cevap bulamıyorsun.

**Gerçek:** Seviye 5'te insan rolü azalmaz — değişir. Daha az teknik, daha fazla stratejik.

**İnsanın Seviye 5'teki asıl işi:**

- Doğru iş sorunlarını tanımlamak
- Doğrulama çerçevesini gerçek kullanıcı ihtiyaçlarıyla zenginleştirmek
- Sistemin neyi üretmesi gerektiğine karar vermek
- Pipeline'ın göremediği kör noktaları görmek

---

### 11.5 Tuzak: Güvenlik Körlüğü

**Belirti:** Pipeline tüm doğrulamaları geçiyor ama güvenlik açıkları üretimde tespit ediliyor.

**Gerçek:** Otomatik güvenlik taramaları bilinen açıkları yakalar. Uygulama mantığına özgü güvenlik açıkları çoğunlukla senaryo tabanında tespit edilmez.

**Çözüm:**

- Güvenlik senaryolarını düzenli güncelle
- Periyodik penetrasyon testi (manuel veya araç)
- Güvenlik kararlarını (auth, ödeme, PII) insan müdahalesi gerektiren lista tut

---

## 12. Seviye 5 Olgunluk Kontrol Listesi

### Altyapı

- [ ] Seviye 4 altyapısı tam çalışıyor (test suite, reviewer agent, CI/CD)
- [ ] Architect, implementer, reviewer, validator agent'lar tanımlı
- [ ] `/factory` pipeline komutu çalışıyor
- [ ] Pipeline konfigürasyonu (retry politikası, müdahale koşulları) tanımlı
- [ ] Paralel agent çalışması uygulanıyor

### Doğrulama Çerçevesi

- [ ] Davranışsal senaryo sistemi kurulu (Gherkin veya eşdeğeri)
- [ ] İş amacı doğrulama testleri (KPI) var
- [ ] Üç katmanlı doğrulama CI'da çalışıyor
- [ ] Coverage %85+ ve artıyor
- [ ] Yalancı pozitif test yok (kontrol edildi)
- [ ] Her üretim hatası yeni senaryo olarak eklendi

### Spec Sistemi

- [ ] Executive spec şablonu kullanılıyor
- [ ] Spec'te teknik detay yok — iş amacı dili var
- [ ] 5 soruluk kalite kontrol listesi uygulanıyor
- [ ] ADR sistemi aktif — tüm mimari kararlar kayıt altında

### Pipeline Sağlığı

- [ ] Pipeline ilk denemede %80+ başarı oranı
- [ ] İnsan müdahale sıklığı son 30 günde azaldı
- [ ] Aynı müdahale 3 kez tekrarlandıysa sisteme öğretildi
- [ ] Tekrarlayan BLOCKER türleri CLAUDE.md'ye eklendi

### İnsan Rolü

- [ ] "İş amacı tanımı" ve "sonuç yargısı" rolleri netleşti
- [ ] Müdahale protokolü tanımlı ve uygulanıyor
- [ ] Ürün periyodik olarak gerçek kullanıcı gözüyle değerlendiriliyor
- [ ] Sistemin kritik bölümleri anlaşılıyor (anlama erozyonu yok)

### Kırmızı Bayraklar (Henüz Seviye 4'tesin)

- Pipeline %50'den az ilk deneme başarısı → Spec kalitesini artır
- İnsan müdahalesi artıyor, azalmıyor → Doğrulama çerçevesi yetersiz
- Davranışsal senaryolar yok → Kurulmadan Seviye 5 mümkün değil
- Coverage %85 altında → Seviye 4 altyapısını tamamla

### Kırmızı Bayraklar (Seviye 5'te Sorun Var)

- Üretimde tekrarlayan hatalar → Doğrulama çerçevesine ekle
- "Sistem nasıl çalışıyor?" sorusuna cevap veremiyorsun → Anlama erozyonu
- Spec yazmak giderek kısalıyor → Spec tembelliği tuzağı
- Güvenlik olayları → Güvenlik senaryolarını güncelle

---

## Kapanış Notu

Seviye 5 bir hedef değil, bir olgunluk durumudur. Oraya "geçmezsin" — zamanla, doğrulama çerçeven güçlendikçe, pipeline güvenilirliği arttıkça, insan müdahale sıklığın azaldıkça oraya **evrilirsin**.

Shapiro'nun Dark Factory metaforu şunu söylüyor: fabrikanın ışıkları kapalı çünkü robotların ışığa ihtiyacı yok. Sen fabrikayı inşa eden, tasarlayan, neyin üretileceğine karar veren kişisin. Fabrika karanlıkta çalışırken sen bir sonraki fabrikanın planını çiziyorsun.

Asıl soru artık "nasıl implement edilir?" değil: **"Ne var olmalı?"**

---

_Dan Shapiro'nun "5 Levels" çerçevesi baz alınarak hazırlanmıştır._
_Seviye 3 ve Seviye 4 kılavuzlarıyla birlikte üçlü seri oluşturur._
_Versiyon 1.0_
