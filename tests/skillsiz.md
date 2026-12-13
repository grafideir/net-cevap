## 1
Evet, açabilirsin. Photoshop, WebP desteğini 23.2 sürümüyle (2022 başı) yerleşik olarak getirdi. Dosyaya çift tıklayabilir ya da Dosya > Aç ile açabilirsin. Kaydederken de Dosya > Farklı Kaydet'te WebP seçeneği var.

Daha eski bir sürümün varsa (23.1 ve öncesi) WebP'yi doğrudan açamazsın. O durumda ya Photoshop'u güncellemen ya da dosyayı önce PNG/JPEG'e çevirmen gerekir. Hangi sürümü kullandığını Yardım > Sistem Bilgisi'nden görebilirsin.

## 2
**1004 × 650 piksel** olur (yaklaşık).

Hesap: 1 inç = 25,4 mm olduğundan

- Genişlik: 85 / 25,4 × 300 ≈ 1003,9 → **1004 px**
- Yükseklik: 55 / 25,4 × 300 ≈ 649,6 → **650 px**

Matbaaya gidecekse genellikle her kenara 2-3 mm taşma payı (bleed) eklenir. Örneğin 3 mm taşmayla 91 × 61 mm olur, yani yaklaşık 1075 × 720 piksel.

## 3
Henüz push etmediğin için bu çok kolay. Yeni bir branch açıp main'i commit'ten önceki haline geri alırsın.

**1. Mevcut durumdan yeni branch aç** (commit de bu branch'e dahil olur):

```bash
git branch yeni-branch
```

**2. main'i bir commit geri al:**

```bash
git reset --hard HEAD~1
```

(main'in uzaktaki haline döndürmek istersen `git reset --hard origin/main` de kullanabilirsin.)

**3. Yeni branch'e geç:**

```bash
git checkout yeni-branch
```

Yani sıra şöyle: `git branch yeni-branch` → `git reset --hard HEAD~1` → `git checkout yeni-branch`. Commit artık `yeni-branch` üzerinde duruyor, main temiz.

Notlar:
- Birden fazla commit attıysan `HEAD~1` yerine `HEAD~N` (N = commit sayısı) kullan.
- `--hard` commit edilmemiş değişikliklerini de siler. Çalışma dizininde commit edilmemiş işlerin varsa önce `git stash` yap.
- Alternatif: önce `git checkout -b yeni-branch` ile yeni branch'e geç, sonra `git branch -f main origin/main` ile main'i geri çek. Sonuç aynı.

## 4
Çoğu durumda **ikisini de** göndermek en iyisi, ama ikisinden birini seçeceksen kullanım amacına bakmak lazım.

**SVG**
- Web siteleri, uygulamalar ve dijital kullanım için ideal
- Dosya boyutu çok küçük, kalite kaybı olmadan ölçeklenir
- Müşteri teknik değilse açmakta zorlanabilir (Office programlarında ve bazı önizlemelerde sorun çıkabilir)

**PDF**
- Vektörel kalır, ama herkes açabilir (çift tıkla görür)
- Matbaa, baskı ve genel paylaşım için daha güvenli
- Web'de doğrudan kullanılamaz

**Pratik öneri:** Müşteriye bir logo paketi ver:
- Vektör: SVG ve PDF (veya AI/EPS, baskı işleri için)
- Raster: şeffaf arka planlı PNG
- Renk varyasyonları: renkli, siyah, beyaz, tek renk

Eğer sadece tek dosya gönderecek olsan ve müşteri teknik biri değilse **PDF** daha az sorun çıkarır. Müşteri web geliştiricisi ya da tasarımcıysa **SVG** daha işine yarar.

## 5
**Rate limit**, bir API'nin belirli bir süre içinde bir istemciden kabul ettiği istek sayısına konan sınırdır. Örneğin "dakikada 60 istek" ya da "günde 10.000 istek" gibi.

**Neden var?**
- Sunucuyu aşırı yüklenmeden korumak
- Kötüye kullanımı ve DDoS/brute-force saldırılarını sınırlamak
- Kaynakların kullanıcılar arasında adil paylaşılmasını sağlamak
- Maliyeti kontrol etmek ve ücretli planları ayırmak

**Limit aşılınca ne olur?**
Sunucu genellikle **HTTP 429 (Too Many Requests)** döner. Cevapta çoğunlukla şu başlıklar bulunur:
- `X-RateLimit-Limit`: izin verilen toplam istek
- `X-RateLimit-Remaining`: kalan istek
- `Retry-After`: ne kadar sonra tekrar denenebileceği

**Geliştirici olarak ne yapmalı?**
- 429 aldığında `Retry-After` süresini bekle
- Exponential backoff ile yeniden dene
- Sonuçları önbelleğe al, gereksiz istekleri azalt
- Mümkünse toplu (batch) endpoint kullan

## 6
Hata döngünün sınırından kaynaklanıyor:

```python
for i in range(len(renkler) + 1):
```

`renkler` listesinde 3 eleman var, indeksleri **0, 1, 2**. Ama `len(renkler) + 1` = 4 olduğu için `range(4)` değerleri 0, 1, 2, **3** üretiyor. `i = 3` olduğunda `renkler[3]` var olmayan bir elemana erişmeye çalışır ve `IndexError: list index out of range` hatası alırsın.

**Çözüm:** `+ 1`'i kaldır:

```python
renkler = ["kırmızı", "mavi", "yeşil"]
for i in range(len(renkler)):
    print(renkler[i])
```

Daha Python'a uygun yol ise indeks gerekmiyorsa doğrudan listeyi dolaşmak:

```python
for renk in renkler:
    print(renk)
```

İndeks de lazımsa `enumerate` kullanabilirsin:

```python
for i, renk in enumerate(renkler):
    print(i, renk)
```

## 7
Yardımcı olabilmem için birkaç şeyi bilmem lazım:

1. **Neden küçültmek istiyorsun?** Dosya boyutunu mu düşürmek istiyorsun (e-posta, WhatsApp, yükleme limiti), yoksa çözünürlüğü mü (4K'dan 1080p'ye gibi), ya da süreyi mi kısaltmak istiyorsun?
2. **Hangi araçla?** Bilgisayarda mı (Windows/Mac), telefonda mı, yoksa online bir araçla mı?
3. **Hedef boyut var mı?** Örneğin "25 MB altı" gibi.

Beklerken en yaygın yöntemi söyleyeyim: bilgisayarda **HandBrake** (ücretsiz) ile videoyu açıp H.264 (veya H.265) kodeklerini seçerek ve kaliteyi (RF 22-26 arası) biraz düşürerek boyutu ciddi şekilde azaltabilirsin. Komut satırı seversen FFmpeg ile:

```bash
ffmpeg -i video.mp4 -vcodec libx264 -crf 28 kucuk.mp4
```

Detayları söylersen daha net yönlendiririm.

## 8
Bence **ikisini birden** yapmak en iyisi, ama başlangıç noktası olarak kendi alan adını öneririm.

**Kendi alan adı + site**
- Tamamen sana ait, tasarımı ve düzeni istediğin gibi kontrol edersin
- Profesyonel görünür, markalaşma açısından güçlüdür (adsoyad.com)
- Google'da (SEO) senin adınla çıkma şansın artar
- Platform kapanırsa ya da kuralları değişirse etkilenmezsin
- Dezavantaj: alan adı ve hosting maliyeti, kurulum ve bakım emeği

**Behance**
- Ücretsiz ve hızlı
- Zaten tasarımcı/yaratıcı topluluğu orada, keşfedilme ve işverenlerin seni bulma ihtimali yüksek
- Dezavantaj: tasarım kontrolün sınırlı, platformun kurallarına bağlısın

**Önerim:**
1. Projelerini Behance'e yükle (zahmetsiz, keşfedilme sağlar)
2. Kendi alan adınla sade bir site kur (Framer, Webflow, Cargo ya da basit bir statik site) ve en iyi 5-8 işini orada sun
3. Sitende Behance'e, Behance profilinde de siteye link ver

Eğer yeni işe başvuruyorsan ve zamanın azsa, önce Behance yeter. Ama uzun vadede kendi alan adın profesyonel bir yatırım.

## 9
Elbette. HTTPS, HTTP'nin TLS (Transport Layer Security) ile şifrelenmiş halidir. Sınav için mantığı ve adımları sırasıyla anlatayım.

### 1. HTTPS ne sağlar?
Üç temel güvenlik özelliği:
- **Gizlilik (confidentiality):** Veri şifrelenir, araya giren okuyamaz.
- **Bütünlük (integrity):** Verinin yolda değiştirilmediği doğrulanır (MAC/AEAD ile).
- **Kimlik doğrulama (authentication):** Bağlandığın sunucunun gerçekten iddia ettiği site olduğu sertifikayla doğrulanır.

### 2. Temel kavramlar
- **Simetrik şifreleme (AES, ChaCha20):** Tek anahtarla şifreleme/çözme. Hızlıdır, asıl veri trafiği bununla şifrelenir.
- **Asimetrik şifreleme (RSA, ECC):** Public/private key çifti. Yavaştır, bu yüzden anahtar değişimi ve imza için kullanılır.
- **Hash fonksiyonları (SHA-256):** Bütünlük ve imza için.
- **Dijital sertifika (X.509):** Sunucunun public key'ini ve kimliğini bağlayan, bir CA (Certificate Authority) tarafından imzalanmış belge.
- **CA zinciri:** Root CA → Intermediate CA → Sunucu sertifikası. Tarayıcı ve işletim sistemi güvendiği root CA'ları önceden barındırır.

### 3. TLS el sıkışması (handshake)
TLS 1.2 akışı kabaca şöyledir:
1. **ClientHello:** İstemci, desteklediği TLS sürümünü, cipher suite listesini ve rastgele bir sayıyı (client random) gönderir.
2. **ServerHello:** Sunucu seçtiği sürüm ve cipher suite ile kendi rastgele sayısını (server random) gönderir.
3. **Sertifika:** Sunucu sertifikasını gönderir.
4. **Sertifika doğrulama:** İstemci sertifikanın imzasını, geçerlilik tarihini, alan adı eşleşmesini ve iptal durumunu (CRL/OCSP) kontrol eder.
5. **Anahtar değişimi:** (ECDHE/DHE ile) taraflar bir **pre-master secret** üzerinde anlaşır. Ardından her iki taraf, client random + server random + pre-master secret'tan aynı **session key**'i türetir.
6. **Finished mesajları:** Taraflar el sıkışmanın bütünlüğünü doğrulayan mesajlar gönderir ve artık simetrik anahtarla şifreli iletişim başlar.

**TLS 1.3'te** süreç kısalmıştır: tek gidiş-dönüşte (1-RTT) tamamlanır, eski/zayıf algoritmalar (RSA anahtar değişimi, RC4, SHA-1, CBC vb.) kaldırılmıştır, yalnızca (EC)DHE kullanılır ve sertifika dahil el sıkışmanın büyük kısmı şifrelidir. 0-RTT modu da vardır ama replay saldırısı riski taşır.

### 4. Forward secrecy
(EC)DHE kullanıldığında her oturum için geçici anahtar üretilir. Sunucunun private key'i ileride ele geçirilse bile, geçmişte kaydedilmiş trafik çözülemez. Sınavda sık sorulan bir konudur.

### 5. HTTPS hangi saldırılara karşı korur?
- **Dinleme (sniffing):** Şifreleme sayesinde engellenir.
- **Man-in-the-Middle (MITM):** Sertifika doğrulaması sayesinde engellenir. (Kullanıcı sertifika uyarısını geçerse veya sahte bir CA'ya güvenilirse korunma kalkar.)
- **Veri değiştirme:** MAC/AEAD ile tespit edilir.

### 6. Kısıtlar ve ilgili kavramlar
- **HSTS:** Tarayıcıya siteye yalnızca HTTPS ile bağlanmasını söyler, SSL stripping saldırısını önler.
- **Certificate pinning:** Belirli sertifika/anahtara güvenmeyi zorunlu kılar.
- **SNI:** Aynı IP'de birden fazla siteyi barındırmak için kullanılır (TLS 1.2'de açık gider, ECH ile gizlenebilir).
- **Bilinen saldırılar:** SSL stripping, downgrade saldırıları, BEAST, POODLE, Heartbleed (OpenSSL açığı), CRIME/BREACH (sıkıştırma kaynaklı).
- HTTPS **sunucunun güvenli olduğu** anlamına gelmez, sadece kanalın güvenli olduğunu gösterir.

### 7. Sınav için özet akış
> Tarayıcı bağlanır → Sunucu sertifika sunar → Tarayıcı CA zincirini doğrular → Anahtar değişimi (ECDHE) → Ortak session key türetilir → Veri simetrik şifreyle (AES-GCM gibi) aktarılır.

İstersen bunun üzerine sana birkaç örnek sınav sorusu da hazırlayabilirim.
