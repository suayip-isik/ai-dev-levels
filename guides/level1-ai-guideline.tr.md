# Seviye 1 AI Destekli Geliştirme Kılavuzu

### Spicy Autocomplete: AI'ı Güçlü Arama Motoru Olarak Kullanmak

> **Bu kılavuz, Dan Shapiro'nun 5 Seviye serisinin giriş kitabıdır.**
> Diğer kılavuzlarla birlikte bir seri oluşturur.
>
> **Seviye 1'in özü:** Kodu hâlâ sen yazıyorsun.
> AI bir asistan — bilgi kaynağı, kod snippet sağlayıcı,
> hata açıklayıcı. Rolün değişmedi, araç kutun genişledi.

---

## Bu Seri Hakkında

| Kılavuz                                                  | Seviye       | Rol                      | Bottleneck            |
| -------------------------------------------------------- | ------------ | ------------------------ | --------------------- |
| **Bu kılavuz**                                           | **Seviye 1** | **Geliştirici, AI araç** | **Bilgi erişim hızı** |
| [Seviye 2 Kılavuzu](../guides/level2-ai-guideline.tr.md) | Seviye 2     | Geliştirici + AI         | Yazma hızı            |
| [Seviye 3 Kılavuzu](../guides/level3-ai-guideline.tr.md) | Seviye 3     | Geliştirici → Yönetici   | Review kapasitesi     |
| [Seviye 4 Kılavuzu](../guides/level4-ai-guideline.tr.md) | Seviye 4     | Yönetici → PM            | Spec netliği          |
| [Seviye 5 Kılavuzu](../guides/level5-ai-guideline.tr.md) | Seviye 5     | PM → Executive           | Doğrulama sistemi     |

---

## Nerede Duruyorsun?

**Seviye 1'desin eğer:**

- AI'ı zaman zaman kullanıyorsun ama düzenli bir alışkanlık değil
- ChatGPT veya Claude'a soru soruyorsun, cevabı kopyala-yapıştırıyorsun
- Editörde otomatik tamamlama varsa bazen kabul ediyorsun
- "AI'yı nasıl iyi kullanırım?" sorusu aklının bir köşesinde

**Seviye 0'dan geliyorsun eğer:**

- Şimdiye kadar hiç AI kodlama aracı kullanmadın
- AI'dan ne bekleneceğini bilmiyorsun
- "Güvenilir mi?", "Ne işe yarar?" sorularında belirsizlik var

**Seviye 2'ye geçmeye hazırsın eğer:**

- AI'a her gün başvuruyorsun, ara sıra değil
- Cevabı okumadan uygulamak yerine anlayarak kullanıyorsun
- "Bu snippet'i neden böyle yazdı?" sorusunu sorabiliyorsun
- AI olmadan yapabileceğin şeyleri AI ile daha hızlı yapıyorsun

---

## İçindekiler

1. [Zihin Modu: Seviye 1 Nasıl Düşünür](#1-zihin-modu)
2. [Araç Seçimi ve İlk Kurulum](#2-araç-seçimi-ve-ilk-kurulum)
3. [Temel Kullanım Senaryoları](#3-temel-kullanım-senaryoları)
4. [Soru Sorma Sanatı](#4-soru-sorma-sanatı)
5. [Kod Snippet Kullanımı](#5-kod-snippet-kullanımı)
6. [Hata Mesajlarını Çözme](#6-hata-mesajlarını-çözme)
7. [Öğrenme Aracı Olarak AI](#7-öğrenme-aracı-olarak-ai)
8. [Dokümantasyon ve Yorum Yazımı](#8-dokümantasyon-ve-yorum-yazımı)
9. [Sınırları Tanımak](#9-sınırları-tanımak)
10. [Seviye 1'in Tuzakları](#10-seviye-1in-tuzakları)
11. [Başarısızlık Modları ve Kurtarma](#11-başarısızlık-modları-ve-kurtarma)
12. [Seviye 2'ye Geçiş Hazırlığı](#12-seviye-2ye-geçiş-hazırlığı)
13. [Seviye 1 Olgunluk Kontrol Listesi](#13-seviye-1-olgunluk-kontrol-listesi)

---

## 1. Zihin Modu

### Seviye 1 Nedir, Ne Değildir

Shapiro'nun çerçevesinde Seviye 1 basit görünür: "AI'yı arama motoru gibi kullan." Ama bu tanım yanıltıcı derecede küçük. Seviye 1'i doğru uygulamak, Seviye 2'ye geçişin temelidir.

|                        | Seviye 0              | Seviye 1                        |
| ---------------------- | --------------------- | ------------------------------- |
| **AI'ya başvurma**     | Hiç ya da nadiren     | Düzenli, belirli görevler için  |
| **Nasıl kullanılır**   | Rastgele sorular      | Amaçlı, bağlamlı sorular        |
| **Cevapla ne yapılır** | Kopyala-yapıştır      | Anla, uyarla, uygula            |
| **Sonuç sahipliği**    | AI'ınki gibi hisseder | Seninki — AI sadece hızlandırdı |
| **Güven seviyesi**     | "Umarım doğrudur"     | "Kontrol ettim, doğru"          |

### Seviye 1'in Temel Denklemi

```
┌──────────────────────────────────────────────┐
│            SEVİYE 1 DENKLEMİ                 │
│                                              │
│   Doğru Soru  +  Eleştirel Okuma  =  Kazanç │
│                                              │
│   Soru kötüyse cevap işe yaramaz.           │
│   Cevabı okumadan uygulamak tehlikelidir.   │
└──────────────────────────────────────────────┘
```

### Seviye 1'de Rolün Ne Değişiyor, Ne Değişmiyor

**Değişmeyen şeyler:**

- Kodu sen yazıyorsun
- Mimari kararlar sana ait
- Neyin doğru olduğunu sen yargılıyorsun
- Kodun sorumluluğu sende

**Değişen şeyler:**

- Dokümantasyona bakan zamanda AI'ya soruyorsun
- Basit hata mesajlarını Stack Overflow yerine AI'a götürüyorsun
- Boilerplate ve tekrarlayan yapıları AI'dan alıyorsun
- Bilmediğin bir konsepti AI'a açıklatıyorsun

### Seviye 1'de Beklenti Yönetimi

AI mükemmel değildir. Seviye 1'de bunu içselleştirmek, sonraki tüm seviyelerin sağlıklı temeli olur.

**AI'ın iyi olduğu şeyler:**

- Yaygın pattern'lar ve bilinen çözümler
- Syntax yardımı ve boilerplate
- Hata mesajlarını açıklama
- Konsept açıklama ve öğretme
- Dokümantasyon ve yorum yazımı

**AI'ın kötü olduğu şeyler:**

- Güncel olmayan kütüphane versiyonları
- Projeye özgü bağlam gerektiren kararlar
- Gerçek zamanlı bilgi (son haberler, yeni sürümler)
- Çalışma zamanı davranışları ve performans tahminleri
- Güvenlik garantileri

---

## 2. Araç Seçimi ve İlk Kurulum

### 2.1 Seviye 1 İçin Araç Haritası

Seviye 1'de iki temel kullanım senaryosu vardır: soru-cevap ve satır tamamlama. Her ikisi için ayrı araçlar kullanabilirsin ya da ikisini birleştiren bir araç seçebilirsin.

**Soru-Cevap (Chat) Araçları:**

| Araç                  | Nerede         | En İyi Olduğu                          |
| --------------------- | -------------- | -------------------------------------- |
| Claude (claude.ai)    | Tarayıcı       | Uzun açıklamalar, kod analizi, öğrenme |
| ChatGPT (chatgpt.com) | Tarayıcı       | Genel sorular, hızlı cevaplar          |
| GitHub Copilot Chat   | VS Code içinde | Editörden çıkmadan sorma               |
| Cursor Chat           | Cursor içinde  | Kod dosyalarıyla entegre sorgulama     |

**Satır Tamamlama Araçları:**

| Araç           | Editör             | Açıklama                   |
| -------------- | ------------------ | -------------------------- |
| GitHub Copilot | VS Code, JetBrains | En yaygın, stabil          |
| Cursor         | Kendi editörü      | Chat + tamamlama bir arada |
| Codeium        | VS Code, JetBrains | Ücretsiz seçenek           |

**Seviye 1 için öneri:** Claude veya ChatGPT'yi tarayıcıda aç, editöründe GitHub Copilot veya Codeium kur. İki araç, iki farklı senaryo — başlamak için yeterli.

### 2.2 GitHub Copilot Kurulumu

```bash
# VS Code eklentisi
code --install-extension GitHub.copilot

# JetBrains için:
# Settings → Plugins → "GitHub Copilot" ara → Kur
```

**İlk ayarlar:**

```json
// VS Code settings.json
{
  "github.copilot.enable": {
    "*": true,
    "yaml": false, // YAML'da tamamlama kapalı (hassas config dosyaları)
    "markdown": false // Markdown'da kapalı (yazı yazarken rahatsız edici)
  },
  "editor.inlineSuggest.enabled": true
}
```

**Temel kısayollar:**

| Kısayol              | İşlev                |
| -------------------- | -------------------- |
| `Tab`                | Öneriyi kabul et     |
| `Esc`                | Öneriyi reddet       |
| `Alt+]` / `Option+]` | Sonraki öneri        |
| `Alt+[` / `Option+[` | Önceki öneri         |
| `Ctrl+Enter`         | Tüm önerileri göster |

### 2.3 Claude veya ChatGPT'yi Verimli Kullanmak

Chat araçlarını tarayıcıda kullanırken şu alışkanlıkları edin:

**Ayrı bir sekme/pencere tut:** Editörle chat arasında geçiş hızlı olsun.

**Konuşmayı kaydet:** Önemli cevapları bir not dosyasına ekle. AI konuşma geçmişini her zaman doğru hatırlamayabilir.

**Yeni konu = yeni chat:** Farklı bir konuya geçtiğinde yeni bir chat penceresi aç. Eski bağlam yeni konuyu karıştırır.

### 2.4 Satır Tamamlamayı Açıp Kapatmayı Bil

Satır tamamlama her zaman yardımcı olmaz. Şu durumlarda kapat:

```json
// VS Code settings.json — geçici kapatma
{
  "github.copilot.enable": {
    "plaintext": false, // Düz metin yazarken
    "markdown": false // Dokümantasyon yazarken
  }
}
```

Veya kısayol ile geçici devre dışı bırak:
`Ctrl+Shift+P` → "Copilot: Toggle Completions"

---

## 3. Temel Kullanım Senaryoları

Seviye 1'de AI'ı hangi senaryolarda kullanacağını bilmek, neyi bırakacağını bilmek kadar önemlidir.

### 3.1 Senaryo: Syntax Yardımı

Dil veya framework syntax'ını hatırlamak için:

```
"Python'da bir listeyi küçükten büyüğe sıralamanın
birden fazla yolu nedir? Farkları neler?"

"JavaScript'te async/await ile promise.then() arasındaki
fark nedir? Ne zaman hangisini kullanmalıyım?"

"SQL'de LEFT JOIN ile INNER JOIN farkını örnek üzerinde göster"
```

**Neden iyi:** Bu tür sorular iyi tanımlı, yanlış cevap verme olasılığı düşük.

### 3.2 Senaryo: Boilerplate İsteme

Sıfırdan yazmak istemediğin tekrarlayan yapılar için:

```
"FastAPI ile basit bir CRUD endpoint şablonu yaz.
Model: Ürün (id, isim, fiyat, stok)"

"React'ta controlled form component şablonu yaz.
Alan: email ve şifre"

"pytest ile test dosyası şablonu yaz"
```

**Ne yaparsın:** Şablonu al, projeye uyarla, her satırı anla.

### 3.3 Senaryo: Küçük Görevler

Belirli, sınırlı, iyi tanımlı görevler:

```
"Bu fonksiyona docstring yaz: [fonksiyon kodu]"

"Bu regex'in ne yaptığını açıkla: /^\d{3}-\d{4}$/"

"Bu listeyi alfabetik sırala: [liste]"

"Bu SQL sorgusunu daha okunabilir hale getir: [sorgu]"
```

**Kural:** Görev ne kadar sınırlı ve net olursa, AI cevabı o kadar güvenilir olur.

### 3.4 Senaryo: Hata Açıklama

Hata mesajını anlama — çözme değil, önce anlama:

```
"Bu Python hata mesajı ne anlama geliyor:
TypeError: 'NoneType' object is not subscriptable"

"Bu hata hangi durumlarda oluşur?
KeyError: 'user_id'"
```

Açıklamayı aldıktan sonra kendinin çöz veya çözüm de iste.

### 3.5 Senaryo: Konsept Açıklama

Bilmediğin veya tam anlamadığın teknik kavramları öğrenmek:

```
"Database index nedir, ne zaman kullanılır?
Basit bir örnekle açıkla."

"Dependency injection nedir? Python örneğiyle göster."

"REST API ile GraphQL arasındaki temel fark nedir?"
```

---

## 4. Soru Sorma Sanatı

Seviye 1'deki en kritik beceri doğru soru sormaktır. Kötü soru kötü cevap verir — bu AI'ın değil, sorunun sorunudur.

### 4.1 İyi Sorunun Üç Unsuru

```
1. BAĞLAM    → Ne üzerinde çalışıyorsun?
2. HEDEF     → Ne elde etmek istiyorsun?
3. KISIT     → Ne olmamalı, ne kullanılmamalı?
```

**Örnek:**

```
❌ "Şifreyi nasıl hash'lerim?"

✅ "Python 3.12 projemde kullanıcı şifrelerini
   veritabanına kaydetmeden önce nasıl hash'lemeliyim?
   Bcrypt veya Argon2 gibi güvenli bir yöntem arıyorum.
   Hem hash'leme hem doğrulama kodunu göster."
```

### 4.2 Soru Kalıpları

**"Nasıl yapılır?" sorusu:**

```
"[Dil/Framework]'da [ne yapmak istiyorum] için
en iyi yaklaşım nedir? [kısıt varsa ekle]"
```

**"Neden?" sorusu:**

```
"[Kod bloğu veya kavram] neden [gözlemlediğin davranış] yapıyor?
[bağlam]"
```

**"Hangisi daha iyi?" sorusu:**

```
"[A] ile [B] arasında [belirli durum] için hangisi daha uygun?
Tradeoff'ları açıkla."
```

**"Açıkla" sorusu:**

```
"Bu [kod/kavram/hata] ne yapıyor?
Benim seviyem: [yeni başlayan/orta/ileri]
Örnekle açıkla."
```

### 4.3 Bağlamı Dahil Etmek

AI seni tanımıyor. Her sohbette bağlamı sen veriyorsun:

**Proje bağlamı:**

```
"Python FastAPI projesi üzerinde çalışıyorum.
PostgreSQL veritabanı kullanıyorum.
Şu an authentication modülünü yazıyorum.
Sorum: [soru]"
```

**Seviye bağlamı:**

```
"Python'a yeni başladım. Temel OOP bilgim var.
Bana [kavram]'ı başlangıç seviyesinde açıklar mısın?"
```

**Kod bağlamı:**

```
"Şu anda bu fonksiyon var: [kod]
Buna [özellik] eklemek istiyorum."
```

### 4.4 Takip Soruları

İlk cevap yeterli olmayabilir. Takip soruları sorma çekinme:

```
"Peki bu yaklaşımın dezavantajları neler?"
"Bunu daha basit bir şekilde yazmanın yolu var mı?"
"Gerçek dünyada bu nasıl kullanılır, örnek verir misin?"
"Bu neden böyle çalışıyor? Arka planını açıkla."
```

---

## 5. Kod Snippet Kullanımı

AI'dan aldığın kod snippet'ini doğrudan projeye yapıştırmak Seviye 1'in en yaygın ve en tehlikeli alışkanlığıdır.

### 5.1 Snippet Alma ve Uygulama Protokolü

Her snippet için şu adımları uygula:

```
1. OKU    → Snippet'in ne yaptığını anla
2. KONTROL ET → Gerçekten istediğin bu mu?
3. UYARLA → Projeye özgü isimleri, değişkenleri düzenle
4. TEST ET → Çalışıyor mu? Beklenen davranışı yapıyor mu?
5. SAHİPLEN → Artık senin kodun
```

### 5.2 Snippet'i Anlamak İçin Sorular

Kodu anlamadan uygulamadan önce şunları sor — AI'ya veya kendine:

```
"Bu snippet'in her satırı ne yapıyor?
[snippet]
Satır satır açıkla."
```

Özellikle şunlara dikkat et:

```
□ Import edilen kütüphaneler neler? Projemde var mı?
□ Hardcoded değer var mı? Değiştirmem gerekiyor mu?
□ Hata durumları handle ediliyor mu?
□ Güvenlik kritik bir şey var mı? (SQL, kullanıcı girdisi)
□ Hangi Python/JS/vb. versiyonunu varsayıyor?
```

### 5.3 Kütüphane Versiyonu Kontrolü

AI eğitim verisindeki kütüphane versiyonlarını kullanır — bu versiyonlar eskimiş olabilir:

```bash
# Projende hangi versiyon var?
pip show requests
npm list react

# AI'ın verdiği snippet hangi versiyona ait?
# Eğer belli değilse, sor:
```

```
"Bu snippet hangi [kütüphane] versiyonu için?
Ben [X.Y.Z] kullanıyorum — uyumlu mu?"
```

### 5.4 Snippet'i Projeye Uyarlamak

AI generic kod üretir. Projene uyarlamak senin işin:

```python
# AI'dan gelen generic kod:
def get_user(user_id):
    conn = sqlite3.connect('database.db')
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))
    return cursor.fetchone()

# Projeye uyarlanmış hali:
async def get_user(db: AsyncSession, user_id: int) -> User | None:
    result = await db.execute(
        select(User).where(User.id == user_id)
    )
    return result.scalar_one_or_none()
```

Uyarlama yaparken:

- Projenin veritabanı/ORM yapısına uyarla
- Tip sistemiyle (type hints, TypeScript) uyumlu hale getir
- Projenin hata yönetimi pattern'ını kullan
- İsimlendirme convention'ına uy

---

## 6. Hata Mesajlarını Çözme

### 6.1 Hata Mesajını AI'ya Nasıl Verirsin

**Yanlış yol:**

```
"Hata var, düzelt"
```

**Doğru yol:**

```
Hata mesajı:
[tam hata metni — stack trace dahil]

Bağlam:
- Ne yapıyordum: [kısa açıklama]
- Hangi dosya/satır: [varsa]
- Son yaptığım değişiklik: [varsa]

Ne istiyorum:
Bu hatanın ne anlama geldiğini açıkla.
Olası nedenlerini listele.
```

### 6.2 Stack Trace'i Okumayı Öğrenmek

Stack trace, hatanın tam hikayesidir. AI'a sormadan önce okumayı öğren — bu temel bir geliştirici becerisidir.

```python
# Örnek stack trace:
Traceback (most recent call last):
  File "main.py", line 15, in <module>    # ← Hatanın tetiklendiği yer
    result = process_user(None)
  File "utils.py", line 8, in process_user  # ← Çağrı zinciri
    return user['name'].upper()
KeyError: 'name'                            # ← Asıl hata
```

**Okuma sırası:** Aşağıdan yukarı. Son satır asıl hata, yukarı doğru gidildikçe nerede oluştuğu görülür.

AI'ya verirken tüm stack trace'i ver — sadece son satırı değil.

### 6.3 Hata Kategorileri ve AI Güvenilirliği

| Hata Türü      | AI Güvenilirliği | Neden                  |
| -------------- | ---------------- | ---------------------- |
| Syntax hatası  | Çok yüksek       | Net, iyi tanımlı       |
| Import hatası  | Yüksek           | Kütüphane bilgisi      |
| Type hatası    | Yüksek           | Dil kuralları net      |
| Logic hatası   | Orta             | Bağlama göre değişir   |
| Race condition | Düşük            | Çalışma zamanı bağımlı |
| Ortam hatası   | Düşük            | Sisteme özel           |

### 6.4 AI Hata Çözümünü Anlamadan Uygulamama

```
❌ Yapma:
AI cevabı verdi → kopyala-yapıştır → "çalıştı, tamam"

✅ Yap:
AI cevabı verdi → ne yaptığını anla → kendi dilinde açıkla → uygula
```

Anlamadan uyguladığın düzeltme, aynı hatanın başka bir yerde tekrar oluşmasını engellemez.

---

## 7. Öğrenme Aracı Olarak AI

Seviye 1'in en değerli ama en az kullanılan tarafı budur. AI, gerçek anlamda kişiselleştirilmiş bir öğretmendir.

### 7.1 Konsept Öğrenme

```
"Recursion nedir? Fibonacci örneğiyle açıkla.
Python kodunu adım adım çalıştırarak göster."

"Big O notation'ı neden önemli?
Günlük hayattan bir analoji ver, sonra kod örneğiyle açıkla."

"REST API ile nasıl iletişim kurulur?
HTTP metodlarını (GET, POST, PUT, DELETE) örneklerle açıkla."
```

### 7.2 Kod Okuma Becerisi Geliştirme

AI'yı yabancı kodu anlamak için kullan:

```
"Bu Python kodu ne yapıyor? Her satırı açıkla:
[kod bloğu]"

"Bu fonksiyonda hangi design pattern kullanılıyor?
Bu pattern neden burada tercih edilmiş?"

"Bu SQL sorgusunu plain Türkçe'ye çevir"
```

### 7.3 Alternatif Yaklaşım Öğrenme

Tek bir yol biliyorsan, başka yolları öğren:

```
"Bu fonksiyonu şöyle yazdım: [kod]
Aynı şeyi yapmanın başka yolları var mı?
Her yaklaşımın artı ve eksilerini açıkla."
```

### 7.4 "Neden?" Sorusunun Gücü

AI'ya "nasıl" değil "neden" sormak daha derin öğrenme sağlar:

```
"Neden Python'da mutable default argument kullanmak sorun çıkarır?"
"Neden SQL'de N+1 query problemi olur?"
"Neden async/await kullanırız? Sadece hız için mi?"
```

### 7.5 Öğrenme Planı Oluşturma

```
"Python'a yeni başladım. Web geliştirme yapmak istiyorum.
Önce ne öğrenmeliyim? 3 aylık bir öğrenme yolu öner.
Her hafta ne kadar zaman ayırmalıyım?"
```

AI'ın önerisi bir başlangıç noktasıdır — tek kaynak olarak kullanma.

---

## 8. Dokümantasyon ve Yorum Yazımı

Seviye 1'de AI'ın en temiz faydalarından biri dokümantasyon ve yorum yazımında ortaya çıkar. Bu görevler zaman alır, öngörülebilirdir ve AI bunda iyidir.

### 8.1 Fonksiyon Docstring'i

```python
# Fonksiyonu yaz, AI'a docstring yaz:

def calculate_compound_interest(principal, rate, time, n=12):
    return principal * (1 + rate/n) ** (n*time)
```

```
"Bu Python fonksiyonu için Google style docstring yaz:
[fonksiyon kodu]

Şunları kapsamalı:
- Ne yapıyor (1 satır özet)
- Parametreler ve tipleri
- Return değeri ve tipi
- Örnek kullanım"
```

### 8.2 Sınıf Dokümantasyonu

```
"Bu Python sınıfı için kapsamlı docstring yaz:
[sınıf kodu]

Şunları dahil et:
- Sınıfın amacı
- Attributes
- Kullanım örneği"
```

### 8.3 Satır İçi Yorumlar

Karmaşık mantığa satır içi yorum eklemek için:

```
"Bu koda anlaşılması zor kısımlara yorum satırları ekle.
Açık olan şeyleri yorum yapmadan geç:
[kod bloğu]"
```

**Not:** AI bazen fazla yorum ekler. Gereksiz yorumları sil:

```python
# ❌ Gereksiz yorum (AI bazen bunları üretir):
x = x + 1  # x'e 1 ekle

# ✅ Faydalı yorum:
retry_count += 1  # Rate limit aşıldığında maksimum 3 deneme
```

### 8.4 README Yazımı

```
"Bu projenin README.md dosyasını yaz.
Proje: [kısa açıklama]
Stack: [teknolojiler]
Özellikler: [ana özellikler]

Şunları kapsamalı:
- Proje açıklaması
- Kurulum adımları
- Kullanım örneği
- Katkı rehberi (opsiyonel)"
```

---

## 9. Sınırları Tanımak

Seviye 1'de AI'ın neyi yapamayacağını bilmek, neyi yapabileceği kadar önemlidir.

### 9.1 AI'a Güvenmeyeceğin Durumlar

**Güncel bilgi:**

```
# Bu tür sorular için AI'ya güvenme:
"React'ın son versiyonunda neler değişti?"
"[Kütüphane] X.Y.Z sürümünde hangi API'ler deprecated?"
"[Güvenlik açığı]'nın patch'i çıktı mı?"

# Bunun yerine: Resmi dökümantasyon, GitHub releases, changelog
```

**Spesifik güvenlik garantisi:**

```
# AI'ya "bu güvenli mi?" diye sorma:
"Bu authentication kodu güvenli mi?"
→ AI "evet" diyebilir ama garanti veremez.

# Bunun yerine: OWASP kılavuzları, güvenlik audit, uzman incelemesi
```

**Karmaşık mimari kararlar:**

```
# Seviye 1'de bu tür kararlar için AI tek kaynak olmamalı:
"Mikroservis mi monolith mi kullanmalıyım?"
"Hangi veritabanı en iyisi?"

# Bunun yerine: Deneyimli geliştirici görüşü, proje gereksinimlerine göre araştırma
```

### 9.2 Doğrulama Alışkanlığı Edinmek

AI'dan aldığın her kritik bilgiyi doğrula:

| Bilgi türü          | Doğrulama kaynağı           |
| ------------------- | --------------------------- |
| Kütüphane kullanımı | Resmi dökümantasyon         |
| Güvenlik yaklaşımı  | OWASP, güvenlik kılavuzları |
| Performans iddiası  | Kendi ölçümün, benchmark    |
| Framework davranışı | Resmi dökümantasyon, test   |
| "En iyi pratik"     | Birden fazla kaynak         |

```bash
# Dökümantasyona hızlı erişim alışkanlığı:
# Python → docs.python.org
# JavaScript → developer.mozilla.org
# Kütüphane → kütüphanenin resmi sitesi
```

### 9.3 AI Cevabının Tarihlilik Sorununu Anlamak

AI'ın bilgisi belirli bir tarihe kadar günceldir. Bu önemli sonuçlar doğurur:

```
# Sorun olabilecek durumlar:
- "En yeni" veya "güncel" Python syntax'ı sorduğunda
- Yeni çıkan framework versiyonlarını sorduğunda
- Geçen yıl deprecated olan API'leri kullandığında

# Pratik çözüm:
Her önemli snippet için:
"Bu [kütüphane adı]'nın hangi versiyonu için geçerli?"
```

---

## 10. Seviye 1'in Tuzakları

### 10.1 Tuzak: Kopyala-Yapıştır Geliştirme

**Belirti:** AI cevap verdi, kopyaladın, yapıştırdın, "çalışıyor, tamam." Ne yaptığını bilmiyorsun.

**Neden tehlikeli:** Hata oluştuğunda çaresizsin. Kod tabanında ne olduğunu anlamıyorsun. Öğrenme sıfır.

**Çözüm:**

```
Her snippet için kendin sor:
"Bu kod tam olarak ne yapıyor?"
"Bu satır neden burada?"
"Bu kütüphaneye neden ihtiyaç var?"

Cevaplayamazsan AI'ya açıklat, anladıktan sonra uygula.
```

---

### 10.2 Tuzak: Her Şeyi AI'ya Sormak

**Belirti:** 2 dakikada çözebileceğin basit bir syntax sorusunu bile AI'ya götürüyorsun. Düşünmeyi bıraktın.

**Neden tehlikeli:** Problem çözme becerisi köreliyor. "Bu soruyu nasıl çözerim?" diye düşünmek yerine "AI'ya sorarım" diye düşünüyorsun.

**Çözüm:** 5 dakika kendin dene kuralı. 5 dakika kendi başına çözmeyi dene. Çözemezsen AI'ya sor. Seviye 1'de bu süre kısa — önemli olan alışkanlığın olması.

---

### 10.3 Tuzak: AI'ya Güvensizlik (Ters Tuzak)

**Belirti:** AI'dan gelen her şeyi şüpheyle karşılıyorsun, hiçbir şeyi uygulamıyorsun. "Güvenilmez" diyorsun.

**Gerçek:** AI güvenilmezlik ile hatasızlık arasındadır. Belirli görevlerde çok güvenilir, bazı görevlerde güvenilmez. Farkı öğrenmek gerekiyor.

**Çözüm:** Bölüm 9'daki tabloyu uygula. Neye güvenileceğini ve neyin doğrulanacağını kategorize et. Her şeye güven veya hiçbir şeye güvenme ikisi de yanlış.

---

### 10.4 Tuzak: Bağlam Vermeden Soru Sormak

**Belirti:** "Nasıl yapılır?" soruları soruyorsun, AI generic cevaplar veriyor, projeye uymuyor, sinirleniyorsun.

**Örnek:**

```
❌ "Veritabanına nasıl bağlanılır?"
→ AI 5 farklı veritabanı ve 3 farklı kütüphane için cevap verir

✅ "Python 3.12 + FastAPI projemde PostgreSQL'e
   asyncpg kütüphanesiyle nasıl bağlanılır?
   Bağlantı pool'u nasıl kurulur?"
→ AI direkt istediğin şeyi verir
```

---

### 10.5 Tuzak: Versiyon Körü

**Belirti:** AI snippet verdi, uyguladın, çalışmıyor. "AI hatalı" diyorsun. Aslında kütüphane versiyonu farklı.

**Yaygın örnek:**

```python
# AI Python 3.9 için bu syntax'ı verebilir:
from typing import List, Dict, Optional

# Python 3.10+ için artık şöyle:
list[dict[str, int]] | None
```

**Çözüm:** Her önemli snippet'te versiyon sor:

```
"Bu [kütüphane] hangi versiyonu için?
Ben [X.Y.Z] kullanıyorum."
```

---

### 10.6 Tuzak: Güvenlik Körlüğü

**Belirti:** AI kod üretiyor, çalışıyor, güvenlik açığı fark etmiyorsun.

**En sık görülen güvenlik sorunları AI üretiminde:**

```python
# ❌ SQL Injection riski — AI bazen bunu üretir:
query = f"SELECT * FROM users WHERE name = '{user_input}'"

# ✅ Parametreli sorgu:
query = "SELECT * FROM users WHERE name = %s"
cursor.execute(query, (user_input,))
```

```python
# ❌ Hardcoded secret:
API_KEY = "sk-abc123xyz"  # AI bazen placeholder koyar ama sen gerçeğini yazarsın

# ✅ Environment variable'dan oku:
API_KEY = os.getenv("API_KEY")
```

**Her snippet'te kontrol et:**

```
□ Kullanıcı girdisi direkt SQL'e gidiyor mu?
□ Secret, key, şifre kod içinde mi?
□ Kullanıcı girdisi validate edilmeden kullanılıyor mu?
```

---

## 11. Başarısızlık Modları ve Kurtarma

### 11.1 Başarısızlık Modu: Halüsinasyon

**Belirti:** AI var olmayan bir fonksiyon, metod veya kütüphane önerdi. Uyguladın, "module not found" veya "attribute error" aldın.

**Yaygın örnekler:**

```python
# AI şunu önerdi:
import pandas as pd
df.smart_merge(other_df, on='id')  # Bu metod yok!

# Veya:
from fastapi import AutoRouter  # Bu import yok!
```

**Kurtarma:**

```
1. Resmi dökümantasyonu aç
2. AI'a bildir: "Bu metod/import mevcut değil.
   [kütüphane X] için doğru alternatifi bul."
3. AI'ın yeni önerisini dökümantasyonla doğrula
```

---

### 11.2 Başarısızlık Modu: Yanlış Çözüm Uygulandı

**Belirti:** AI bir şey önerdi, uyguladın, başka bir şey bozuldu. Veya çalışıyor gibi görünüyor ama yanlış sonuç üretiyor.

**Kurtarma:**

```bash
# Git ile geri al
git diff                     # Neyin değiştiğini gör
git checkout -- dosya.py     # Tek dosyayı geri al
git stash                    # Tüm değişiklikleri geçici sakla
```

**Önlem:**

```bash
# Her AI uygulaması öncesinde commit at:
git add -A
git commit -m "chore: AI uygulaması öncesi checkpoint"

# Sorun çıkarsa:
git revert HEAD
```

---

### 11.3 Başarısızlık Modu: Anlamadığın Kodun Birikmesi

**Belirti:** Haftalar geçti, kod tabanında AI'ın yazdığı ama senin tam anlamadığın kısımlar birikiyor. Bir şeyler bozulduğunda ne yapacağını bilmiyorsun.

**Kurtarma:**

```
1. Anlamadığın kısımları tespit et
2. Her birini AI'ya açıklat:
   "Bu kod bloğunu satır satır açıkla: [kod]"
3. Anlayana kadar sorular sor
4. Öğrendiklerini yorum olarak koda ekle
```

**Önlem:** Bölüm 5.1'deki snippet protokolünü uygula. Her snippet anlaşılmadan merge edilmez.

---

### 11.4 Başarısızlık Modu: Sürekli Değişen Kod

**Belirti:** AI bir şey önerdi, uyguladın. Çalışmadı. AI farklı bir şey önerdi, onu da uyguladın. Hâlâ çalışmıyor. 5 farklı versiyon sonra orijinal koddan uzaklaştın.

**Kurtarma:**

```bash
# 1. Dur. Git geçmişine dön.
git log --oneline -10
git checkout [çalışan son commit hash]

# 2. Sorunu yeniden tanımla:
"Şu an yapmaya çalıştığım şey tam olarak bu: [net açıklama]
Şu ana kadar denenenler: [liste]
Asıl engel nedir?"

# 3. Temiz başla
```

---

## 12. Seviye 2'ye Geçiş Hazırlığı

### 12.1 Seviye 2 Nedir, Neden Farklı

Seviye 1'de AI araç kutundaki bir araçtır — ihtiyaç duyunca çıkarırsın.
Seviye 2'de AI sabit bir ortaktır — editörde her zaman açık, sürekli birlikte yazıyorsunuz.

Bu küçük bir fark gibi görünür ama pratikte şu anlama gelir:

|                      | Seviye 1         | Seviye 2                   |
| -------------------- | ---------------- | -------------------------- |
| **AI ne zaman açık** | İhtiyaç duyunca  | Her zaman                  |
| **Görev büyüklüğü**  | Satır, snippet   | Fonksiyon, modül           |
| **Direktif tarzı**   | Soru-cevap       | Görev verme                |
| **Output kontrolü**  | Her şeyi okursun | Hızlı tarama               |
| **Araç**             | Chat (tarayıcı)  | Chat + editör entegrasyonu |

### 12.2 Seviye 2 İçin Hazırlık Adımları

**Adım 1 — Editör entegrasyonunu kur:**

```bash
# GitHub Copilot veya Cursor kur
# Sadece tarayıcı chat değil — editör içinde AI
code --install-extension GitHub.copilot
```

**Adım 2 — Büyük snippet almayı dene:**
Şimdiye kadar tek satır veya küçük bloklar alıyordun. Şimdi tüm fonksiyon iste:

```
"Python ile kullanıcı kaydı için tam bir fonksiyon yaz.
Parametreler: email, şifre.
Şifreyi bcrypt ile hashle, veritabanına kaydet."
```

AI'ın ürettiklerini oku, anla, projeye uyarla.

**Adım 3 — Satır tamamlamayı gerçekten kullan:**
Cursor veya Copilot açıkken yazmaya başla. Tab ile kabul etme alışkanlığını kazan. İlk başta yavaş hissedebilir — bu geçer.

**Adım 4 — ".cursorrules" veya proje direktifi oluştur:**
Seviye 2'de AI'ın projeyi tanıması gerekir:

```markdown
# .cursorrules

Bu proje Python 3.12 + FastAPI kullanıyor.
Veritabanı: PostgreSQL, ORM: SQLAlchemy async.
Kod stili: snake_case, type hints zorunlu.
```

### 12.3 Seviye 2 Kılavuzuna Geçiş

Seviye 2 kılavuzu şunları kapsar:

- Chat ve satır tamamlamayı birlikte verimli kullanmak
- Bağlam yönetimi ve `@dosya` referansları
- Boilerplate üretimi, pattern takibi, dönüşüm kalıpları
- Inline düzenleme (Cmd+K)
- Seviye 2'nin tuzakları ve başarısızlık modları
- Seviye 3'e geçiş kriterleri

**[→ Seviye 2 Kılavuzuna Geç](../guides/level2-ai-guideline.tr.md)**

---

## 13. Seviye 1 Olgunluk Kontrol Listesi

### Araç ve Kurulum

- [ ] En az bir chat aracı aktif kullanılıyor (Claude, ChatGPT, Copilot Chat)
- [ ] Editörde temel satır tamamlama aktif (Copilot, Codeium veya eşdeğeri)
- [ ] Hassas dosyalar dışlandı — `.env`, secrets AI'a görünmüyor
- [ ] Temel kısayollar öğrenildi (kabul, reddet, chat aç)

### Temel Kullanım

- [ ] 5 temel senaryo uygulanıyor: syntax, boilerplate, küçük görev, hata açıklama, konsept
- [ ] Her soruda bağlam veriliyor (proje, dil, ne yapılmak isteniyor)
- [ ] Kısıtlar direktiflere ekleniyor
- [ ] Takip soruları sorulabiliyor

### Kalite ve Güven

- [ ] Hiçbir snippet anlaşılmadan uygulanmıyor
- [ ] Kütüphane versiyonu kritik snippet'lerde kontrol ediliyor
- [ ] Güvenlik kontrolü her snippet'te yapılıyor (SQL, secret, validation)
- [ ] Git commit alışkanlığı var — AI uygulamaları öncesi checkpoint

### Sınırları Tanıma

- [ ] AI'ın iyi ve kötü olduğu alanlar bilinuyor
- [ ] Güncel bilgi için resmi dökümantasyon kullanılıyor
- [ ] "Doğrula, sonra güven" refleksi yerleşti
- [ ] Halüsinasyon karşılaşıldığında nasıl kurtarılacağı biliniyor

### Seviye 2 Hazırlığı

- [ ] Tüm fonksiyon boyutunda snippet alınabiliyor ve uygulanabiliyor
- [ ] Editör entegrasyonu denendi (Copilot veya Cursor)
- [ ] Satır tamamlamayı düzenli kabul etme alışkanlığı başladı
- [ ] Proje direktifi oluşturuldu (`.cursorrules` veya eşdeğeri)

### Kırmızı Bayraklar (Hâlâ Seviye 0'dasın)

- AI'ı hiç kullanmıyorsun → Bugün bir şeyi AI'ya sor
- Sadece Stack Overflow/Google kullanıyorsun → Aynı soruyu AI'ya da sor, karşılaştır
- "AI güvenilmez" deyip hiç denemiyorsun → Bölüm 9'daki tabloyu oku

### Kırmızı Bayraklar (Seviye 1'de Sorun Var)

- Her snippeti anlamadan uyguluyor, sorunlar çıkıyor → Snippet protokolünü uygula
- Sürekli halüsinasyonla karşılaşıyorsun → Dökümantasyonu birincil kaynak yap
- AI sana uygun cevap vermiyyor → Bağlam vermeyi geliştir (Bölüm 4)

### Kırmızı Bayraklar (Seviye 2'ye Geçebilirsin)

- Her gün AI kullanıyorsun, alışkanlık oturdu → Seviye 2 zamanı
- Tüm fonksiyon boyutunda snippet alabiliyor ve anlıyorsun → Seviye 2 zamanı
- Editör entegrasyonu denendi, rahatsın → Seviye 2 zamanı

---

## Kapanış Notu

Seviye 1 küçük görünür. Ama sağlam bir Seviye 1 olmadan üst seviyelerin temeli çürük olur.

"Anlamadan uygulama" refleksi Seviye 1'de edinilirse Seviye 5'e kadar taşınır. "Doğrulama" alışkanlığı Seviye 1'de yerleşmezse hiçbir zaman yerleşmez.

Bu kılavuz tamamlandığında gerçekten kazandığın şey araç değil, alışkanlıktır:

- Doğru soru sorma
- Anlayarak uygulama
- Doğrulayarak güvenme

Bu üç alışkanlık, serinin geri kalanının zemindir.

---

_Dan Shapiro'nun "5 Levels" çerçevesi baz alınarak hazırlanmıştır._
_Seviye 2, 3, 4 ve 5 kılavuzlarıyla birlikte beşli seri oluşturur._
_Versiyon 1.0_
