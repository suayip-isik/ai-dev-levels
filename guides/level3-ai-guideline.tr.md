# Seviye 3 AI Destekli Geliştirme Kılavuzu

### AI ile Birlikte Geliştirmekten AI'ı Yönetmeye

> **Bu kılavuz, Dan Shapiro'nun 5 Seviye serisinin birinci kitabıdır.**
> Seviye 4 kılavuzuyla birlikte okunmak üzere tasarlanmıştır.
>
> **Seviye 3'ün özü:** Sen artık kod yazan geliştirici değilsin.
> AI kod yazıyor, sen yönetiyorsun. İş akışın değil, rolün değişiyor.

---

## Bu Seri Hakkında

| Kılavuz                                                  | Seviye       | Rol                        | Bottleneck            |
| -------------------------------------------------------- | ------------ | -------------------------- | --------------------- |
| **Bu kılavuz**                                           | **Seviye 3** | **Geliştirici → Yönetici** | **Review kapasitesi** |
| [Seviye 4 Kılavuzu](../guides/level4-ai-guideline.tr.md) | Seviye 4     | Yönetici → PM              | Spec netliği          |

**Nerede duruyorsun?**

Seviye 3'tesin eğer:

- AI ile aktif olarak birlikte yazıyorsun — her satırı gözden geçiriyorsun
- Cursor, Claude Code veya benzeri araçları büyük feature'lar için kullanıyorsun
- AI'ın ürettiği kodu okumadan merge etmekte rahatsızlık hissediyorsun
- Çoğu diff'i satır satır okuyorsun

Seviye 4'e geçmeye hazırsın eğer:

- Test coverage'ın %70+ seviyesinde ve testlere güveniyorsun
- Bir özelliği implement etmeden önce kafanda net bir plan oluşturabiliyorsun
- AI'ın ürettiği kodun %80'ini okumak yerine test sonucuna güvenmeye başladın

---

## İçindekiler

1. [Zihin Modu: Seviye 3 Nasıl Düşünür](#1-zihin-modu)
2. [Araç Kurulumu ve Yapılandırma](#2-araç-kurulumu-ve-yapılandırma)
3. [Kod Üretimi: AI'a İş Vermek](#3-kod-üretimi-aiya-iş-vermek)
4. [Diff Review: Yöneticinin Gözü](#4-diff-review-yöneticinin-gözü)
5. [Hata Yönetimi ve Debug](#5-hata-yönetimi-ve-debug)
6. [Refactor ve Teknik Borç](#6-refactor-ve-teknik-borç)
7. [Test Yazımına Giriş](#7-test-yazımına-giriş)
8. [AI ile Etkili İletişim](#8-ai-ile-etkili-iletişim)
9. [Seviye 3'ün Tuzakları](#9-seviye-3ün-tuzakları)
10. [Başarısızlık Modları ve Kurtarma](#10-başarısızlık-modları-ve-kurtarma)
11. [Seviye 4'e Geçiş Hazırlığı](#11-seviye-4e-geçiş-hazırlığı)
12. [Seviye 3 Olgunluk Kontrol Listesi](#12-seviye-3-olgunluk-kontrol-listesi)

---

## 1. Zihin Modu

### Seviye 3 Nedir, Ne Değildir

Seviye 3, Seviye 2'den kategorik olarak farklıdır. Fark şudur:

|                 | Seviye 2                          | Seviye 3                          |
| --------------- | --------------------------------- | --------------------------------- |
| **Rol**         | AI ile birlikte yazan geliştirici | AI'ın ürettiğini yöneten yönetici |
| **Günlük iş**   | Kod yaz, AI tamamlasın            | AI yazsın, sen review et          |
| **Odak**        | Satır bazında üretim              | Bütün bazında doğrulama           |
| **Hız kazancı** | Daha hızlı yazma                  | Daha fazla paralel iş             |
| **Asıl kısıt**  | Yazma hızı                        | Review kapasitesi                 |

**Seviye 3'ün merkezi gerçeği:** Artık kodu sen yazmıyorsun. Bu iyi haber. Kötü haber: artık ürettiğin her kodu okuman gerekiyor. Bu, ilk başta daha iyi değil — daha kötü hissettiriyor.

Shapiro'nun dediği gibi: _"Çoğu insan için bu, işlerin kötüleştiği gibi hissettiriyor."_ Bu normaldir. Geçer.

### Seviye 3'ün Temel Denklemi

```
┌──────────────────────────────────────────────┐
│           SEVİYE 3 DENKLEMİ                  │
│                                              │
│   AI Üretir  +  Sen Review Edersin  =  Hız   │
│                                              │
│   Review'dan kaçmak Seviye 2'ye döndürür.   │
│   Review'u sistemleştirmek Seviye 4'e açar. │
└──────────────────────────────────────────────┘
```

### Rol Değişimini Kabullenmek

Seviye 3'e geçen çoğu geliştirici şu hataları yapar:

**❌ Hata 1: Kodu kendin yazmaya devam etmek**
AI sana kod ürettikten sonra "hayır, ben şöyle yapardım" deyip sıfırdan yazmak Seviye 2'ye geri dönmektir. AI'ın ürettiği kodu düzelt, yeniden yaz.

**❌ Hata 2: Her şeyi okumak zorunda hissettirmek**
Seviye 3'te her satırı okuyorsun — ama bunu otomatik bir şekilde yapmak yerine _amaçlı_ yapmalısın. Ne aradığını bilmeden okumak zaman kaybıdır.

**❌ Hata 3: AI'ya her adımda onay sormak**
"Şöyle yapayım mı?", "Bu uygun mudur?", "Nasıl yapmalıyım?" — Bu sorular Seviye 2 davranışıdır. Seviye 3'te net direktif verirsin, AI üretir, sen review edersin.

**✅ Doğru yaklaşım:**
Direktif ver → AI üretsin → Amaçlı review et → Düzelt veya onayla → Devam et.

---

## 2. Araç Kurulumu ve Yapılandırma

### 2.1 Araç Seçimi

Seviye 3 için araç seçimi kritiktir. Satır tamamlama araçları (Copilot'un temel modu) Seviye 2 araçlarıdır. Seviye 3 için **agentic** araçlar gerekir:

| Araç                    | Seviye | Açıklama                                     |
| ----------------------- | ------ | -------------------------------------------- |
| GitHub Copilot (inline) | 2      | Satır tamamlama — Seviye 3 için yetersiz     |
| Cursor (Agent modu)     | 3-4    | Dosya bazında değişiklik, context-aware      |
| Claude Code             | 3-4    | Terminal tabanlı, çok dosyalı, güçlü context |
| Windsurf                | 3-4    | Cursor alternatifi, entegre agent modu       |

**Öneri:** Claude Code veya Cursor'ın Agent modunu kullan. Satır tamamlama modunda çalışan araçlarla Seviye 3'e ulaşamazsın.

### 2.2 Claude Code Kurulumu

```bash
# Kurulum
npm install -g @anthropic-ai/claude-code

# Proje kökünde başlat
claude

# İlk yapılandırma — bu komutu her proje için bir kez çalıştır
/init
```

`/init` komutu projen için temel bir `CLAUDE.md` oluşturur. Bunu özelleştir — bu dosya AI'ın projeyi nasıl anladığını belirler.

### 2.3 CLAUDE.md: Seviye 3 Versiyonu

Seviye 3'te CLAUDE.md, Seviye 4'tekinden daha basit tutulabilir. Temel amaç: AI'ın projenin genel yapısını ve kodlama standartlarını anlaması.

```markdown
# [Proje Adı] — Claude Direktifi

## Proje Nedir

[2-3 cümle. Ne yapar, hangi teknoloji stack'i.]

## Teknoloji Stack

- Dil: [Python 3.12 / TypeScript 5 / vb.]
- Framework: [FastAPI / Next.js / vb.]
- Veritabanı: [PostgreSQL / MongoDB / vb.]
- Test: [pytest / Jest / vb.]

## Kod Standartları

- Fonksiyon isimlendirme: [snake_case / camelCase]
- Her public fonksiyonun kısa bir yorum satırı olmalı
- Magic number kullanma, sabit tanımla
- Hata durumlarını sessizce yutma

## Yapmaması Gerekenler

- .env dosyasını değiştirme
- Migration dosyalarına dokunma
- Testleri silme veya devre dışı bırakma

## Hata Durumunda

Emin olmadığın şeyi implement etme. Açıkla ve sor.
```

### 2.4 Editör Yapılandırması

Seviye 3'te editörün diff görüntüleme kalitesi doğrudan verimliliğini etkiler. Şu ayarları yap:

**VS Code için:**

```json
// settings.json
{
  "diffEditor.renderSideBySide": true,
  "diffEditor.ignoreTrimWhitespace": false,
  "editor.minimap.enabled": false,
  "git.alwaysShowStagingArea": true
}
```

**Faydalı VS Code eklentileri:**

- `GitLens` — satır bazında kim ne yazdı, geçmiş
- `Git Graph` — branch ve commit geçmişi görselleştirme
- `Error Lens` — hataları satır içinde göster

### 2.5 Git Yapılandırması

Seviye 3'te AI çok sık commit atmak isteyecek. Commit geçmişini okunabilir tutmak için şu yapılandırmayı uygula:

```bash
# Commit mesajı şablonu
git config --global commit.template ~/.gitmessage

# ~/.gitmessage içeriği:
# <type>(<scope>): <kısa açıklama>
#
# Tipler: feat | fix | test | docs | refactor | chore
# Scope: etkilenen modül/bileşen adı
#
# Örnek: feat(auth): kullanıcı kayıt endpoint'i ekle
```

**Branch stratejisi:** Her feature için branch aç. AI'ın yanlış bir yöne gitmesi durumunda `git checkout main` ile temiz başlangıca dönebilirsin.

```bash
git checkout -b feature/kisa-aciklama
# AI ile çalış
# Beğenirsen: git merge feature/kisa-aciklama
# Beğenmezsen: git branch -D feature/kisa-aciklama
```

---

## 3. Kod Üretimi: AI'a İş Vermek

### 3.1 Görev Büyüklüğünü Doğru Ayarlamak

Seviye 3'teki en kritik beceri, görevi doğru büyüklükte vermektir. Çok küçük görev Seviye 2'ye döndürür; çok büyük görev review edilemez bir output üretir.

**Görev büyüklüğü kılavuzu:**

| Görev büyüklüğü | Örnek                        | Sonuç                  |
| --------------- | ---------------------------- | ---------------------- |
| Çok küçük       | "bu satırı düzelt"           | Seviye 2 davranışı     |
| Doğru           | "bu endpoint'i implement et" | Seviye 3 davranışı     |
| Çok büyük       | "tüm auth sistemini yaz"     | Review edilemez output |

**Pratik kural:** Bir görev 1-2 saatte tamamlanabiliyorsa doğru büyüklüktedir. Daha uzun sürecekse parçala.

### 3.2 Seviye 3 Görev Formatı

Seviye 3'te görev formatı Seviye 4'teki kadar formal değil, ama Seviye 2'deki kadar gevşek de olmamalı.

**Temel format:**

```
[Ne yapılacak] + [Önemli kısıtlar] + [Beklenen çıktı]
```

**Örnekler:**

```
❌ Seviye 2 (çok gevşek):
"Kullanıcı oluşturma fonksiyonu yaz"

✅ Seviye 3 (yeterince net):
"src/services/user_service.py dosyasına create_user fonksiyonu ekle.
Parametreler: email (str), password (str), role (str, default='user').
Şifreyi bcrypt ile hashle, User nesnesini döndür.
Email zaten varsa ValueError fırlat."

❌ Seviye 4'e geçiş yaparken (fazla formal, şu an için gereksiz):
"tasks/active/... dosyasındaki spec'i implement et,
kabul kriterlerini karşıla, DoD listesini tamamla"
```

### 3.3 Context Verme

AI'ın doğru kodu üretmesi için doğru context'e ihtiyacı var. Seviye 3'te context'i manuel olarak yönetiyorsun.

**Her göreve ekle:**

- Hangi dosyayı değiştireceğini söyle
- İlgili mevcut kodun nerede olduğunu göster
- Kullandığın pattern'ı belirt

```bash
# İlgili dosyayı önce aç
# Sonra görevi ver:

"src/services/payment_service.py dosyasına bak.
Mevcut create_payment fonksiyonuyla aynı pattern'ı kullanarak
refund_payment fonksiyonu ekle. Parametreler: payment_id (str), amount (float).
Stripe API'yi kullan, mevcut stripe client'ı import et."
```

### 3.4 Plan İsteme Alışkanlığı

Seviye 3'te her büyük görev öncesinde AI'dan plan istemek, yanlış yöne gitmeyi önler. Bu alışkanlığı Seviye 4'e geçtiğinde de sürdüreceksin.

```
"src/models/ klasörüne yeni bir Order modeli ekleyeceğiz.
Önce bana ne yapacağını anlat — kod yazma henüz.
Hangi dosyalara dokunacaksın, nasıl bir yapı öneriyorsun?"
```

Planı değerlendirirken şunlara bak:

- İstemediğin bir dosyaya dokunacak mı?
- Anlamadığın bir yaklaşım öneriyor mu?
- Gözden kaçırdığı bir bağımlılık var mı?

Planda sorun varsa düzelt, sonra implement etmesini söyle.

### 3.5 Aşamalı Üretim

Büyük değişiklikleri tek seferde değil, aşamalı olarak üret. Her aşama review edilebilir olmalı.

```
# ❌ Tek seferde:
"Tüm kullanıcı yönetim sistemini yaz"

# ✅ Aşamalı:
Adım 1: "User modelini yaz"
  → Review et, onayla
Adım 2: "UserRepository sınıfını yaz"
  → Review et, onayla
Adım 3: "UserService'i yaz"
  → Review et, onayla
Adım 4: "API endpoint'lerini yaz"
  → Review et, onayla
```

---

## 4. Diff Review: Yöneticinin Gözü

Seviye 3'ün günlük işinin büyük bölümü diff review'dur. Shapiro'nun dediği gibi: _"Hayatın diff'lerden ibaret."_ Bunu sistematik yapmak hem kaliteyi artırır hem zamanı korur.

### 4.1 Review'un Amacını Belirle

Her satırı eşit dikkatle okumak hem yavaş hem verimsiz. Review'un amacı **sorun bulmak**, doğruluk onaylamaktır. Neyi aradığını bilerek oku.

**Review'da aradıkların:**

1. Mantık hatası — algoritma yanlış mı?
2. Güvenlik açığı — kullanıcı girdisi validate ediliyor mu?
3. Hata yönetimi — exception'lar handle ediliyor mu?
4. Kapsam aşımı — istemediğin bir şey değiştirilmiş mi?
5. Standart ihlali — CLAUDE.md kurallarına uyuluyor mu?

### 4.2 Review Hızı Kademesi

Her değişiklik aynı derinlikte incelenmez. Değişikliğin riskine göre review derinliğini ayarla:

**Hızlı tarama (1-2 dk):**

- Yorum/docstring güncellemeleri
- Değişken isimlendirme düzeltmeleri
- Küçük formatting değişiklikleri
- Test dosyası eklemeleri (mantık değil yapı)

**Normal review (5-15 dk):**

- Yeni fonksiyon veya metod
- Mevcut fonksiyonu değiştirme
- Yeni bağımlılık ekleme
- Konfigürasyon değişikliği

**Derin review (15-30 dk):**

- Auth ve güvenlik kodu
- Veritabanı işlemleri (özellikle yazma)
- Ödeme ve hassas veri işleme
- Yeni bir dış servis entegrasyonu
- Migration dosyaları

### 4.3 Review Kontrol Listesi

Her normal veya derin review'da şu kontrolleri yap:

```
□ Fonksiyon/metod doğru şeyi yapıyor mu?
□ Hata durumları handle ediliyor mu?
□ Kullanıcı girdisi validate ediliyor mu?
□ Gereksiz bir dosyaya dokunulmuş mu?
□ Magic number veya hardcoded string var mı?
□ TODO veya geçici debug kodu bırakılmış mı?
□ Yeni bağımlılık eklenmiş mi? (gerekli mi?)
□ İsimlendirme tutarlı mı?
```

### 4.4 Diff Okuma Teknikleri

**Tüm değişen dosyaları önce listele:**

```bash
git diff --stat main
# Kaç dosya, kaç satır değişmiş — genel resmi gör
```

**Yüksek riskli dosyalara önce git:**

```bash
git diff main -- src/auth/
git diff main -- src/models/
git diff main -- migrations/
```

**Küçük birimlerde oku:**

```bash
# Tek dosya
git diff main -- src/services/user_service.py

# Tek fonksiyon (grep ile)
git diff main | grep -A 30 "def create_user"
```

### 4.5 Sorun Bulunca Ne Yapılır

**Küçük sorun** (isimlendirme, yorum eksikliği):

```
"user_service.py'daki create_user fonksiyonunda
email parametresinin adı 'e' yerine 'email' olmalı.
Sadece bu değişikliği yap."
```

**Orta sorun** (logic hatası, eksik validation):

```
"create_user fonksiyonunda email format kontrolü yok.
@ işareti ve domain kontrolü ekle, geçersizse ValueError fırlat.
Sadece bu fonksiyonu güncelle, başka bir şeye dokunma."
```

**Büyük sorun** (yanlış yaklaşım, güvenlik açığı):

```bash
# Değişikliği geri al, yeniden yönlendir
git checkout -- src/services/user_service.py

# Sonra yeniden ver:
"Şifreyi düz metin olarak saklıyorsun. Bu kabul edilemez.
bcrypt kütüphanesini kullan. Önce bana nasıl yapacağını anlat."
```

---

## 5. Hata Yönetimi ve Debug

### 5.1 AI'dan Hata Analizi İsteme

Seviye 3'te hata mesajını kopyalayıp AI'ya yapıştırıp "düzelt" demek Seviye 2 davranışıdır. Seviye 3'te AI'dan önce analiz etmesini, sonra düzeltmesini istersin.

```
# ❌ Seviye 2:
[hata mesajını yapıştır]
"Bunu düzelt"

# ✅ Seviye 3:
[hata mesajını yapıştır]
"Bu hatanın kök nedenini açıkla. Birden fazla sebep olabiliyorsa
listele. Sonra en olası nedene göre düzeltmeyi öner.
Kod yazmadan önce yaklaşımını anlat."
```

### 5.2 Debug Adımları

Seviye 3'te debug sürecini AI'ya devretmeden önce şunu yap:

```
1. Hata mesajını tam olarak kopyala (stack trace dahil)
2. Hatanın hangi koşulda oluştuğunu belirle
3. Son değişikliğin ne olduğunu not al
4. Sonra AI'ya ver
```

**AI'ya debug görevi verme şablonu:**

```
Hata mesajı:
[tam hata metni]

Durum: [ne yaparken oluştu]
Son değişiklik: [son commit veya değişiklik]
İlgili dosyalar: [hangi dosyalar ilgili]

Kök nedeni analiz et, açıkla. Düzeltme öner.
```

### 5.3 AI'ın Üretemeyeceği Debug Bilgileri

Bazı debug bilgileri sadece çalışan sistemde var. AI bunlara erişemez, bu bilgileri kendin topla:

```bash
# Logları kontrol et
tail -f logs/app.log

# Veritabanı durumunu kontrol et
psql -c "SELECT * FROM users WHERE id = 'problem-id';"

# Request/response'u kontrol et
curl -v http://localhost:8000/api/endpoint
```

Bu bilgileri topladıktan sonra AI'ya ver — AI soyut analiz değil, gerçek veriye dayalı analiz yapar.

### 5.4 Regression Testi

Bir hata düzeltildiğinde AI'dan düzeltme yanında regresyon testi de yazmasını iste:

```
"Bu hatayı düzelt ve bu hatanın tekrar oluşmayacağını
garanti eden bir test de yaz. Test ismi:
test_[hata_açıklaması]_does_not_regress"
```

---

## 6. Refactor ve Teknik Borç

### 6.1 Refactor İçin Doğru Zaman

Seviye 3'te AI hızlı kod üretiyor — bu teknik borcu da hızlı biriktiriyor demektir. Refactor'ı periyodik olarak planla.

**Refactor gerektiren işaretler:**

- Aynı pattern'ı üç veya daha fazla yerde görüyorsun
- Bir fonksiyon 50 satırı aşıyor
- AI bir şeyi implement ederken "şu kısım karmaşık" diyor
- Review sırasında "neden böyle?" diye soruyorsun

### 6.2 Güvenli Refactor Yaklaşımı

Seviye 3'te refactor sırasında AI yanlış yöne gidebilir. Güvenli kalmak için:

```bash
# Refactor öncesi: temiz bir branch
git checkout -b refactor/user-service-cleanup

# Refactor görevi:
"src/services/user_service.py dosyasını refactor et.
Hedef: her fonksiyon max 30 satır olmalı.
SADECE kod yapısını değiştir, davranışı değiştirme.
Mevcut tüm testler refactor sonrası da pass olmalı."

# Refactor sonrası kontrol:
pytest tests/unit/test_user_service.py -v
```

**Kritik kural:** Refactor görevine "davranışı değiştirme" ve "testler pass olmalı" ifadelerini her zaman ekle. Bu iki kısıt olmadan AI beklenmedik değişiklikler yapabilir.

### 6.3 Büyük Refactor'ları Parçalama

Büyük refactor'ları tek seferde verme:

```
❌ "Tüm auth modülünü modern yapıya geçir"

✅ Adım 1: "auth/ klasöründeki mevcut yapıyı analiz et, ne değişmeli listele"
   Adım 2: "token_service.py dosyasını refactor et"
   Adım 3: "session_service.py dosyasını refactor et"
   Adım 4: "auth_middleware.py dosyasını güncelle"
```

---

## 7. Test Yazımına Giriş

Seviye 3'te test yazmak zorunlu değildir — ama Seviye 4'e geçişin önündeki tek büyük engel testtir. Bu bölüm, test altyapısını sıfırdan kurmayı ve AI'a test yazdırmayı kapsar.

### 7.1 Neden Test Yazmalısın

Seviye 3'te testler senin için değil, Seviye 4'e geçişin için. Test olmadan Seviye 4'te "diff'i okumadan merge et" diyemezsin — çünkü doğruluğu başka bir şey garanti etmiyor.

```
Test olmadan:           Test ile:
AI üretir               AI üretir
Sen okursun             Testler çalışır
Sen onaylar/düzeltir    Sen sadece fail'e bakar
                        (okuma opsiyonel)
```

### 7.2 İlk Test Altyapısını Kurma

Test deneyimin yoksa sıfırdan başla. AI'dan kurmasını iste:

```
"Bu projeye pytest test altyapısı kur.
Şunları yap:
1. pytest ve gerekli bağımlılıkları pyproject.toml'a ekle
2. tests/ klasörü oluştur (unit/ ve integration/ alt klasörleriyle)
3. conftest.py dosyası oluştur
4. Örnek bir unit test yaz: tests/unit/test_example.py
5. pytest'in çalıştığını doğrula

Kurulum tamamlandığında pytest komutunun yeşil çıktı vermesini bekliyorum."
```

### 7.3 AI'a Test Yazdırmak

Mevcut bir fonksiyon için test yazdırma:

```
"src/services/user_service.py dosyasındaki calculate_discount
fonksiyonu için unit testler yaz.

Her test şunları kapsamalı:
- Happy path: normal indirim hesabı
- Edge case: %0 indirim (bronze olmayan tier)
- Edge case: fiyat 0
- Hata durumu: geçersiz tier

Test dosyası: tests/unit/test_user_service.py
Test ismi formatı: test_[ne]_[koşul]_[beklenen_sonuç]"
```

### 7.4 Yeni Kod İçin Test-First Yaklaşımı

Her yeni fonksiyon için önce test, sonra implementasyon alışkanlığı edin. Bu Seviye 4'ün temel davranışıdır, Seviye 3'te pratik yapmaya başla:

```
"src/services/payment_service.py dosyasına
validate_card_number fonksiyonu ekleyeceğiz.

Önce testi yaz: tests/unit/test_payment_service.py
Test şunları kapsamalı:
- Geçerli 16 haneli kart → True
- 15 haneli kart → False
- Harf içeren kart numarası → False
- Boş string → False

Testleri yazdıktan sonra fonksiyonu implement et.
Testlerin pass olduğunu doğrula."
```

### 7.5 Coverage Takibi

Test coverage'ını düzenli takip et. %80 hedefi Seviye 4'e geçiş için minimum eşiktir.

```bash
# Coverage ile çalıştır
pytest --cov=src --cov-report=term-missing

# Raporu tarayıcıda görüntüle
pytest --cov=src --cov-report=html
open htmlcov/index.html
```

**Coverage boşluklarını kapatmak için AI'ya:**

```
"pytest --cov çıktısına göre src/services/order_service.py
dosyasının coverage'ı %45. Eksik coverage'ı kapatan
testler yaz. Özellikle şu satırları hedefle: [satır numaraları]"
```

---

## 8. AI ile Etkili İletişim

### 8.1 Direktif Dili

Seviye 3'te AI'ya nasıl konuştuğun, aldığın output'un kalitesini doğrudan belirler.

**Zayıf direktif kalıpları:**

| Zayıf             | Güçlü                            | Neden             |
| ----------------- | -------------------------------- | ----------------- |
| "Bir şeyler yap"  | "X fonksiyonunu yaz"             | Belirsizlik yok   |
| "Daha iyi yap"    | "Fonksiyonu max 20 satıra indir" | Ölçülebilir hedef |
| "Hızlı bir şey"   | "Sadece bu endpoint'i"           | Kapsam net        |
| "Biliyorsun işte" | "Mevcut auth pattern'ını kullan" | Açık referans     |

### 8.2 Kısıt Verme

Her göreve kısıt eklemek output kalitesini ciddi artırır:

```
"create_order fonksiyonu yaz.
Kısıtlar:
- Sadece src/services/order_service.py'ı değiştir
- Mevcut Order modelini kullan, yeni model oluşturma
- Veritabanı session'ını parametre olarak al, global kullanma
- Hata durumunda OrderCreationError fırlat"
```

### 8.3 Beklenti Netleştirme

AI ne üretmesi gerektiğini bilmiyorsa rastgele üretir. Beklentiyi net ifade et:

```
"Bu görevi tamamladığında şunu görmek istiyorum:
1. create_order fonksiyonu src/services/order_service.py içinde
2. Fonksiyon için birim testler tests/unit/test_order_service.py içinde
3. pytest çalıştırdığımda yeni testler dahil hepsi pass

Bunları sağlamadan görevi tamamlanmış sayma."
```

### 8.4 Yinelemeli İyileştirme

İlk output mükemmel olmayabilir. Yinelemeli iyileştirme yapabilirsin, ama her yineleme net bir direktifle olmalı:

```
# İlk üretim
"validate_email fonksiyonu yaz"

# İlk review sonrası
"İyi, ama iki sorun var:
1. Türkçe karakter içeren domainleri reddediyor — düzelt
2. Test'te edge case eksik: boşluklu email — ekle"

# İkinci review sonrası
"Düzeltmeler doğru. Şimdi bu fonksiyonu user_service.py'daki
register endpoint'ine entegre et."
```

---

## 9. Seviye 3'ün Tuzakları

Seviye 3'e geçen geliştiricilerin büyük çoğunluğu aynı tuzaklara düşer. Bunları önceden bilmek zamanından ve enerjinden tasarruf sağlar.

### 9.1 Tuzak: Seviye 2'ye Geri Kayma

**Belirti:** AI bir şey üretiyor, sen "hayır, şöyle olmalı" deyip kendin yazıyorsun.

**Neden oluşur:** Hızlı bir düzeltme için AI'ya söylemek yerine kendin yazmak daha kolay hissettiriyor.

**Sonuç:** Seviye 3'ün tüm verimliliği ortadan kalkar. AI üretiyor ama sen hem review hem yazıyorsun.

**Çözüm:** Kendini düzeltmeye bastığında dur. AI'ya ne yapması gerektiğini yaz. Başlangıçta yavaş gelecek — bu geçer.

---

### 9.2 Tuzak: Review Yorgunluğu

**Belirti:** Bir süre sonra diff'leri dikkatli okumak yerine hızlıca tarayıp "tamam görünüyor" diyorsun.

**Neden oluşur:** Sürekli okumak zihinsel olarak yorucu. AI çok üretince review yükü biriküyor.

**Sonuç:** Hatalı kod merge oluyor, zamanla teknik borç biriküyor.

**Çözüm:**

- Görev büyüklüğünü küçült — daha az review yükü
- Review kademe sistemini uygula (bkz. Bölüm 4.2)
- Yorgunken review yapma; beklet, temiz zihinle bak
- Test yazımına başla — coverage arttıkça okuma yükü azalır

---

### 9.3 Tuzak: Sonsuz İyileştirme Döngüsü

**Belirti:** AI bir şey üretiyor, sen düzeltiyorsun, AI tekrar üretiyor, sen tekrar düzeltiyorsun. 10 gidiş-dönüş sonra hâlâ bitmedi.

**Neden oluşur:** Görev başta yeterince netleştirilmedi. Her düzeltme yeni bir belirsizlik açıyor.

**Sonuç:** Zaman ve maliyet israfı. Tek başına yazmak daha hızlı olurdu hissi.

**Çözüm:**

- 3 gidiş-dönüşten sonra dur.
- Görevi sıfırdan yeniden tanımla, kısıtları netleştir.
- Yeniden başlat.

```bash
# Branch'i at, temiz başla
git checkout main
git branch -D feature/sorunlu-branch
git checkout -b feature/yeniden-basla
# Bu sefer net direktifle ver
```

---

### 9.4 Tuzak: Bağlam Kaybı

**Belirti:** AI, daha önce konuştuğunuz bir kararı "unutmuş" gibi davranıyor. Önceki yaklaşımla çelişen kod üretiyor.

**Neden oluşur:** AI'ın context penceresi doldu. Session çok uzadı.

**Sonuç:** Tutarsız kod. Farklı bölümlerde farklı pattern'lar.

**Çözüm:**

- Session'ı sıfırla: yeni pencere/terminal aç
- CLAUDE.md'ye kritik kararları yaz
- Session başında "CLAUDE.md oku" direktifi ver

---

### 9.5 Tuzak: Anlama Olmadan Onaylama

**Belirti:** AI bir şey üretiyor, okuduğunda anlayamıyorsun ama "test geçiyor, tamam" deyip merge ediyorsun.

**Neden oluşur:** Hız baskısı. Anlamak zaman alıyor.

**Sonuç:** Zamanla sistemin kritik kısımlarını anlamayan biri olursun. Bir şey ters gittiğinde ne yapacağını bilmiyorsun. Bu Seviye 4 değil, Seviye 0'a düşüştür.

**Çözüm:**

```
"Bu implementasyonu anlamak istiyorum.
Şu kısımları bana açıkla:
- [Anlamadığın satırlar veya blok]
- Neden bu yaklaşımı seçtin?
- Alternatif nasıl olurdu?"
```

Anlamadan onaylama Seviye 3'ün en tehlikeli tuzağıdır.

---

### 9.6 Tuzak: Scope Creep

**Belirti:** Bir şey istedin, AI onu yaptı ama yanında 5 başka şeyi de değiştirdi. "Faydalı olur diye ekledim."

**Neden oluşur:** Görev kısıtları belirtilmedi.

**Sonuç:** Review yükü patlar. Ne değiştiğini takip edemezsin.

**Çözüm:** Her göreve "sadece X değiştir, başka hiçbir dosyaya dokunma" ifadesini ekle.

---

## 10. Başarısızlık Modları ve Kurtarma

### 10.1 Başarısızlık Modu: Üretim Döngüsüne Girmek

**Belirti:** AI bir şey üretiyor → çalışmıyor → düzeltiyor → hâlâ çalışmıyor → tekrar düzeltiyor. Döngü kırılmıyor.

**Kurtarma:**

```bash
# 1. Dur. Branch'i at.
git checkout main
git branch -D feature/sorunlu

# 2. Sorunu somutlaştır
"Şunu yapmaya çalışıyorum: [net ifade]
Şu ana kadar denenenler: [kısaca]
Asıl engel şu: [tek cümle]"

# 3. Kök nedeni analiz et, implement etme
"Kök nedenini analiz et. Birden fazla yaklaşım varsa
tradeoff'larını listele. Kod yazma henüz."

# 4. Yaklaşımı seç, implement et
```

---

### 10.2 Başarısızlık Modu: Tutarsız Kod Tabanı

**Belirti:** Farklı bölümlerde farklı pattern'lar. Bazı yerler modern, bazıları eski stil. AI her seferinde farklı yaklaşım kullanmış.

**Kurtarma:**

```bash
# 1. CLAUDE.md'yi güncelle — tutarsızlığı oluşturan pattern'ı açıkla
"## Tercih Edilen Pattern'lar
Repository pattern kullan, doğrudan DB erişimi değil.
Hata için özel exception sınıfları, generic Exception değil."

# 2. Tutarsız kısımlar için refactor task'ı aç
"src/services/ klasöründeki tüm fonksiyonları gözden geçir.
Repository pattern kullanmayanları listele."

# 3. Listeyi parça parça düzelt
```

---

### 10.3 Başarısızlık Modu: Güvenlik Açığı

**Belirti:** Review sırasında veya sonrasında güvenlik açığı fark edildi — SQL injection, hardcoded secret, validate edilmemiş girdi.

**Kurtarma:**

```bash
# 1. Hemen branch'te düzelt, main'e merge etme
# 2. Benzer açık var mı kontrol et
"Tüm user input'larını tara. Validate edilmemiş input var mı listele."
"Tüm SQL sorgularını tara. Raw string interpolation var mı?"
"Tüm dosyada hardcoded secret/password/key var mı?"

# 3. CLAUDE.md'ye güvenlik kuralları ekle
"## Güvenlik Kuralları
- Kullanıcı girdisini her zaman validate et
- SQL için her zaman parametreli sorgu kullan
- Hiçbir secret dosyaya yazılmaz, .env'den okunur"
```

---

### 10.4 Başarısızlık Modu: Test Suite Çöküşü

**Belirti:** AI bir şeyi değiştirdi, önceki testler bozuldu. Hem yeni hem eski şeyleri çalıştırmak zor.

**Kurtarma:**

```bash
# 1. Hangi testler bozuldu?
pytest --tb=short 2>&1 | grep FAILED

# 2. AI'ya ver
"Bu testler bozuldu: [liste]
Bu testler neden bozuldu? Son değişiklikle bağlantısı ne?
Testleri geçirecek şekilde düzelt — ama davranışı değiştirme."

# 3. Eğer davranış kasıtlı değişmişse
"Bu testin beklentisi artık geçerli değil çünkü [neden].
Testi yeni davranışa göre güncelle."
```

---

## 11. Seviye 4'e Geçiş Hazırlığı

### 11.1 Seviye 4 Nedir, Neden Farklıdır

Seviye 3 ile Seviye 4 arasındaki fark, Seviye 2 ile Seviye 3 arasındaki kadar büyüktür. Sadece araçlar değil, rol tamamen değişiyor.

|                      | Seviye 3                              | Seviye 4                                              |
| -------------------- | ------------------------------------- | ----------------------------------------------------- |
| **Günlük iş**        | AI üretiyor, sen her diff'i okuyorsun | AI üretiyor, sistem doğruluyor, sen sonuca bakıyorsun |
| **Doğrulama**        | Gözle review                          | Test suite + reviewer agent                           |
| **Görev verme**      | Direktif                              | Spec dosyası                                          |
| **Hız kısıtı**       | Review kapasitesi                     | Spec yazma kalitesi                                   |
| **Test zorunluluğu** | Faydalı                               | Zorunlu                                               |

### 11.2 Seviye 4'e Geçiş Kriterleri

Şu koşullar sağlanmadan Seviye 4'e geçme:

```
□ Test coverage %70+ seviyesinde
□ Testlerin gerçek davranışı test ettiğine güveniyorsun
  (yalancı pozitif yok)
□ Bir feature'ın "doğru" olup olmadığını test sonucundan
  anlayabiliyorsun, kodu okumak zorunda kalmıyorsun
□ CLAUDE.md proje için gerçekten yönlendirici
□ Büyük feature'ları parçalara bölmeyi öğrendin
□ Plan isteme alışkanlığı oturdu
```

Bu kriterleri karşılamadan Seviye 4 kılavuzunu uygulamaya çalışmak, testsiz "kodu okumadan merge et" demektir. Bu Seviye 4 değil, kontrolsüz üretimdir.

### 11.3 Seviye 4 için Hazırlık Adımları

**Adım 1 — Test coverage'ı %80'e çıkar**

Mevcut projenin coverage'ını ölç:

```bash
pytest --cov=src --cov-report=term-missing
```

Coverage boşluklarını AI'a kapatmak için ver. Her sprint'e en az bir coverage iyileştirme task'ı ekle.

**Adım 2 — Spec yazmayı pratikle**

Her göreve başlamadan önce, directive vermeden önce, kısa da olsa bir spec yaz:

```markdown
## Ne yapılacak

[1-2 cümle]

## Kabul kriterleri

- [ ] [Kontrol edilebilir kriter]
- [ ] [Kontrol edilebilir kriter]

## Kapsam dışı

- [Yapılmayacak şey]
```

Bu alışkanlık zamanla Seviye 4 spec kalitesine ulaşır.

**Adım 3 — Reviewer agent kur**

`.claude/agents/reviewer.md` dosyası oluştur (Seviye 4 kılavuzundaki şablonu kullan). Her PR öncesinde çalıştırmaya başla. BLOCKER/WARNING/INFO ayrımını içselleştir.

**Adım 4 — Bir task'ı sıfırdan Seviye 4 modunda yap**

Küçük, risksiz bir task seç. Şu adımları tam uygula:

1. Spec dosyası yaz
2. Plan iste
3. AI implement etsin
4. Testler pass → reviewer agent → BLOCKER yoksa merge

Bu döngüyü üç task için uygula. Üçüncüde doğal gelmeye başlayacak.

### 11.4 Seviye 4 Kılavuzuna Geçiş

Seviye 4 kılavuzu bu serinin ikinci kitabıdır. Şunları kapsar:

- Spec kalite puanlama çerçevesi (5 soruluk sistem)
- CLAUDE.md'yi canlı tutma protokolü
- Context yönetimi ve session sıfırlama
- Reviewer agent yapılandırması
- CI/CD pipeline kurulumu
- Maliyet ve model seçimi optimizasyonu
- Başarısızlık modları ve kurtarma

**[→ Seviye 4 Kılavuzuna Geç](../guides/level4-ai-guideline.tr.md)**

---

## 12. Seviye 3 Olgunluk Kontrol Listesi

Şu kriterleri karşıladığında Seviye 3'ü gerçekten yaşıyorsun:

### Araç ve Kurulum

- [ ] Agentic AI aracı aktif kullanılıyor (Claude Code, Cursor Agent, Windsurf)
- [ ] CLAUDE.md proje köküne eklendi ve içeriği gerçekten yönlendirici
- [ ] Git branch stratejisi uygulanıyor, her feature ayrı branch
- [ ] Diff görüntüleme için editör yapılandırıldı

### Kod Üretimi

- [ ] Görevler doğru büyüklükte veriliyor (1-2 saatlik parçalar)
- [ ] Her görevde kısıtlar belirtiliyor
- [ ] Büyük değişiklikler öncesinde plan isteniyor
- [ ] "Kapsam dışı" ifadeleri görevlere ekleniyor

### Review Sistemi

- [ ] Review'un amacı netleşti: sorun arama, satır okuma değil
- [ ] Review kademesi uygulanıyor (hızlı/normal/derin)
- [ ] Review kontrol listesi kullanılıyor
- [ ] Anlamadan onaylama yapılmıyor

### Test Altyapısı

- [ ] Temel test altyapısı kurulu (pytest veya eşdeğeri)
- [ ] Mevcut fonksiyonlar için unit testler var
- [ ] Coverage takibi yapılıyor, hedef %70+
- [ ] Yeni fonksiyonlar için test yazdırılıyor (AI'a)

### AI İletişimi

- [ ] Direktif dili kullanılıyor (konuşma dili değil)
- [ ] Sonsuz düzeltme döngüsüne girince sıfırlanıyor
- [ ] Context kaybı belirtileri tanınıyor ve yönetiliyor
- [ ] Scope creep fark ediliyor ve önleniyor

### Seviye 4 Hazırlığı

- [ ] Test coverage %70+ seviyesinde
- [ ] Kısa spec yazma pratiği başladı
- [ ] Bir task sıfırdan Seviye 4 modunda denendi
- [ ] Seviye 4 kılavuzu okundu

### Kırmızı Bayraklar (Hâlâ Seviye 2'desin)

- Kodu hâlâ çoğunlukla kendin yazıyorsun → AI'a daha büyük görev ver
- Her şeyi eşit dikkatle okuyorsun → Review kademesi uygula
- AI'ya "tamam görünüyor" deyip anlamadan merge ediyorsun → Anlama adımını zorunlu yap
- Coverage %30'un altında → Test altyapısı öncelik
- Session başında AI projeyi bilmiyor → CLAUDE.md'yi güncelle

### Kırmızı Bayraklar (Zaten Seviye 4'e Geçebilirsin)

- Testler pass olunca okumadan güvenebiliyorsun → Seviye 4 zamanı
- Spec yazmak doğal geliyor → Seviye 4 zamanı
- Coverage tutarlı %70+ → Seviye 4 zamanı

---

## Kapanış Notu

Seviye 3, geçiş seviyesidir. Kalıcı bir hedef değil, Seviye 4'e açılan köprüdür. Amacın burada uzun süre kalmak değil — test altyapını kur, spec yazmayı öğren, sonra geç.

Ama acele etme. Testler %70'in altındayken Seviye 4 kılavuzunu uygulamaya çalışmak verimliliği değil, kaosu artırır.

Seviye 3'ü doğru geçirmek, Seviye 4'ü doğru başlatmak anlamına gelir.

---

_Dan Shapiro'nun "5 Levels" çerçevesi baz alınarak hazırlanmıştır._
_Seviye 4 Kılavuzu ile birlikte bir seri oluşturur._
_Versiyon 1.0_
