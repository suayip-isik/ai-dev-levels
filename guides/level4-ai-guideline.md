# Seviye 4 AI Destekli Geliştirme Kılavuzu

### Sıfırdan Production-Ready Bir Projeyi AI ile İnşa Etmek

> **Bu kılavuzun amacı:** Dan Shapiro'nun çerçevesindeki Seviye 4'ü operasyonel hale getirmek.
> Seviye 4'te sen kodu yazmıyorsun — neyin var olması gerektiğini tanımlıyorsun.
> AI implement ediyor, sistem doğruluyor, sen sadece sonuca bakıyorsun.

---

## İçindekiler

1. [Zihin Modu: Seviye 4 Nasıl Düşünür](#1-zihin-modu)
2. [Proje Kurulumu](#2-proje-kurulumu)
3. [CLAUDE.md ve Claude Code Yapılandırması](#3-claudemd-ve-claude-code-yapılandırması)
4. [Test Altyapısı: Güvenilir Yargıç Sistemi](#4-test-altyapısı)
5. [Task / Spec Yazma Rehberi](#5-task--spec-yazma-rehberi)
6. [Spec Kalite Değerlendirmesi](#6-spec-kalite-değerlendirmesi)
7. [Günlük Çalışma Ritmi ve Workflow](#7-günlük-çalışma-ritmi-ve-workflow)
8. [Code Review ve Doğrulama Sistemi](#8-code-review-ve-doğrulama-sistemi)
9. [CI/CD ve Otomasyon](#9-cicd-ve-otomasyon)
10. [Context Yönetimi](#10-context-yönetimi)
11. [Başarısızlık Modları ve Kurtarma](#11-başarısızlık-modları-ve-kurtarma)
12. [Maliyet ve Hız Dengesi](#12-maliyet-ve-hız-dengesi)
13. [Seviye 4 Olgunluk Kontrol Listesi](#13-seviye-4-olgunluk-kontrol-listesi)

---

## 1. Zihin Modu

Seviye 4'e geçiş teknik değil, zihinsel bir dönüşümdür. Önce bunu içselleştirmeden araçlar işe yaramaz.

### Seviye 3 vs Seviye 4 Düşüncesi

| Soru                     | Seviye 3                  | Seviye 4                                |
| ------------------------ | ------------------------- | --------------------------------------- |
| "Bu doğru mu?"           | Kodu okuyarak kontrol et  | Testler pass mı?                        |
| "Ne implement edeceğim?" | Kafanda canlandır, yaz    | Spec dosyasına yaz, AI'ya ver           |
| "AI ne yaptı?"           | Her diff'i oku            | Anomali var mı?                         |
| "Feature bitti mi?"      | "Sanırım tamam"           | Definition of Done karşılandı mı?       |
| Sabah işe başlarken      | Editörü aç, yazmaya başla | Task dosyasını aç, öncelikleri güncelle |
| AI yanlış yaptığında     | "AI beceriksiz"           | "Spec yeterince net değildi"            |

### Temel İlke: Bottleneck'i Tanımla

Seviye 3'te bottleneck **yazan insan**dır.
Seviye 4'te bottleneck **spec'in netliği**dir.

Eğer AI yanlış bir şey ürettiyse, bunun tek anlamı vardır: spec yeterince net değildi.
Hatayı AI'da değil, spec'te ara.

### Seviye 4'ün Üç Ayağı

```
┌─────────────────────────────────────────┐
│          SEVIYE 4 DENKLEMİ              │
│                                         │
│   Net Spec  +  Test Sistemi  =  Güven   │
│                                         │
│   Güven olmadan Seviye 4 mümkün değil.  │
│   Kodu okumaya devam edersin.           │
└─────────────────────────────────────────┘
```

---

## 2. Proje Kurulumu

### 2.1 Dizin Yapısı

Seviye 4 için dizin yapısı, AI'ın gezinebileceği şekilde organize edilmelidir. AI'ın "neyin nerede olduğunu" anlaması, iyi output'un temel koşuludur.

```
proje-koku/
├── .claude/                    # Claude Code yapılandırması
│   ├── agents/                 # Sub-agent tanımları
│   │   └── reviewer.md         # Code reviewer agent
│   ├── commands/               # Slash komutları
│   │   ├── ship.md             # Commit + PR hazırlama
│   │   ├── task.md             # Yeni task oluşturma
│   │   └── review.md           # Review tetikleyici
│   └── skills/                 # Tekrar kullanılabilir talimatlar
│       ├── testing.md          # Test yazma kuralları
│       └── conventions.md      # Kod standartları
│
├── docs/
│   ├── architecture.md         # Sistem mimarisi (AI'ın okuyacağı)
│   ├── decisions/              # ADR - Architecture Decision Records
│   │   └── 001-database.md
│   └── api/                    # API dokümantasyonu
│
├── tasks/                      # Tüm task/spec dosyaları
│   ├── active/                 # Şu an yapılan
│   ├── backlog/                # Sıradaki
│   └── done/                   # Tamamlanan (referans için tut)
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── src/                        # Uygulama kodu
├── CLAUDE.md                   # Ana AI direktifi
└── README.md
```

### 2.2 Git Stratejisi

Seviye 4'te her feature bir branch'te yaşar. Bu, AI'ın güvenle çalışabilmesi için kritiktir.

```bash
# Branch naming convention
feature/KISA-ACIKLAMA
fix/BUG-KISA-ACIKLAMA
chore/KISA-ACIKLAMA

# Örnekler
feature/kullanici-kayit-akisi
fix/odeme-validasyon-hatasi
chore/test-coverage-artir
```

**Branch kuralı:** `main` branch'e doğrudan push yapma. Her değişiklik bir branch üzerinden PR ile gelsin — AI da dahil.

### 2.3 Environment Yapılandırması

`.env.example` dosyasını her zaman güncel tut. AI yeni bir environment variable eklediğinde, bunu da güncellemesini spec'e yaz.

```bash
# .env.example — tüm variable'lar açıklamalı olmalı
DATABASE_URL=          # PostgreSQL connection string
SECRET_KEY=            # JWT imzalama için, min 32 karakter
DEBUG=false            # Production'da kesinlikle false
LOG_LEVEL=info         # debug | info | warning | error
```

### 2.4 Linting ve Formatting

Projeyi başlatırken linting ve formatting kurallarını bir kez kur, sonra bir daha düşünme. AI bu kurallara otomatik uyacak.

**Python örneği:**

```toml
# pyproject.toml
[tool.ruff]
line-length = 88
select = ["E", "F", "I", "N", "UP"]

[tool.mypy]
strict = true
ignore_missing_imports = true
```

**Evrensel kural:** CI'da lint hatası varsa merge olmaz. Bu kuralı baştan koy, sonra gevşetme.

---

## 3. CLAUDE.md ve Claude Code Yapılandırması

CLAUDE.md, AI'ın projeyi her açtığında okuduğu ana direktif dosyasıdır. Bunu iyi yazmak, tek bir spec yazmaktan daha kritiktir — çünkü tüm session'lara etki eder.

### 3.1 CLAUDE.md Şablonu

```markdown
# [Proje Adı] — Claude Direktifi

## Proje Nedir

[2-3 cümle. Ne yapar, kimin için, hangi problemi çözer.]

## Teknoloji Stack

- Backend: [...]
- Database: [...]
- Test: [...]
- CI: [...]

## Mimari Kararlar

- [Önemli karar 1 ve gerekçesi]
- [Önemli karar 2 ve gerekçesi]

## Kod Standartları

- Fonksiyon isimleri: snake_case (Python) / camelCase (JS)
- Her public fonksiyonun docstring'i olmalı
- Magic number kullanma, sabit tanımla
- [Stack'e özel kurallar]

## Test Kuralları — KRİTİK

- Her yeni fonksiyon için unit test zorunlu
- Her yeni endpoint için integration test zorunlu
- Test coverage %80 altına düşemez
- Test isimlendirme: test*[ne_test_edildiği]*[koşul]\_[beklenen_sonuç]

## Definition of Done — Her Task İçin

Bir task şu koşullar sağlanmadan bitmez:

- [ ] Tüm testler pass
- [ ] Lint hataları yok
- [ ] .env.example güncellendi (yeni variable varsa)
- [ ] docs/ güncellendi (yeni endpoint/davranış varsa)
- [ ] TODO veya print/console.log bırakılmadı

## Dosya Değiştirme Kısıtlamaları

Şu dosyaları ASLA değiştirme, önce sor:

- database migration dosyaları
- .env (sadece .env.example'ı güncelle)
- CI/CD pipeline dosyaları

## Hata Durumunda

Bir şeyden emin değilsen implement etme. Açıkla ve sor.
Çalışmayan bir şeyi "belki düzelir" diye bırakma.
```

### 3.2 Sub-Agent: Code Reviewer

`.claude/agents/reviewer.md` dosyası, AI'ın ürettiği kodu bağımsız bir bakış açısıyla değerlendirmesini sağlar.

```markdown
# Code Reviewer Agent

Sen bu projenin kıdemli code reviewer'ısın.

## Görevin

Verilen kod değişikliğini aşağıdaki kriterlere göre incele ve
her bulguyu şu formatta raporla:

[SEVİYE] Dosya:satır — Açıklama

Seviyeler:

- BLOCKER: Merge edilemez. Güvenlik açığı, veri kaybı riski, test yok.
- WARNING: Merge edilebilir ama düzeltilmeli. Teknik borç, okunabilirlik.
- INFO: Öneri. Zorunlu değil.

## İnceleme Kriterleri

1. Test coverage: Yeni kod test edilmiş mi?
2. Error handling: Hata durumları yönetiliyor mu?
3. Security: Kullanıcı verisi, SQL injection, auth kontrolü
4. Performance: Gereksiz N+1 query, sonsuz döngü riski
5. Convention: CLAUDE.md'deki kurallara uyuluyor mu?

## Çıktı Formatı

BLOCKER sayısı: X
WARNING sayısı: X
INFO sayısı: X

[Detaylı liste]

BLOCKER yoksa: "✅ Merge için hazır"
BLOCKER varsa: "🚫 Merge edilemez, X blocker var"
```

### 3.3 Slash Komutları

**`.claude/commands/ship.md`** — Bir task tamamlandığında çalıştır:

```markdown
# /ship komutu

Şu adımları sırayla yap:

1. `git diff main` çıktısını al
2. Değişiklikleri analiz et
3. Conventional Commits formatında commit mesajı yaz:
   - feat: yeni özellik
   - fix: hata düzeltme
   - test: test ekleme/güncelleme
   - docs: dokümantasyon
   - chore: araç/config değişikliği
4. Commit mesajını öner, onay iste
5. Onaylandıktan sonra commit at
6. PR açmak için GitHub CLI komutu göster

Commit mesajı şablonu:
<type>(<scope>): <kısa açıklama>

<değişikliklerin detaylı listesi>

Closes: <task dosya adı>
```

**`.claude/commands/task.md`** — Yeni task başlatırken çalıştır:

```markdown
# /task komutu

Kullanım: /task [ne yapmak istediğini kısaca anlat]

Şunları yap:

1. tasks/active/ klasöründe yeni bir .md dosyası oluştur
2. Dosya adı: YYYY-MM-DD-kisa-aciklama.md
3. Aşağıdaki şablonu doldur:
   - Amaç: [ne yapılacak]
   - Bağlam: [neden yapılıyor, hangi problemi çözüyor]
   - Kabul kriterleri: [ne zaman bitti sayılır]
   - Definition of Done kontrol listesi
   - Etkilenecek dosyalar: [tahmin]
   - Riskler: [ne yanlış gidebilir]
4. Dosyayı göster, onay iste
5. Onaylandıktan sonra implementasyona başla
```

---

## 4. Test Altyapısı: Güvenilir Yargıç Sistemi

Test altyapısı Seviye 4'ün kalbidir. Testler sana "bu doğru mu?" sorusunu sormaktan kurtarır.

**Test felsefesi:** Testleri AI için yazıyorsun, kendin için değil. AI'ın ürettiği kodu okumadan onaylayabilmen için testlerin güvenilir olması gerekiyor.

### 4.1 Test Piramidi

```
        ┌───────┐
        │  E2E  │  Az sayıda, yavaş, kritik akışlar
        └───────┘
       ┌─────────┐
       │Integr.  │  Orta sayıda, API + DB etkileşimi
       └─────────┘
      ┌───────────┐
      │   Unit    │  Çok sayıda, hızlı, izole fonksiyonlar
      └───────────┘
```

### 4.2 Unit Test Yazımı (Python örneği)

Unit testler tek bir fonksiyonun davranışını test eder. Dış bağımlılıkları (DB, API, dosya sistemi) mock'la.

```python
# src/services/user_service.py
def calculate_discount(user_tier: str, price: float) -> float:
    """Kullanıcı seviyesine göre indirim hesapla."""
    rates = {"bronze": 0.05, "silver": 0.10, "gold": 0.20}
    rate = rates.get(user_tier, 0)
    return price * (1 - rate)
```

```python
# tests/unit/test_user_service.py
import pytest
from src.services.user_service import calculate_discount

class TestCalculateDiscount:
    # İsimlendirme: test_[ne]_[koşul]_[beklenen]

    def test_calculate_discount_gold_tier_returns_20_percent(self):
        result = calculate_discount("gold", 100.0)
        assert result == 80.0

    def test_calculate_discount_unknown_tier_returns_no_discount(self):
        result = calculate_discount("platinum", 100.0)
        assert result == 100.0

    def test_calculate_discount_zero_price_returns_zero(self):
        result = calculate_discount("gold", 0.0)
        assert result == 0.0

    @pytest.mark.parametrize("tier,price,expected", [
        ("bronze", 100.0, 95.0),
        ("silver", 200.0, 180.0),
        ("gold", 50.0, 40.0),
    ])
    def test_calculate_discount_all_tiers(self, tier, price, expected):
        assert calculate_discount(tier, price) == expected
```

**CLAUDE.md'ye ekle:** "Unit test yazarken her zaman happy path, edge case ve hata durumunu test et."

### 4.3 Integration Test Yazımı

Integration testler birden fazla katmanın (API endpoint → servis → DB) birlikte doğru çalışıp çalışmadığını test eder.

```python
# tests/integration/test_user_api.py
import pytest
from httpx import AsyncClient
from src.main import app

@pytest.fixture
async def client():
    async with AsyncClient(app=app, base_url="http://test") as c:
        yield c

@pytest.fixture(autouse=True)
async def clean_db():
    yield
    await db.execute("DELETE FROM users WHERE email LIKE '%@test.com'")

class TestUserRegistration:
    async def test_register_valid_user_returns_201(self, client):
        response = await client.post("/api/users/register", json={
            "email": "test@test.com",
            "password": "SecurePass123!"
        })
        assert response.status_code == 201
        assert "id" in response.json()

    async def test_register_duplicate_email_returns_409(self, client):
        payload = {"email": "dupe@test.com", "password": "Pass123!"}
        await client.post("/api/users/register", json=payload)
        response = await client.post("/api/users/register", json=payload)
        assert response.status_code == 409

    async def test_register_invalid_email_returns_422(self, client):
        response = await client.post("/api/users/register", json={
            "email": "gecersiz-email",
            "password": "Pass123!"
        })
        assert response.status_code == 422
```

### 4.4 Coverage Konfigürasyonu

```toml
# pyproject.toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
addopts = "--cov=src --cov-report=term-missing --cov-fail-under=80"

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "if __name__ == .__main__.:",
    "raise NotImplementedError",
]
```

**Coverage eşiği:** %80 minimum. Bu, CI'da otomatik kontrol edilir. Altına düşerse pipeline durur.

### 4.5 Yalancı Pozitif Testleri Önleme

Testler pass oluyor ama davranış yanlış — bu Seviye 4'ün en tehlikeli tuzağıdır. Testlere güvenin temeli, testlerin gerçekten bir şeyi ölçmesidir.

**Yalancı pozitif testi tespit etme:**

```python
# ❌ Kötü test — her zaman pass olur, hiçbir şeyi test etmez
def test_create_user():
    user = create_user("test@test.com", "pass")
    assert user is not None  # None dönmediği sürece hep geçer

# ✅ İyi test — davranışı spesifik olarak doğrular
def test_create_user_stores_hashed_password():
    user = create_user("test@test.com", "plaintext_pass")
    assert user.password != "plaintext_pass"          # plaintext saklanmadı
    assert len(user.password) == 60                   # bcrypt hash uzunluğu
    assert user.password.startswith("$2b$")           # bcrypt formatı
```

**Kural:** Her test en az bir `assert` içermeli ve o assert başarısız olabilmeli. Başarısız olamayan bir test, test değildir.

**Test sağlamlığını doğrulamak için:** Yeni bir test yazdığında, implementasyonu geçici olarak boz ve testin fail olup olmadığını kontrol et. Fail olmuyorsa test yanlış yazılmıştır.

```bash
# Implementasyonu boz, testi çalıştır, fail olmalı
# Sonra implementasyonu düzelt, test tekrar pass olmalı
# Bu döngü testin gerçekten çalıştığını kanıtlar
```

### 4.6 AI'a Test Yazdırma

CLAUDE.md'de şunu belirt:

> "Yeni bir fonksiyon veya endpoint implement ettiğinde, tests/ klasöründe karşılık gelen test dosyasını da yaz. Testi önce yaz, sonra implementasyonu. Her test: happy path + en az bir edge case + hata durumu içermeli."

Test-first yaklaşımı AI için güçlü bir kısıttır — AI önce testten neyin bekleneceğini anlıyor, sonra bunu karşılayan kodu yazıyor.

---

## 5. Task / Spec Yazma Rehberi

Spec, Seviye 4'teki en kritik beceridir. Kötü spec = kötü output. İyi spec = doğrudan çalışan kod.

### 5.1 Task Dosyası Şablonu

```markdown
# Task: [Başlık]

**Tarih:** YYYY-MM-DD
**Öncelik:** Yüksek / Orta / Düşük
**Tahmini süre:** [kendi tahminin]

---

## Amaç

[Tek paragraf. Ne yapılacak ve neden yapılıyor.]

## Bağlam

[AI'ın bilmesi gereken arka plan. Hangi dosyalar etkilenecek?
Mevcut sistemde bu nereye oturuyor? Bağımlılıklar neler?]

## Kabul Kriterleri

Bu task şu koşullar sağlandığında tamamlanmış sayılır:

- [ ] [Ölçülebilir kriter 1]
- [ ] [Ölçülebilir kriter 2]
- [ ] [Ölçülebilir kriter 3]

## Definition of Done

- [ ] Tüm testler pass (CI yeşil)
- [ ] Lint hataları yok
- [ ] Yeni fonksiyonların unit testi yazıldı
- [ ] Yeni endpoint'lerin integration testi yazıldı
- [ ] .env.example güncellendi (gerekiyorsa)
- [ ] docs/api güncellendi (gerekiyorsa)
- [ ] TODO veya debug print bırakılmadı

## Kapsam Dışı

[Neyin bu task'ta YAPILMAYACAĞINI yaz. Bu kritik —
AI scope creep yapar, sen sınırı çiz.]

## Riskler ve Dikkat Edilecekler

- [Risk 1]: [Nasıl yönetilecek]
- [Risk 2]: [Nasıl yönetilecek]

## Teknik Notlar

[Varsa tercih edilen yaklaşım, kullanılacak library,
kaçınılacak pattern. Yoksa boş bırak — AI'a alan ver.]
```

### 5.2 İyi ve Kötü Spec Karşılaştırması

**❌ Kötü Spec:**

```
Kullanıcı login sistemi ekle.
```

**✅ İyi Spec:**

```markdown
## Amaç

Email + şifre ile kullanıcı girişi endpoint'i implement et.
Başarılı girişte JWT access token (15dk) ve refresh token (7gün) dönsün.

## Kabul Kriterleri

- [ ] POST /api/auth/login endpoint'i çalışıyor
- [ ] Geçerli kimlik bilgileri → 200 + {access_token, refresh_token}
- [ ] Hatalı şifre → 401 + {"error": "invalid_credentials"}
- [ ] Var olmayan email → 401 (aynı hata mesajı, enumeration önleme)
- [ ] 5 başarısız deneme → 429, 15dk blokaj
- [ ] access_token payload'ında user_id ve email var

## Kapsam Dışı

- Sosyal login (Google, GitHub) bu task'ta yok
- Şifre sıfırlama bu task'ta yok
- Remember me özelliği bu task'ta yok
```

### 5.3 Büyük Feature'ları Parçalama

Büyük bir özelliği tek task olarak verme. Parçala:

```
❌ Task: Ödeme sistemi ekle

✅ Ayrıştırılmış:
Task 01: Stripe webhook endpoint'i kur
Task 02: Ödeme intent oluşturma servisi
Task 03: Başarılı ödeme event handler'ı
Task 04: Başarısız ödeme retry mantığı
Task 05: Ödeme geçmişi listeleme endpoint'i
```

**Kural:** Bir task 4 saatten uzun sürecekse (AI süresi değil, senin review süren dahil), parçala.

---

## 6. Spec Kalite Değerlendirmesi

Spec yazmak beceri ister. AI yanlış bir şey ürettiyse, çoğunlukla spec'te bir boşluk vardır. Bu bölüm, spec'ini AI'ya göndermeden önce değerlendirmeni sağlar.

### 6.1 Spec Kalite Puanlama Çerçevesi

Her spec'i göndermeden önce şu 5 soruyu sor. Her "evet" 1 puan:

| Soru                              | Açıklama                                                                      |
| --------------------------------- | ----------------------------------------------------------------------------- |
| **1. "Bitti" ölçülebilir mi?**    | Kabul kriterleri var ve her biri pass/fail olarak kontrol edilebilir          |
| **2. Kapsam sınırı net mi?**      | "Kapsam dışı" bölümü en az 2 madde içeriyor                                   |
| **3. Hata durumları tanımlı mı?** | Sadece happy path değil, hatalı girdi ve edge case'ler belirtilmiş            |
| **4. Bağlam yeterli mi?**         | AI, hangi dosyaların etkileneceğini ve bağımlılıkları bilerek başlayabilir    |
| **5. Teknik belirsizlik yok mu?** | Birden fazla yoruma açık ifade yok ("uygun şekilde", "gerekirse", "vb." gibi) |

**Puan yorumu:**

- 5/5 → Gönder
- 3-4/5 → Eksik maddeleri düzelt, sonra gönder
- 0-2/5 → Spec'i yeniden yaz

### 6.2 Spec'teki Tehlikeli İfadeler

Şu ifadeler spec'te görünüyorsa AI yanlış anlayacaktır:

| ❌ Tehlikeli ifade          | ✅ Yerine ne yaz                                 |
| --------------------------- | ------------------------------------------------ |
| "uygun şekilde handle et"   | "404 döndür ve log'a yaz"                        |
| "gerekirse validation ekle" | "email formatını doğrula, geçersizse 422 döndür" |
| "basit bir şey yap"         | "tek fonksiyon, max 20 satır"                    |
| "şu anki yaklaşıma benzer"  | ilgili dosyayı açıkça referans ver               |
| "vb.", "gibi şeyler"        | tam liste ver                                    |
| "iyi performans"            | "< 200ms response time"                          |

### 6.3 Spec Sonrası Kontrol: Plan İste

Spec'i AI'ya gönderdikten sonra, implementasyona başlamadan önce bir adım ekle:

```
tasks/active/2024-01-15-login.md dosyasındaki task'ı implement et.
Önce bana implementasyon planını listele. Onay verene kadar kod yazma.
```

AI'ın planı yanlış anlamış olup olmadığını kodu görmeden tespit edersin. Bu adım, uzun bir implementasyonun tamamen yanlış yönde gitmesini önler.

**Planı değerlendirirken şunlara bak:**

- Kabul kriterlerinin her biri planda karşılanıyor mu?
- Kapsam dışı bıraktığın şeyler plana girmiş mi?
- Tahmin etmediğin bir dosyaya dokunacak mı?

Planda sorun varsa, kodu değil spec'i düzelt. Sonra tekrar plan iste.

### 6.4 Spec Retrospektifi

Her tamamlanan task'ta `tasks/done/` dosyasına şunu ekle:

```markdown
## Spec Retrospektifi

- Spec kalite puanı: X/5
- AI planı ilk seferinde doğru anladı mı? Evet / Hayır
- Hangi kısım yanlış anlaşıldı? [varsa]
- Spec'te hangi ifade belirsiz çıktı? [varsa]
- Bir sonraki benzer task için not: [varsa]
```

Bu log zamanla spec yazma kaliteni artırır ve hangi tür görevlerde hangi tür belirsizliklerin oluştuğunu görürsün.

---

## 7. Günlük Çalışma Ritmi ve Workflow

### 7.1 Günlük Rutin

**Sabah (15 dk):**

```
1. tasks/active/ klasörüne bak
2. Öncelikleri güncelle
3. Bugün yapılacak task'ı seç
4. Task dosyasını aç, spec kalite puanını kontrol et
5. Claude Code'u başlat, CLAUDE.md oku direktifini ver
```

**Task çalışması:**

```
1. /task komutu ile task dosyasını AI'ya ver
2. AI'ın planı önermesini bekle
3. Planı oku — kodu değil, planı (mantıklı mı kontrol et)
4. Onay ver
5. AI implement ederken başka şeyle ilgilen
6. Test sonuçlarını bekle
7. Reviewer agent'ı çalıştır
8. BLOCKER yoksa /ship
```

**Akşam (10 dk):**

```
1. tasks/active → tasks/done (tamamlananları taşı)
2. Spec retrospektifini doldur
3. Yeni bulguları backlog'a ekle
4. Yarın için öncelik sırala
```

### 7.2 Feature Geliştirme Akışı

```
[Fikir / İstek]
       │
       ▼
[/task → Spec yaz]
       │
       ▼
[Spec kalite puanı: 5/5?]
    ┌──┴──┐
   Evet  Hayır
    │      │
    ▼      ▼
[Planı iste] [Spec'i düzelt]
    │
[Planı onayla]
    │
    ▼
[AI implement eder]
    │
    ▼
[Testler otomatik çalışır]
    │
 ┌──┴──┐
Pass   Fail
 │      │
 ▼      ▼
[/review] [AI düzeltir]
 │
┌──┴──┐
Temiz  BLOCKER
 │      │
 ▼      ▼
[/ship] [AI düzeltir]
```

### 7.3 AI'a Görev Verme Dili

Seviye 4'te AI'ya konuşur gibi değil, direktif verir gibi yazarsın.

**❌ Seviye 2 dili:**

```
Hmm, belki burada bir validation ekleyebiliriz?
Ya da şöyle bir şey deneyelim mi acaba?
```

**✅ Seviye 4 dili:**

```
tasks/active/2024-01-15-email-validation.md dosyasındaki
task'ı implement et. Önce planı sun, onay ver, sonra yaz.
Her yeni fonksiyon için test yaz. Definition of Done'a uy.
```

### 7.4 Paralel Çalışma

Seviye 4'ün gücü: AI çalışırken sen başka şey yapabilirsin.

```
09:00 — Task A'yı AI'ya ver
09:05 — Kahveni al, e-postalarına bak
09:45 — Testlerin geçip geçmediğine bak
09:50 — Reviewer çalıştır, BLOCKER yoksa PR aç
10:00 — Task B'yi AI'ya ver
10:05 — Task A'nın PR review'unu yap (başka biri varsa)
...
```

---

## 8. Code Review ve Doğrulama Sistemi

Seviye 4'te "her satırı okuma" yerine "anomali avı" yaparsın.

### 8.1 Üç Katmanlı Doğrulama

```
Katman 1: Otomatik (her commit)
  → Lint, format kontrolü
  → Unit testler
  → Integration testler
  → Coverage kontrolü

Katman 2: AI Reviewer (her PR)
  → reviewer agent çalıştır
  → BLOCKER var mı?

Katman 3: İnsan (sadece BLOCKER veya kritik değişiklik)
  → Güvenlik kritik kısımlar
  → DB migration
  → Mimari karar değişikliği
```

### 8.2 Reviewer Agent'ı Çalıştırma

```bash
# Claude Code'da
/review
```

Reviewer agent BLOCKER döndürüyorsa: AI'a düzeltmesini söyle, spec'e neden BLOCKER olduğunu ekle (bir sonraki benzer task için bağlam).

### 8.3 Ne Zaman Kendin Okursun

Seviye 4'te kodu okumayı tamamen bırakmıyorsun — ama amacın değişiyor.

**Kodu kendin oku:**

- Reviewer BLOCKER bulduğunda (nedenini anlamak için)
- Migration dosyaları
- Auth ve güvenlik kritik kod
- İlk kez eklenen yeni bir dış bağımlılık

**Kodu okuma:**

- Testler pass olduğunda
- Reviewer "✅ Merge için hazır" dediğinde
- Rutin feature implementasyonu

### 8.4 Doğrulama Log'u

Her task tamamlandığında `tasks/done/` dosyasına şunu ekle:

```markdown
## Doğrulama Sonucu

- Testler: ✅ 24/24 pass
- Coverage: ✅ %84
- Reviewer: ✅ 0 BLOCKER, 2 WARNING (kabul edildi)
- Manuel inceleme: Gerek duyulmadı
```

---

## 9. CI/CD ve Otomasyon

### 9.1 GitHub Actions Pipeline

Her PR'da otomatik çalışan pipeline. Bunu bir kez kur, bir daha düşünme.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: testpass
          POSTGRES_DB: testdb
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: pip install -e ".[dev]"

      - name: Lint
        run: ruff check .

      - name: Type check
        run: mypy src/

      - name: Test
        run: pytest --cov=src --cov-fail-under=80
        env:
          DATABASE_URL: postgresql://postgres:testpass@localhost/testdb

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

### 9.2 Pre-commit Hook'ları

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.1.0
    hooks:
      - id: ruff
      - id: ruff-format

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: detect-private-key
```

```bash
# Bir kez kur
pre-commit install
```

### 9.3 PR Template

```markdown
# .github/pull_request_template.md

## Değişiklik Özeti

[Ne yapıldı, neden yapıldı]

## Task Referansı

Closes: [task dosya adı]

## Test Edildi

- [ ] Unit testler pass
- [ ] Integration testler pass
- [ ] Coverage %80 üzerinde

## Definition of Done

- [ ] Lint temiz
- [ ] .env.example güncellendi (gerekiyorsa)
- [ ] Docs güncellendi (gerekiyorsa)
- [ ] TODO veya debug satırı yok

## Reviewer Çıktısı

BLOCKER: 0 | WARNING: 0
```

---

## 10. Context Yönetimi

AI'ın "hafızası" yoktur. Her session sıfırdan başlar. Bu, Seviye 4'ün en sık göz ardı edilen teknik gerçeğidir. Context yönetimi kötü yapılırsa AI tutarsız kararlar alır, önceki kararları bilmeden yeni kod yazar ve çelişkili implementasyonlar üretir.

### 10.1 Session Başında Context Kurma

Her yeni Claude Code session'ında şu sırayı uygula:

```
1. CLAUDE.md'yi oku: "CLAUDE.md dosyasını oku ve projeyi anla"
2. Aktif task'ı göster: "tasks/active/ klasörüne bak, bugün ne var?"
3. İlgili bağlamı ekle: "Bu task src/services/user_service.py ile ilgili,
   önce o dosyayı oku"
4. Sonra görevi ver
```

Bu 4 adım atlanırsa AI, projenin mevcut durumunu bilmeden implement etmeye başlar.

### 10.2 CLAUDE.md'yi Canlı Tut

CLAUDE.md, projenin büyümesiyle birlikte güncellenmelidir. Her önemli karar CLAUDE.md'ye yansımalıdır.

**Ne zaman güncellenir:**

| Olay                             | CLAUDE.md'ye eklenecek                   |
| -------------------------------- | ---------------------------------------- |
| Yeni bir dış servis entegrasyonu | Servis adı, kullanım amacı, kısıtlamalar |
| Mimari karar değişikliği         | Karar ve gerekçe                         |
| Tekrarlayan AI hatası            | "X yaparken Y yapma, çünkü Z"            |
| Yeni dosya/klasör standardı      | Nereye ne gideceği                       |
| Performans kısıtlaması           | Eşik değerleri                           |

**Kötü CLAUDE.md işareti:** 3 ay önce yazıldı ve hiç güncellenmedi. Proje büyüdükçe CLAUDE.md de büyümeli.

### 10.3 Uzun Session'larda Context Tazeleme

Claude Code session'ları uzadıkça AI'ın context penceresi dolar ve eski bilgiler dışarı çıkar. Bunu önlemek için:

**Belirti:** AI, daha önce konuşulan bir şeyi "bilmiyormuş" gibi davranmaya başlıyor veya daha önce verilen kararlara aykırı kod üretiyor.

**Çözüm — Session'ı periyodik olarak sıfırla:**

```
Yeni session başlat.
"CLAUDE.md oku. tasks/done/son-5-task/*.md dosyalarını oku.
Şu an nerede olduğumuzu anla, sonra tasks/active/guncel-task.md ile devam et."
```

**Pratik kural:** Bir session'da 3'ten fazla büyük task tamamlandıysa veya 2 saatten uzun süredir çalışıyorsa, yeni session açmayı düşün.

### 10.4 Görev Spesifik Bağlam Dosyaları

Karmaşık görevler için task dosyasının yanına bir bağlam dosyası yaz:

```markdown
# tasks/active/2024-01-15-odeme-sistemi-context.md

## Bu Görevle İlgili Dosyalar

- src/services/payment_service.py — mevcut boş servis
- src/models/order.py — Order modeli, ödeme alanları yok henüz
- tests/integration/test_payment_api.py — henüz yok, oluşturulacak

## Geçmiş Kararlar

- Stripe seçildi (bkz: docs/decisions/003-payment-provider.md)
- Webhook'lar için ayrı bir servis yazılmayacak, payment_service içinde kalacak

## Dikkat: Değiştirme

- src/models/user.py — ödeme ile ilgisi yok, dokunma
- migrations/ — migration'ları sen yazma, ben yazacağım
```

Bu dosyayı task dosyasıyla birlikte AI'ya ver: bağlam kurma süresini kısaltır ve yanlış dosyalara dokunma riskini ortadan kaldırır.

### 10.5 ADR: Kararları Kalıcı Hale Getir

Architecture Decision Record (ADR), "neden böyle yaptık?" sorusunun cevabını saklar. AI yeni bir session'da aynı soruyu tekrar sormaz.

```markdown
# docs/decisions/003-payment-provider.md

## Karar: Stripe kullanılacak

**Tarih:** 2024-01-10
**Durum:** Kabul edildi

### Bağlam

Ödeme sistemi için sağlayıcı seçimi gerekiyordu.
Alternatifler: Stripe, iyzico, PayTR

### Karar

Stripe seçildi.

### Gerekçe

- Webhook altyapısı en olgun olan
- Test modu gerçekçi
- Türkiye'de yasal olarak kullanılabilir
- Dokümantasyonu en kapsamlı

### Sonuçlar

- EUR/USD bazlı işlemler için döviz kuru yönetimi gerekecek
- iyzico'ya geçiş gerekirse payment_service soyutlaması kolaylaştırır
```

**Kural:** Bir karar verdiğinde, o kararı bir ADR dosyasına yaz ve CLAUDE.md'deki "Mimari Kararlar" bölümüne referans ekle.

---

## 11. Başarısızlık Modları ve Kurtarma

Seviye 4 denemeleri çoğunlukla aynı birkaç nedenle çöker. Bu bölüm, o nedenleri önceden tanımanı ve hızlıca toparlanmanı sağlar.

### 11.1 Başarısızlık Modu 1: AI Context Kaybı

**Belirtiler:**

- AI daha önce konuştuğunuz bir şeyi "bilmiyorum" diyor
- Önceki kararlara aykırı implementasyon üretiyor
- Var olan bir fonksiyonu yeniden yazıyor

**Kök neden:** Session çok uzadı, context penceresi doldu.

**Kurtarma:**

```
1. Session'ı kapat
2. Yeni session aç
3. "CLAUDE.md oku. tasks/done/ son 3 task'ı oku.
    Şu an nerede olduğumuzu anla." direktifi ver
4. Sonra devam et
```

**Önlem:** Her 2-3 büyük task'tan sonra session'ı sıfırla. CLAUDE.md'yi güncel tut.

---

### 11.2 Başarısızlık Modu 2: Spec Scope Creep

**Belirtiler:**

- AI kapsam dışı bıraktığın şeyleri implement etmiş
- Beklediğinden çok daha fazla dosya değişmiş
- "Bunu da ekledim, faydalı olur diye düşündüm" mesajı

**Kök neden:** Spec'te kapsam dışı bölümü eksik veya yetersiz.

**Kurtarma:**

```
1. git diff ile nelerin değiştiğini gör
2. İstenmeyenleri geri al: git checkout -- dosya.py
3. Spec'e "Kapsam Dışı" bölümü ekle veya genişlet
4. Tekrar ver: "Sadece şu kabul kriterlerini karşıla: [liste]"
```

**Önlem:** Her spec'te "Kapsam Dışı" bölümü zorunlu. "X bu task'ta yok" satırları scope creep'i önemli ölçüde azaltır.

---

### 11.3 Başarısızlık Modu 3: Yalancı Pozitif Test Suite

**Belirtiler:**

- Testler pass oluyor ama uygulamada açıkça yanlış davranış var
- AI'ın ürettiği testler, AI'ın ürettiği kodu test ediyor (dairesel test)
- Test suite'e eklenen her test hemen pass oluyor, hiç fail olmuyor

**Kök neden:** Testler davranışı değil, implementasyonun iç yapısını test ediyor.

**Kurtarma:**

```
1. Şüpheli testi al
2. Testin assert ettiği değeri manuel olarak yanlış yap
3. Testi çalıştır — fail olması lazım
4. Fail olmuyorsa test anlamsız — sil ve yeniden yaz
```

**Önlem:** CLAUDE.md'ye şunu ekle:

> "Test yazdıktan sonra, implementasyonu geçici olarak boz ve testin fail olduğunu doğrula. Fail olmayan test kabul edilmez."

---

### 11.4 Başarısızlık Modu 4: Definition of Done Kayması

**Belirtiler:**

- "Neredeyse bitti, sadece testler eksik" durumu tekrar ediyor
- DoD maddeleri "sonra tamamlarım" diye erteleniyor
- Technical debt hızla biriküyor

**Kök neden:** DoD, gerçek bir engel değil, isteğe bağlı bir checklist gibi davranılıyor.

**Kurtarma:**

```
1. Birikmiş DoD borçlarını listele
2. Her biri için bir chore task aç
3. Backlog'a ekle, öncelikleri belirle
4. CI pipeline'a DoD kontrollerini ekle (mümkün olanları)
```

**Önlem:** DoD, CI pipeline'ın bir parçası olmalı. Coverage kontrolü, lint zorunluluğu gibi otomatik kontroller DoD'u "isteğe bağlı" olmaktan çıkarır.

---

### 11.5 Başarısızlık Modu 5: Aşırı Bağımlılık Tuzağı

**Belirtiler:**

- AI olmadan hiçbir şey yapamaz hale geldin
- AI'ın ürettiği kodu hiç anlamıyorsun
- Bir şeyler ters gittiğinde ne yapacağını bilmiyorsun

**Kök neden:** Anlama adımı atlandı. Seviye 4 kodu okumamayı değil, kodu okuma amacını değiştirmeyi söyler.

**Kurtarma:**

```
1. Bir hafta boyunca her task'ta sadece plan aşamasını kendin yap
2. AI implementasyonunun arkasındaki "neden"i anlayıncaya kadar
   reviewer BLOCKER bulgularını kendin oku
3. Sistemin kritik kısımlarını (auth, ödeme, veri katmanı) bir kez
   kendin yaz — sadece anlamak için
```

**Önlem:** Seviye 4 hedefi anlayışı kaybetmek değil, okuma amacını "doğru mu?" dan "anomali var mı?" ya dönüştürmektir. Temel anlayış her zaman korunmalıdır.

---

## 12. Maliyet ve Hız Dengesi

Seviye 4'te her API çağrısı maliyeti var. Model seçimi ve workflow tasarımı bu maliyeti direkt etkiler. Akıllıca yapılandırılmış bir sistem aynı kalitede çıktıyı çok daha az maliyetle üretir.

### 12.1 Model Hiyerarşisi ve Kullanım Senaryoları

Her görev için en güçlü modeli kullanmak hem yavaş hem maliyetlidir. Görevin karmaşıklığına göre model seç:

| Model                 | Ne Zaman Kullan                                                               | Kaçın                                      |
| --------------------- | ----------------------------------------------------------------------------- | ------------------------------------------ |
| **claude-opus-4-5**   | Mimari kararlar, karmaşık refactor, belirsiz spec'in netleştirilmesi          | Rutin feature implementasyonu, test yazımı |
| **claude-sonnet-4-6** | Standart feature implementasyonu, integration test yazımı                     | Basit görevler için gereksiz maliyet       |
| **claude-haiku-4-5**  | Code review (reviewer agent), lint açıklaması, commit mesajı, basit unit test | Karmaşık mimari kararlar                   |

**Pratik kural:** Reviewer agent'ını mutlaka Haiku ile çalıştır. Günde onlarca PR review çalışacak — buradaki maliyet farkı zamanla çok önemli olur.

### 12.2 Maliyeti Yükselten Davranışlar

Şu davranışlar hem yavaşlatır hem maliyeti artırır:

**❌ Sohbet modu ile implement etme:**

```
"Şunu eklesek nasıl olur?"
"Hmm, peki ya şöyle?"
"Aslında şu yaklaşım daha iyi olabilir..."
```

Her gidiş-dönüş token tüketir. Spec'i önce yaz, sonra bir kez gönder.

**❌ Belirsiz spec ile başlama:**
Belirsiz spec → AI yanlış anlıyor → Sen düzeltiyor → AI tekrar yazıyor.
Bu döngü hem zaman hem maliyet açısından en pahalı senaryo.

**❌ Çok büyük task:**
Tek seferde tüm ödeme sistemini yazmaya çalışmak, uzun context → yüksek maliyet ve daha fazla hata.

**✅ Bunun yerine:**

- Spec'i önce yaz, sonra gönder (tek çalıştırma)
- Büyük task'ları parçala (küçük context = düşük maliyet)
- Tekrarlayan görevler için slash komutları kullan

### 12.3 Hız Optimizasyonu

Seviye 4'te hızı belirleyen şey AI değil, sen ve sistem tasarımısın.

**Hızı düşüren faktörler ve çözümler:**

| Yavaşlatan                                            | Çözüm                                                                  |
| ----------------------------------------------------- | ---------------------------------------------------------------------- |
| Her session'da bağlamı yeniden anlatmak               | CLAUDE.md'yi güncel tut                                                |
| Planı onaylamadan beklemek                            | Planı asenkron oku — AI çalışırken başka şey yap                       |
| Reviewer BLOCKER'larını tek tek düzeltmek             | Tüm BLOCKER'ları listeleyip tek seferinde düzeltmesini söyle           |
| Test hatalarını teker teker debug etmek               | "Tüm test hatalarını listele, önce kök nedeni analiz et, sonra düzelt" |
| Aynı tür task için her seferinde spec sıfırdan yazmak | Benzer task'lar için şablon oluştur                                    |

### 12.4 Task Başına Maliyet Tahmini

Hangi operasyonun ne kadar token tükettiğini bilmek, workflow'unu optimize etmeni sağlar:

| Operasyon                    | Yaklaşık Token Tüketimi | Öneri                            |
| ---------------------------- | ----------------------- | -------------------------------- |
| CLAUDE.md okuma              | ~500-2000               | Her session başında bir kez yap  |
| Küçük task implementasyonu   | ~5.000-15.000           | Haiku ile değil Sonnet ile yap   |
| Büyük task implementasyonu   | ~20.000-60.000          | Task'ı parçala                   |
| Code review (reviewer agent) | ~3.000-8.000            | Haiku kullan                     |
| Test yazımı                  | ~4.000-12.000           | Implementasyonla birlikte yaptır |
| Commit mesajı                | ~500-1.500              | Haiku kullan                     |

> **Not:** Bu değerler yaklaşıktır ve proje büyüklüğüne, kod karmaşıklığına göre değişir. Kendi projende birkaç task sonrası gerçek değerleri gözlemle.

### 12.5 Maliyet İzleme

Projenin büyümesiyle birlikte API maliyetlerini takip et. Aşağıdaki işaretler maliyetin kontrol dışına çıktığını gösterir:

- Her task'ta çok fazla gidiş-dönüş var → Spec kalitesini artır
- Reviewer çok sık BLOCKER buluyor → Spec'e daha fazla kısıt ekle
- Session'lar çok uzuyor → Daha sık sıfırla, daha küçük task'lar yaz

---

## 13. Seviye 4 Olgunluk Kontrol Listesi

Projen şu kriterleri karşıladığında gerçek anlamda Seviye 4'tesin:

### Yapısal Hazırlık

- [ ] `.claude/` klasörü kurulu ve CLAUDE.md dolu
- [ ] CLAUDE.md son 2 haftada en az bir kez güncellendi
- [ ] Sub-agent reviewer tanımlı ve Haiku modeli kullanıyor
- [ ] Slash komutları (`/ship`, `/task`, `/review`) çalışıyor
- [ ] `tasks/` klasörü aktif kullanılıyor, done/ kısmında retrospektifler var
- [ ] CI pipeline çalışıyor, PR olmadan merge yok
- [ ] ADR dosyaları kritik kararları belgeliyor

### Test Altyapısı

- [ ] Unit testler var ve çalışıyor
- [ ] Integration testler var ve gerçek DB ile çalışıyor
- [ ] Coverage %80 üzerinde, CI'da kontrol ediliyor
- [ ] Test isimlendirme standardı uygulanıyor
- [ ] Her yeni fonksiyon/endpoint için test yazılıyor (AI tarafından)
- [ ] Testlerin fail olabildiği doğrulandı (yalancı pozitif yok)

### Spec Kalitesi

- [ ] Her spec'in kabul kriterleri var ve ölçülebilir
- [ ] Her spec'in "Kapsam Dışı" bölümü var
- [ ] Spec'ler gönderilmeden önce 5/5 puan kontrolünden geçiyor
- [ ] Planı onaylatma adımı her task'ta uygulanıyor
- [ ] Spec retrospektifleri doldurularak spec kalitesi iyileşiyor

### Workflow

- [ ] Her task bir spec dosyasına dönüşüyor
- [ ] AI kodu sen review etmeden önce reviewer agent geçiyor
- [ ] BLOCKER yoksa kodu okumadan merge edebiliyorsun
- [ ] Günlük rutin oturmuş: sabah öncelik, akşam retrospektif
- [ ] Büyük task'lar parçalanıyor, tek task 4 saati aşmıyor

### Context Yönetimi

- [ ] Her session başında CLAUDE.md okuma direktifi veriliyor
- [ ] 2-3 büyük task sonrası session sıfırlanıyor
- [ ] Karmaşık task'lar için bağlam dosyası yazılıyor
- [ ] ADR dosyaları CLAUDE.md'de referans gösteriliyor

### Maliyet ve Hız

- [ ] Reviewer agent Haiku modeli kullanıyor
- [ ] Sohbet modunda implement edilmiyor, spec sonra gönderiliyor
- [ ] Task başına token tüketimi makul seviyelerde

### Zihin Modu

- [ ] "Bakalım ne yapmış" yerine "testler pass mı?" diyorsun
- [ ] Hatalı output için önce spec'i kontrol ediyorsun
- [ ] AI çalışırken başka bir şeyle ilgilenebiliyorsun
- [ ] Kodu okuma amacın "doğru mu?" değil "anomali var mı?"
- [ ] AI'ın yanlış yaptığı her şeyde önce spec'e bakıyorsun

### Kırmızı Bayraklar (Hâlâ Seviye 3'tesin)

- Her diff'i okuyorsun → Test coverage'ını artır, reviewer agent ekle
- AI'ya çok sık müdahale ediyorsun → Plan onaylatma adımını uygula
- Testler bazen geçiyor bazen geçmiyor → Test izolasyonunu düzelt
- "Bu feature'ı kendim yazardım daha hızlı" → Spec yazma hızın artacak; bu geçici
- AI sürekli kapsam dışına çıkıyor → Spec'e "Kapsam Dışı" bölümü ekle
- Session başında AI projeyi bilmiyor gibi davranıyor → Context yönetimini uygula

---

## Kapanış Notu

Seviye 4'ü tek bir kılavuz okuyarak değil, sistemi uygulayarak öğrenirsin. İlk birkaç task'ta spec yazmak yavaş gelecek, reviewer'ı ayarlamak zaman alacak, context yönetimi fazla adım gibi hissettirdi. Bu normaldir.

Kılavuzu bir kez uygula. Sonra `tasks/done/` klasörüne bak: hangi bölümlerde BLOCKER çıktı, hangi spec'lerde scope creep oldu, hangi session'larda context kayboldu. O noktalara odaklan.

Zamanla spec yazma hızın artar. Reviewer'ın BLOCKER'ları azalır. Session yönetimi otomatik hale gelir. Paralel çalışma doğal gelmeye başlar.

Asıl hedef değişmez: Sabah bilgisayarının başına oturduğunda kod yazmak yerine **ne olmasını istediğini yazmak.**

---

_Dan Shapiro'nun "5 Levels" çerçevesi baz alınarak hazırlanmıştır._
_Versiyon 2.0 — Spec kalitesi, context yönetimi, başarısızlık modları ve maliyet dengesi eklendi._
