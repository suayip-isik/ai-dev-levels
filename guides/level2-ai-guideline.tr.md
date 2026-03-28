# Seviye 2 AI Destekli Geliştirme Kılavuzu

### Spicy Autocomplete'ten Junior Geliştirici Ortaklığına

> **Bu kılavuz, Dan Shapiro'nun 5 Seviye serisinin bir parçasıdır.**
> Diğer kılavuzlarla birlikte okunmak üzere tasarlanmıştır.
>
> **Seviye 2'nin özü:** AI artık satır tamamlamıyor —
> senin yerine düşünüyor. Sen hâlâ her satırı yazıyor gibi
> hissediyorsun, ama aslında AI ile birlikte yazıyorsun.
> Rol değişmedi, hız değişti.

---

## Bu Seri Hakkında

| Kılavuz                                                  | Seviye       | Rol                    | Bottleneck        |
| -------------------------------------------------------- | ------------ | ---------------------- | ----------------- |
| **Bu kılavuz**                                           | **Seviye 2** | **Geliştirici + AI**   | **Yazma hızı**    |
| [Seviye 3 Kılavuzu](../guides/level3-ai-guideline.tr.md) | Seviye 3     | Geliştirici → Yönetici | Review kapasitesi |
| [Seviye 4 Kılavuzu](../guides/level4-ai-guideline.tr.md) | Seviye 4     | Yönetici → PM          | Spec netliği      |
| [Seviye 5 Kılavuzu](../guides/level5-ai-guideline.tr.md) | Seviye 5     | PM → Executive         | Doğrulama sistemi |

---

## Nerede Duruyorsun?

**Seviye 2'desin eğer:**

- Cursor, Claude veya GitHub Copilot'u aktif kullanıyorsun
- AI'ın önerilerini sık sık kabul ediyorsun ama her satırı sen yönlendiriyorsun
- AI olmadan da aynı şeyi yapabilirsin — sadece daha yavaş
- "AI bana yardım ediyor" diyorsun, "AI yazıyor" değil

**Seviye 1'den geliyorsun eğer:**

- Şimdiye kadar AI'ı arama motoru gibi kullandın
- Bazen AI'dan kod snippet'i alıp yapıştırdın
- AI'ın önerilerini çoğunlukla reddettin veya küçük düzeltmelerle kabul ettin

**Seviye 3'e geçmeye hazırsın eğer:**

- AI'a tek satır değil, tüm fonksiyon yazdırabiliyorsun
- AI'ın ürettiği kodu okuyup anlıyorsun, satır satır izlemiyorsun
- "AI yanlış yazdı" yerine "AI'ya yanlış anlattım" demeye başladın
- Büyük bir özelliği parçalara bölebiliyorsun

---

## İçindekiler

1. [Zihin Modu: Seviye 2 Nasıl Düşünür](#1-zihin-modu)
2. [Araç Seçimi ve Kurulum](#2-araç-seçimi-ve-kurulum)
3. [Temel Kullanım Kalıpları](#3-temel-kullanım-kalıpları)
4. [Bağlam Yönetimi](#4-bağlam-yönetimi)
5. [Kod Tamamlama ve İnline Üretim](#5-kod-tamamlama-ve-inline-üretim)
6. [Chat Tabanlı Geliştirme](#6-chat-tabanlı-geliştirme)
7. [Hata Ayıklama ve Debug](#7-hata-ayıklama-ve-debug)
8. [Refactor ve İyileştirme](#8-refactor-ve-iyileştirme)
9. [AI ile Etkili İletişim](#9-ai-ile-etkili-iletişim)
10. [Seviye 2'nin Tuzakları](#10-seviye-2nin-tuzakları)
11. [Başarısızlık Modları ve Kurtarma](#11-başarısızlık-modları-ve-kurtarma)
12. [Seviye 3'e Geçiş Hazırlığı](#12-seviye-3e-geçiş-hazırlığı)
13. [Seviye 2 Olgunluk Kontrol Listesi](#13-seviye-2-olgunluk-kontrol-listesi)

---

## 1. Zihin Modu

### Seviye 1'den Seviye 2'ye Geçişin Özü

Seviye 1'de AI bir araçtı — ihtiyaç duyunca başvurduğun, sonra kapattığın.
Seviye 2'de AI bir ortak — her zaman açık, her zaman düşünen.

|                          | Seviye 1             | Seviye 2                         |
| ------------------------ | -------------------- | -------------------------------- |
| **AI ne zaman açık**     | İhtiyaç duyunca      | Her zaman                        |
| **Ne için kullanılır**   | Arama, snippet       | Birlikte yazma                   |
| **Direktif tarzı**       | "Şu regex ne demek?" | "Bu fonksiyonu birlikte yazalım" |
| **Kodu kim yazar**       | Sen                  | Sen + AI, birlikte               |
| **AI öneri kabul oranı** | Düşük                | Yüksek                           |
| **Kod sahipliği**        | Tamamen seninki      | Ortak üretim                     |

### Seviye 2'nin Temel Gerçeği

Seviye 2'de hız kazancı gerçektir — ama neden kazandığını doğru anlamak önemlidir.

```
┌──────────────────────────────────────────────────┐
│             SEVİYE 2 DENKLEMİ                    │
│                                                  │
│   Sen Yönlendir  +  AI Tamamlasın  =  Hız        │
│                                                  │
│   Yönlendirme olmadan AI rastgele üretir.        │
│   Kontrol kaybetmeden hız kazanırsın.            │
└──────────────────────────────────────────────────┘
```

**Hız nereden geliyor?**

- Boilerplate kodu artık yazmıyorsun
- Syntax'ı hatırlamak için durmuyorsun
- Tekrarlayan pattern'ları bir kez gösterip devamını AI'a bırakıyorsun
- Test ve dokümantasyon için zaman harcamıyorsun

**Hız nereden gelmiyor?**

- Düşünme sürecin hızlanmadı — bu Seviye 2'de değişmez
- Mimari kararlar hâlâ sana ait
- Kod doğruluğunu kontrol etmek hâlâ sana ait

### Shapiro'nun Uyarısı

Shapiro'nun çerçevesindeki en kritik noktalardan biri Seviye 2 için söylediğidir:

> _"Çoğu 'AI-native' geliştirici burada. Ve burada bitirdiklerini sanıyorlar. Bitirmediler."_

Seviye 2 iyi hissettiriyor. Hızlanıyorsun, verimlisin, "AI kullanıyorum" diyebiliyorsun. Bu his yanıltıcıdır — çünkü gerçek kazanım Seviye 3 ve ötesindedir. Seviye 2, geçiş noktasıdır; son durak değil.

---

## 2. Araç Seçimi ve Kurulum

### 2.1 Seviye 2 İçin Doğru Araç

Tüm AI kodlama araçları Seviye 2 için aynı değildir. İki temel kategori vardır:

**Satır tamamlama araçları (Seviye 1-2 arası):**

- GitHub Copilot (temel mod)
- Tabnine
- Codeium

Bu araçlar yazdıkça tamamlar. Seviye 2 için kullanılabilir ama sınırlıdır.

**Chat + tamamlama araçları (Seviye 2 için ideal):**

- Cursor
- Windsurf
- Claude (web/API) + herhangi bir editör
- GitHub Copilot Chat

Bu araçlar hem satır tamamlar hem de sohbet ederek büyük bloklar üretir. Seviye 2'nin tam potansiyelini bunlarla elde edersin.

**Öneri:** Cursor veya Windsurf ile başla. Her ikisi de chat + tamamlama + dosya bazında anlayışı tek arayüzde sunuyor.

### 2.2 Cursor Kurulumu

```bash
# cursor.com'dan indir ve kur

# İlk açılışta:
# 1. OpenAI veya Anthropic API key gir (veya Cursor Pro'ya abone ol)
# 2. VS Code ayarlarını import et (varsa)
# 3. Tercih ettiğin modeli seç: claude-sonnet-4-6 önerilir
```

**Cursor'da temel kısayollar:**

| Kısayol                        | İşlev                                          |
| ------------------------------ | ---------------------------------------------- |
| `Tab`                          | Satır tamamlamayı kabul et                     |
| `Esc`                          | Tamamlamayı reddet                             |
| `Ctrl+K` (Win) / `Cmd+K` (Mac) | Inline düzenleme — seçili kodu AI ile değiştir |
| `Ctrl+L` / `Cmd+L`             | Chat panelini aç                               |
| `Ctrl+I` / `Cmd+I`             | Composer — çok dosyalı değişiklik              |
| `@` (chat içinde)              | Dosya, klasör veya dokümana referans ver       |

### 2.3 GitHub Copilot Kurulumu

```bash
# VS Code eklentisini yükle
code --install-extension GitHub.copilot
code --install-extension GitHub.copilot-chat

# Oturum aç
# VS Code komut paleti → "GitHub Copilot: Sign In"
```

**Copilot Chat kısayolları:**

| Kısayol            | İşlev                             |
| ------------------ | --------------------------------- |
| `Ctrl+I` / `Cmd+I` | Inline chat — seçili kod üzerinde |
| `Ctrl+Shift+I`     | Chat paneli                       |
| `/explain`         | Seçili kodu açıkla                |
| `/fix`             | Hatayı düzelt                     |
| `/tests`           | Test yaz                          |
| `/doc`             | Dokümantasyon yaz                 |

### 2.4 Temel Yapılandırma

AI aracını kullanmadan önce şu yapılandırmaları yap. Bu adımlar Seviye 2'nin kalitesini direkt etkiler:

**Editörde dosya dışlama:**

```
# .gitignore ve .cursorignore / .copilotignore
.env
.env.local
*.secret
credentials/
```

AI'ın hassas dosyalara erişimini engelle.

**Proje bazında AI direktifi:**
Seviye 2'de CLAUDE.md gibi formal bir dosyaya gerek yok ama bir `.cursorrules` veya `copilot-instructions.md` dosyası oluşturmak bile output kalitesini artırır:

```markdown
# .cursorrules (Cursor için) veya

# .github/copilot-instructions.md (Copilot için)

Bu proje [Python/TypeScript/vb.] kullanıyor.
Kod stili: [snake_case/camelCase]
Test framework: [pytest/Jest/vb.]
Her fonksiyon için kısa yorum satırı yaz.
Hata durumlarını sessizce yutma.
```

**`.cursorrules`'dan CLAUDE.md'ye giden yol:**
Bu dosya, her seviyeyle büyüyen bir pratiğin tohumudur. Seviye 3'te `CLAUDE.md` haline gelir — aynı fikir, ama proje kökünde ve mimari kararlar, dosya kuralları, review kurallarını kapsayacak şekilde genişletilmiş. Seviye 3'ü beklemeye gerek yok. AI'ın beklentini karşılamayan bir çıktı ürettiğinde bir kural ekle; direktif dosyan, daha önce düzelttiğin şeylerin hafızasıdır.

---

## 3. Temel Kullanım Kalıpları

Seviye 2'de AI'ı ne için, nasıl kullandığın verimliliğini belirler. Şu beş temel kalıp Seviye 2'nin omurgasını oluşturur.

### 3.1 Kalıp 1: Boilerplate Üretimi

En basit ve en hızlı kazanç. Tekrarlayan yapıları AI'a yaz:

```python
# Sen yaz:
# FastAPI endpoint for creating a user

# AI tamamlar:
@router.post("/users", response_model=UserResponse, status_code=201)
async def create_user(
    user_data: UserCreate,
    db: AsyncSession = Depends(get_db)
) -> UserResponse:
    """Yeni kullanıcı oluştur."""
    existing = await user_repo.get_by_email(db, user_data.email)
    if existing:
        raise HTTPException(status_code=409, detail="Email already exists")
    user = await user_repo.create(db, user_data)
    return UserResponse.from_orm(user)
```

**Ne zaman kullan:** Her yeni endpoint, model, component, servis dosyası açarken.

### 3.2 Kalıp 2: Pattern Devamı

Bir şeyi bir kez yaz, AI devamını getirir:

```python
# Sen yazdın:
def validate_email(email: str) -> bool:
    """Email formatını doğrula."""
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return bool(re.match(pattern, email))

def validate_phone(phone: str) -> bool:
    # AI buradan devam eder — aynı pattern'ı takip ederek
```

**Ne zaman kullan:** Seriler halinde benzer fonksiyonlar yazarken, bir dosyaya birden fazla aynı tür şey eklerken.

### 3.3 Kalıp 3: Dönüşüm

Mevcut bir şeyi başka bir forma çevir:

```
# Chat'te:
"Bu Python fonksiyonunu async hale getir:
[fonksiyon kodu]"

"Bu REST endpoint'i GraphQL resolver'a dönüştür"

"Bu class-based component'i functional component'e dönüştür"
```

**Ne zaman kullan:** Migrasyon işlemlerinde, format değiştirirken, framework değiştirirken.

### 3.4 Kalıp 4: Tamamlama ve Genişletme

Yarım bıraktığın bir şeyi AI tamamlasın:

```typescript
// Sen başladın:
interface UserProfile {
  id: string;
  email: string;
  // AI devam eder: createdAt, updatedAt, role, displayName vb.
}

// Veya chat'te:
("Bu interface'e CRUD operasyonları için gerekli tüm alanları ekle");
```

### 3.5 Kalıp 5: Açıklama ve Anlama

Anlamadığın kodu AI'a açıklat:

```
"Bu regex ne yapıyor: /^(?=.*[A-Z])(?=.*[0-9]).{8,}$/"

"Bu SQL sorgusunu plain English'e çevir"

"Bu fonksiyonun zaman karmaşıklığını analiz et"
```

**Ne zaman kullan:** Karşılaştığın yabancı kod, kütüphane, veya pattern'ı anlamak için.

---

## 4. Bağlam Yönetimi

Seviye 2'de AI'ın en önemli kısıtı: ne kadar bağlam varsa o kadar iyi çalışır. Bağlamı iyi yönetmek, Seviye 2'deki en kritik beceridir.

### 4.1 Bağlam Nedir

AI her mesajı bağımsız değerlendirmez — önceki mesajlar, açık dosyalar, ve verilen referanslar onun "bağlamı"dır. Bu bağlam ne kadar zenginse output o kadar isabetli olur.

```
Az bağlam:
"Bir validation fonksiyonu yaz"
→ AI genel bir şey üretir, projeyle alakasız olabilir

Zengin bağlam:
"Bu projedeki User modelini (src/models/user.py) ve
mevcut validate_email fonksiyonunu (src/utils/validators.py)
incele. Aynı pattern'ı kullanarak validate_username fonksiyonu yaz.
Username: 3-30 karakter, sadece harf/rakam/alt çizgi."
→ AI projeye uygun, tutarlı bir şey üretir
```

### 4.2 Cursor'da Bağlam Verme

Cursor'da `@` sembolü bağlam eklemenin en hızlı yoludur:

```
# Chat'te:
"@user_service.py dosyasını incele, aynı pattern'ı kullanarak
order_service.py dosyasına create_order fonksiyonu ekle"

"@src/models/ klasörüne bak, yeni bir Payment modeli yaz"

"@README.md dosyasına göre projeyi tanı, sonra şunu yap..."
```

**Bağlam türleri:**

| Sembol      | Ne Ekler                             |
| ----------- | ------------------------------------ |
| `@dosya.py` | Belirli bir dosyanın içeriği         |
| `@klasor/`  | Klasördeki tüm dosyalar              |
| `@web`      | Web'den arama sonucu                 |
| `#codebase` | Tüm proje (dikkatli kullan — pahalı) |

### 4.3 Bağlam Miktarını Dengeleme

Çok az bağlam → AI projeye uymayan şey üretir
Çok fazla bağlam → Yavaş, pahalı, AI odaklanır

**Pratik kural:** İlgili 1-3 dosyayı bağlam olarak ver. Tüm projeyi verme.

### 4.4 Oturum Başında Bağlam Kurma

Uzun bir çalışma seansına başlarken AI'ı projeye oriente et:

```
"Şu an [proje adı] üzerinde çalışıyorum.
Stack: [Python/FastAPI veya TypeScript/Next.js vb.]
Şu an ne yapıyorum: [kısa açıklama]
İlgili dosyalar: @ilgili_dosya.py

[Görev]"
```

Bu 3-4 satır, tüm seansın kalitesini artırır.

---

## 5. Kod Tamamlama ve Inline Üretim

### 5.1 Satır Tamamlamayı Verimli Kullanmak

Satır tamamlama en basit Seviye 2 özelliğidir ama doğru kullanılmazsa zaman kaybına dönüşür.

**Tamamlamayı kabul etme kararı:**

Tamamlamayı _hemen_ kabul etme. Okuyup karar ver:

```
✅ Kabul et:
- Ne yapacağını bildiğin bir şeyi doğru üretiyor
- Projenin geri kalanıyla tutarlı
- Güvenlik açığı veya hata yok

❌ Reddet:
- Yanlış bir şey yapıyor
- Projeye uymayan pattern kullanıyor
- Anlamadığın bir şey üretiyor (önce anla, sonra karar ver)
```

**Kısmen kabul etme:**

Cursor'da `Ctrl+→` (kelime kelime kabul) ile tamamlamanın bir bölümünü alabilirsin. Önerinin başı doğru ama sonu yanlışsa bütünü reddetmek zorunda değilsin.

### 5.2 Inline Düzenleme (Cmd+K / Ctrl+K)

Seçili kodu doğrudan AI ile dönüştür — chat'e geçmeden:

```python
# Şu kodu seç:
for i in range(len(items)):
    process(items[i])

# Cmd+K → "Bu döngüyü Pythonic yap"
# AI dönüştürür:
for item in items:
    process(item)
```

**Güçlü kullanım alanları:**

```
# Seçili kod üzerinde:
"Bu fonksiyona type hints ekle"
"Bu bloğu try-except ile sar"
"Bu SQL sorgusunu parametreli hale getir"
"Türkçe yorumları İngilizce'ye çevir"
"Bu kodu daha okunabilir hale getir"
```

### 5.3 Çok Satırlı Inline Üretim

Cursor'un Composer özelliği (Cmd+I) ile çok dosyalı değişiklik:

```
# Composer'da:
"src/models/order.py dosyasına Order modeli ekle.
src/repositories/order_repo.py oluştur, CRUD operasyonlarıyla.
Mevcut user_repo.py ile aynı pattern'ı kullan."
```

Bu tek komutla iki dosyada değişiklik yapılır — ama her ikisini de review et.

---

## 6. Chat Tabanlı Geliştirme

Chat, Seviye 2'de inline tamamlamadan daha güçlü bir araçtır. Bağlamı daha zengin, direktifi daha esnek.

### 6.1 Chat Kullanım Zamanları

| Inline tamamlama           | Chat                         |
| -------------------------- | ---------------------------- |
| Kısa tamamlamalar          | Yeni fonksiyon/sınıf üretimi |
| Tahmin edilebilir devamlar | Karmaşık açıklamalar         |
| Pattern takibi             | Birden fazla dosya ilgili    |
| Hız öncelikli              | Kalite öncelikli             |

### 6.2 Etkili Chat Mesajı Formatı

```
[Bağlam] + [Ne istiyorsun] + [Kısıtlar]
```

**Örnekler:**

```
# Zayıf:
"Bir cache sistemi yaz"

# Güçlü:
"@config.py ve @database.py dosyalarına bak.
Redis kullanarak sorgu cache sistemi ekle.
Cache süresi: 5 dakika.
Sadece GET endpoint'lerini cache'le.
Mevcut dependency injection pattern'ını kullan."
```

```
# Zayıf:
"Bu kodu düzelt"

# Güçlü:
"@payment_service.py dosyasının 45-67. satırlarında
race condition riski var. Lock mekanizması ekle.
Mevcut async yapısını bozmadan."
```

### 6.3 Chat Geçmişini Kullanmak

Uzun bir chat seansında AI önceki mesajları hatırlar. Bunu avantaja çevir:

```
Mesaj 1: "User modelini incele @user.py"
Mesaj 2: "Şimdi bu modele subscription alanı ekle"  ← referans vermene gerek yok
Mesaj 3: "Subscription için validation fonksiyonu yaz" ← bağlam hâlâ var
```

Ama yeni bir konuya geçerken yeni chat aç — eski bağlam yeni konuyu karıştırır.

### 6.4 Slash Komutları

Cursor ve Copilot'ta slash komutları yaygın görevleri hızlandırır:

```
/explain   → Seçili kodu açıkla
/fix       → Hatayı düzelt
/tests     → Test yaz
/doc       → Dokümantasyon yaz
/optimize  → Performans iyileştir
```

---

## 7. Hata Ayıklama ve Debug

### 7.1 Hata Mesajını Doğru Sunmak

AI'a sadece hata mesajını vermek yeterli değildir. Şu formatı kullan:

```
Hata:
[tam hata mesajı ve stack trace]

Bağlam:
- Ne yapmaya çalışıyordum: [kısa açıklama]
- İlgili dosya: @ilgili_dosya.py
- Son değişiklik: [ne değiştirdin]

Ne istiyorum:
1. Hatanın nedenini açıkla
2. Düzeltme öner
```

**Stack trace'i kesmeme.** AI'a tam stack trace ver — hangi satırın hataya yol açtığını görmek için tüm trace gereklidir.

### 7.2 AI'ın Açıklayamadığı Hatalar

Bazı hata türleri AI için zordur çünkü çalışma zamanı bilgisi gerektirirler:

- Race condition ve timing sorunları
- Memory leak'ler
- Ortam farkından kaynaklanan hatalar (lokal vs. production)
- Veri tabanı durumuna bağlı hatalar

Bu durumlarda önce loglara bak, durumu topla:

```bash
# Logları incele
tail -100 logs/app.log | grep ERROR

# Çalışma zamanı durumunu gör
# Veritabanını sorgula
# Network trafiğini incele
```

Topladığın bilgiyi AI'a ver:

```
"Şu hata sadece şu koşulda oluşuyor: [koşul]
Log çıktısı: [log]
Veritabanı durumu o an: [durum]
Nedenini analiz et."
```

### 7.3 AI'ın Verdiği Düzeltmeyi Körce Uygulamama

AI bir düzeltme önerdi — uygulamadan önce şunu kontrol et:

```
□ Düzeltme mantıklı mı? (Anlıyor musun?)
□ Başka bir şeyi bozuyor mu?
□ Geçici bir patch mi, gerçek bir çözüm mü?
□ Benzer yerlerde de aynı sorun var mı?
```

Eğer AI'ın önerisini anlamıyorsan, uygulama — önce açıklat:

```
"Bu düzeltmeyi uygulamadan önce açıkla:
- Neden bu çözüm işe yarayacak?
- Önceki kodun sorunu tam olarak ne?"
```

### 7.4 Hata Çözme Döngüsü

```
Hata oluştu
     │
     ▼
AI'ya tam bağlamla ver
     │
     ▼
AI düzeltme önerdi
     │
     ▼
Düzeltmeyi anlıyor musun?
  ┌──┴──┐
 Evet   Hayır
  │       │
  ▼       ▼
Uygula  Açıklat, sonra uygula
  │
  ▼
Test et — düzeldi mi?
  ┌──┴──┐
 Evet   Hayır
  │       │
  ▼       ▼
Devam   Yeni bilgiyle tekrar ver
```

---

## 8. Refactor ve İyileştirme

### 8.1 Küçük Refactor'lar

Seviye 2'de refactor'ın en verimli kullanım alanı küçük, odaklı iyileştirmelerdir:

```python
# Seçili kodu işaret et, Cmd+K:
"Bu fonksiyonu DRY prensibine göre iyileştir"
"Bu if-else zincirini daha okunabilir yap"
"Bu magic number'ları sabit olarak tanımla"
"Bu döngüyü list comprehension'a çevir"
```

### 8.2 İsimlendirme İyileştirmesi

```
# Chat'te:
"@utils.py dosyasındaki fonksiyon isimlerini gözden geçir.
Ne yaptıklarını açık ifade eden isimler öner.
Değişiklik yapma — sadece önerileri listele."
```

AI önce liste sunsun, sen onaylayacaklarını seç, sonra uygulasın.

### 8.3 Dokümantasyon Ekleme

```
# Seçili fonksiyon üzerinde:
"Bu fonksiyona docstring ekle:
- Ne yapıyor
- Parametreler ve tipleri
- Return değeri
- Hata durumları"
```

### 8.4 Büyük Refactor'lardan Kaçın

Seviye 2'de büyük refactor işlemleri (tüm modülü yeniden yaz, mimariyi değiştir) risklidir. AI büyük değişikliği doğru başlatır ama yanlış yöne gidince geri dönmek zordur.

**Kural:** Seviye 2'de bir refactor 30 dakikadan uzun sürecekse, parçalara böl. Her parça ayrı onaylansın.

---

## 9. AI ile Etkili İletişim

Seviye 2'de AI'ın ne kadar iyi çalıştığını büyük ölçüde onunla nasıl konuştuğun belirler.

### 9.1 Netlik Piramidi

```
                ┌────────────┐
                │  Kısıtlar  │  ← En çok etkileyen
                └────────────┘
           ┌──────────────────────┐
           │  Beklenen çıktı      │
           └──────────────────────┘
      ┌──────────────────────────────┐
      │  Bağlam (dosya/proje/durum) │
      └──────────────────────────────┘
  ┌──────────────────────────────────────┐
  │  Ne istiyorsun (görev tanımı)        │
  └──────────────────────────────────────┘
```

Kısıtlar ne kadar net olursa output o kadar isabetli olur.

### 9.2 Kötü ve İyi Direktif Örnekleri

**Genel görev:**

```
❌ "Bir login sistemi yaz"

✅ "Email + şifre ile login endpoint'i yaz.
Başarılı girişte JWT token dönsün.
Şifreyi bcrypt ile karşılaştır.
Hatalı girişte 401 dönsün.
@auth_utils.py dosyasındaki mevcut JWT helper'ı kullan."
```

**Düzeltme:**

```
❌ "Bu kodu düzelt"

✅ "@payment.py dosyasının 34. satırında None check eksik.
amount parametresi None gelirse ValueError fırlat.
Sadece bu satırı düzelt."
```

**Açıklama:**

```
❌ "Bu ne yapıyor?"

✅ "Bu decorator'ın işlevini açıkla ve gerçek bir kullanım
örneği ver: @cache(ttl=300)"
```

### 9.3 Yinelemeli İyileştirme

AI ilk seferinde mükemmel üretmeyebilir. Yinelemeli iyileştirme yapabilirsin — ama her adım net bir direktifle olmalı:

```
# İlk üretim sonrası:
"İyi ama şu sorunlar var:
1. Error handling eksik — ValueError durumunu ekle
2. Return type hint yok — ekle
Sadece bunları düzelt, başka bir şeye dokunma."

# Sonraki turda:
"Şimdi bu fonksiyon için unit test yaz."
```

### 9.4 "Bilmiyorum" Demesine İzin Ver

AI bazen yanlış bir şey üretmek yerine belirsizliği kabul etmeli. Bunu teşvik et:

```
"Eğer bu konuda emin değilsen veya birden fazla geçerli
yaklaşım varsa, alternatifleri listele ve tradeoff'larını açıkla.
Rastgele bir seçim yapma."
```

---

## 10. Seviye 2'nin Tuzakları

Seviye 2'ye geçen geliştiricilerin büyük çoğunluğu aynı tuzaklara düşer.

### 10.1 Tuzak: Anlamadan Kabul Etmek

**Belirti:** AI bir şey üretiyor, çalışıyor gibi görünüyor, merge ediyorsun. Ne yaptığını bilmiyorsun.

**Neden tehlikeli:** Hata oluştuğunda ne yapacağını bilmiyorsun. Zamanla sistemin kendi yazdığın değil, anlamadığın koddan oluşuyor.

**Çözüm:**

```
Anlamadığın her kod bloğu için önce sor:
"Bu kısımda ne yapıyor ve neden bu yaklaşımı kullandın?
[kod bloğu]"
```

Anlayıncaya kadar merge etme.

---

### 10.2 Tuzak: Her Şeyi AI'ya Sormak

**Belirti:** 5 dakika çözebileceğin basit bir problemi bile AI'ya götürüyorsun. AI olmadan hiçbir şey yapamaz hale geliyorsun.

**Neden tehlikeli:** Beceriler köreliyor. AI erişimin olmadığı bir durumda çaresiz kalıyorsun.

**Çözüm:** 10 dakika kendin dene, çözemezsen AI'ya sor. Bu sınır yapay ama etkili.

---

### 10.3 Tuzak: Bağlam Vermeden Üretim Beklemek

**Belirti:** "Bir authentication sistemi yaz" deyip projeye uymayan generic bir şey alıyorsun, sonra "AI iyi değil" diyorsun.

**Gerçek:** AI bağlam olmadan tahmin eder. Yanlış tahmin → kötü output.

**Çözüm:** Bağlam verme alışkanlığını edinene kadar her direktifin başına şunu ekle: "Bu projedeki [ilgili dosya]'ya bak. Aynı pattern'ı kullanarak..."

---

### 10.4 Tuzak: Sonsuz Düzeltme Döngüsü

**Belirti:** AI bir şey üretiyor → sen düzeltiyorsun → AI tekrar üretiyor → sen tekrar düzeltiyorsun. 6 tur sonra hâlâ bitmedi.

**Neden oluşur:** İlk direktif yeterince net değildi. Her düzeltme yeni bir belirsizlik açıyor.

**Çözüm:** 3 turdan sonra dur. Direktifi sıfırdan, daha net yaz:

```bash
# Chat geçmişini temizle (yeni chat aç)
# Öğrendiklerini kısıtlar olarak ekleyerek yeniden yaz:

"Şu kısıtlarla [görev]:
- [Öğrenilen kısıt 1]
- [Öğrenilen kısıt 2]
- [Öğrenilen kısıt 3]"
```

---

### 10.5 Tuzak: Güvenlik Körlüğü

**Belirti:** AI'ın ürettiği kodda güvenlik açıkları var ama fark etmiyorsun.

**Yaygın güvenlik hataları AI üretiminde:**

- SQL injection — raw string kullanımı
- Hardcoded secret — API key veya şifre kod içinde
- Validate edilmemiş kullanıcı girdisi
- Hatalı authentication kontrolü

**Kontrol listesi — her AI üretiminde:**

```
□ Kullanıcı girdisi validate ediliyor mu?
□ SQL sorguları parametreli mi?
□ Hardcoded secret var mı?
□ Authentication/authorization kontrolü yapılıyor mu?
□ Hata mesajları hassas bilgi sızdırıyor mu?
```

---

### 10.6 Tuzak: Kötü Commit Geçmişi

**Belirti:** "AI ile düzelttim", "AI yardımıyla refactor" gibi anlamsız commit mesajları birikiyor.

**Sonuç:** Git geçmişi okunamaz hale geliyor. 3 ay sonra ne değiştiğini anlamak imkansız.

**Çözüm:** AI kodu yazmış olsa da commit mesajını sen yaz. Conventional Commits formatını kullan:

```
feat(auth): JWT refresh token implementasyonu ekle
fix(payment): None amount durumunda hata düzeltildi
refactor(user): Repository pattern'a geçiş
```

---

## 11. Başarısızlık Modları ve Kurtarma

### 11.1 Başarısızlık Modu: Halüsinasyon

**Belirti:** AI var olmayan bir kütüphane fonksiyonu kullandı, yanlış API endpoint'i referans aldı, veya gerçekte olmayan bir davranışı açıkladı.

**Belirti işaretleri:**

- Import edilen modül bulunamıyor
- Çağrılan fonksiyon mevcut değil
- Açıklama dökümantasyonla çelişiyor

**Kurtarma:**

```
1. Resmi dökümantasyonu kontrol et
2. AI'a bildir: "Bu fonksiyon mevcut değil.
   [kütüphane] için doğru API'yi bul ve kullan."
3. AI'ın önerdiği çözümü dökümantasyonla doğrula
```

**Önlem:** Önemli kütüphane API'lerini AI'a sormak yerine resmi dökümantasyondan doğrula. AI doğrulama için değil, üretim için kullan.

---

### 11.2 Başarısızlık Modu: Bağlam Kayması

**Belirti:** Uzun bir chat seansında AI projenin başında verdiğin bilgileri "unuttu". Daha önce konuştuğun bir şeyi bilmiyormuş gibi davranıyor.

**Kurtarma:**

```
1. Yeni chat aç
2. Bağlamı tekrar ver: @ilgili_dosyalar
3. Devam et
```

**Önlem:** Uzun seansları kısa tut. Bir konu bittiğinde yeni chat aç. Context penceresinin sınırlı olduğunu unutma.

---

### 11.3 Başarısızlık Modu: Kapsam Sürünmesi

**Belirti:** Bir şey istedin, AI onu yaptı ama yanında başka dosyalara da dokundu, eklediğin şeyler olmadan da iyi çalışıyordu.

**Kurtarma:**

```bash
# Hangi dosyalar değişti?
git diff --stat

# İstemediğin değişiklikleri geri al
git checkout -- istenmeyen_dosya.py
```

**Önlem:** Her direktife ekle: "Sadece [X dosyası]'nı değiştir. Başka hiçbir dosyaya dokunma."

---

### 11.4 Başarısızlık Modu: Test Yok, Hata Birikmesi

**Belirti:** AI hızlı üretiyor, her şey çalışıyor gibi görünüyor, ama zamanla sistemde birikmiş hatalar çıkmaya başlıyor. Testsiz kod tabanı kırılgan.

**Kurtarma:**

```
1. Sorunlu modülü tespit et
2. AI'a test yazdır:
   "src/services/order_service.py için unit testler yaz.
   Özellikle edge case'lere odaklan."
3. Testleri çalıştır, kaç tanesi fail ediyor?
4. Fail olan testleri AI ile düzelt
```

**Önlem:** Seviye 2'de test zorunlu değil ama Seviye 3'e geçişin önündeki en büyük engeldir. Alışkanlığı şimdi başlat: her yeni fonksiyon için basit bir test.

---

## 12. Seviye 3'e Geçiş Hazırlığı

### 12.1 Seviye 3 Nedir, Neden Farklı

Seviye 2'de AI yardımcın. Sen yönetiyorsun, AI tamamlıyor.
Seviye 3'te AI geliştirici. AI yazıyor, sen yönetiyorsun.

Bu fark küçük gibi görünse de pratik sonuçları büyüktür:

|                     | Seviye 2         | Seviye 3                            |
| ------------------- | ---------------- | ----------------------------------- |
| **Araç**            | Chat + tamamlama | Agentic (Claude Code, Cursor Agent) |
| **Görev büyüklüğü** | Satır, fonksiyon | Feature, modül                      |
| **Review**          | Kabul/reddet     | Her diff'i oku                      |
| **Test**            | Opsiyonel        | Başlamak gerekiyor                  |
| **Rol**             | Geliştirici      | Yönetici                            |

### 12.2 Seviye 3 İçin Hazırlık Adımları

**Adım 1 — Claude Code veya Cursor Agent moduna geç:**

```bash
npm install -g @anthropic-ai/claude-code
claude
```

Tek satır tamamlama değil, "bu feature'ı implement et" komutlarını vermeye başla.

**Adım 2 — CLAUDE.md oluştur:**
Şu an `.cursorrules` veya `copilot-instructions.md` kullanıyorsan, bunu `CLAUDE.md` olarak genişlet. Seviye 3 kılavuzundaki şablonu kullan.

**Adım 3 — İlk test altyapısını kur:**
Test coverage olmadan Seviye 3'e geçmek, review yükünü kaldırılamaz hale getirir. Seviye 2'de her satırı hâlâ kendin okuyorsun; testler isteğe bağlı çünkü gözlerin güvenlik ağı. Seviye 3'te AI tüm feature'ları yazıyor — gözlerin yetişemiyor ve testler tek güvenilir sinyal haline geliyor. Şimdiden, yeni her fonksiyon için bir test yazma alışkanlığı edinmek, ihtiyaç duymadan önce altyapıyı inşa etmektir.

```bash
# Python için
pytest tests/ -v

# JavaScript için
npm test
```

Bu aşamada hedef coverage değil, alışkanlıktır: AI'a yazdırmadan önce "Bu nasıl çalıştığını nasıl bileceğim?" sorusunu sormak.

**Adım 4 — Büyük görev vermeyi dene:**
Seviye 2'de "bu fonksiyonu yaz" diyorsun. Şimdi "bu modülü yaz" demeyi dene:

```
"src/services/ klasörüne notification_service.py ekle.
Email ve SMS bildirimi gönderebilmeli.
Mevcut user_service.py ile aynı pattern'ı kullan."
```

AI bunu tek seferde üretebiliyorsa ve sen review edebiliyorsan, Seviye 3'e hazırsın.

### 12.3 Seviye 3 Kılavuzuna Geçiş

Seviye 3 kılavuzu şunları kapsar:

- Agentic araç kurulumu ve CLAUDE.md yapılandırması
- Diff review sistemi — yöneticinin gözü
- Büyük görevleri parçalama
- Hata yönetimi ve debug Seviye 3'te
- Seviye 3'ün tuzakları ve başarısızlık modları
- Seviye 4'e geçiş kriterleri

**[→ Seviye 3 Kılavuzuna Geç](../guides/level3-ai-guideline.tr.md)**

---

## 13. Seviye 2 Olgunluk Kontrol Listesi

### Araç ve Kurulum

- [ ] Chat + tamamlama aracı aktif kullanılıyor (Cursor, Windsurf veya Copilot Chat)
- [ ] Temel kısayollar ezberlenmiş (tamamla, reddet, inline düzenle, chat aç)
- [ ] `.cursorrules` veya `copilot-instructions.md` oluşturuldu
- [ ] Hassas dosyalar AI bağlamından dışlandı (`.env`, secrets)

### Temel Kullanım

- [ ] 5 temel kalıp uygulanıyor (boilerplate, pattern devamı, dönüşüm, tamamlama, açıklama)
- [ ] Her direktife bağlam ekleniyor (`@dosya`, proje bilgisi)
- [ ] Kısıt verme alışkanlığı oturdu
- [ ] Yinelemeli iyileştirme yapılıyor, 3 turdan fazla sürünce direktif sıfırlanıyor

### Kalite Kontrolü

- [ ] Anlamadan hiçbir kod merge edilmiyor
- [ ] Güvenlik kontrol listesi her AI üretiminde gözden geçiriliyor
- [ ] Commit mesajları anlamlı (AI yazdı diye atlanmıyor)
- [ ] Git branch stratejisi uygulanıyor

### Seviye 3 Hazırlığı

- [ ] Büyük görevler (modül bazında) verilebiliyor
- [ ] Temel test altyapısı kuruldu
- [ ] CLAUDE.md veya eşdeğeri oluşturuldu
- [ ] Agentic araç (Claude Code veya Cursor Agent modu) denendi

### Kırmızı Bayraklar (Hâlâ Seviye 1'desin)

- AI'ı sadece arama motoru gibi kullanıyorsun → Chat'i aktif kullan
- Önerilerin %80'ini reddediyorsun → Daha iyi bağlam ver
- AI olmadan çalışman hiç değişmedi → Boilerplate için AI'ı zorunlu kullan

### Kırmızı Bayraklar (Seviye 2'de Sorun Var)

- Anlamadan merge ediyorsun → Açıklat, sonra uygula
- Güvenlik hataları çıkıyor → Kontrol listesini uygula
- AI olmadan hiçbir şey yapamıyorsun → 10 dakika kendin dene kuralı

### Kırmızı Bayraklar (Seviye 3'e Geçebilirsin)

- Modül bazında görev verebiliyorsun → Seviye 3 zamanı
- AI'ın ürettiğini hızlıca okuyup anlıyorsun → Seviye 3 zamanı
- Test altyapın var ve kullanıyorsun → Seviye 3 zamanı

---

## Kapanış Notu

Seviye 2, birçok geliştirici için yeterince iyi hissettiriyor. Hızlısın, verimlisin, AI kullanıyorsun. Bu his gerçektir — ama yanıltıcıdır.

Shapiro'nun gözlemi nettir: _"Çoğu AI-native geliştirici burada. Ve burada bitirdiklerini sanıyorlar."_

Seviye 2, AI'ın gerçek potansiyelinin kapısındaki bekleme odasıdır. İçeri girmek için tek şey gerekli: büyük görevler vermeye başlamak ve onları review etmeye hazır olmak.

Asıl kazanım önde.

---

_Dan Shapiro'nun "5 Levels" çerçevesi baz alınarak hazırlanmıştır._
_Seviye 3, 4 ve 5 kılavuzlarıyla birlikte dörtlü seri oluşturur._
_Versiyon 1.0_
