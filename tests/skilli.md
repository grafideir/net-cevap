## 1
Evet, Photoshop 23.2 (2022) ve sonrası WebP dosyalarını doğrudan açar ve kaydeder. Daha eski bir sürümün varsa eklenti gerekir ya da dosyayı önce PNG'ye çevirmen lazım.

## 2
1004 × 650 piksel. Her kenara 3 mm taşma payı eklersen kart 91 × 61 mm olur, yani 1075 × 720 piksel.

## 3
1. Yeni branch'i mevcut commit'ten aç, commit orada kalsın: `git branch yeni-branch`
2. main'i commit'ten önceki hâline döndür: `git reset --hard HEAD~1`. Birden fazla commit attıysan `1` yerine commit sayısını yaz, ya da `git reset --hard origin/main` kullan.
3. Yeni branch'e geç: `git switch yeni-branch`

**`reset --hard` commit edilmemiş değişiklikleri de siler.** Önce `git status` ile temiz olduğundan emin ol.

## 4
PDF gönder; müşteri logoyu web sitesinde kullanacaksa yanına SVG de ekle. PDF her bilgisayarda çift tıklayınca açılır ve baskıcıya olduğu gibi verilebilir. SVG'yi çoğu müşteri açamaz ya da tarayıcıda açılan bir şey sanır, ama web için en uygun biçim odur: boyutu küçüktür ve her ekranda keskin görünür.

## 5
Rate limit, bir API'nin belirli bir sürede kabul ettiği istek sayısına konan üst sınırdır. Örneğin "dakikada 60 istek" sınırı olan bir API'ye 61. isteği aynı dakika içinde gönderirsen genellikle `429 Too Many Requests` hatası alırsın ve sınır sıfırlanana kadar beklemen gerekir. Amaç, sunucuyu aşırı yükten ve kötüye kullanımdan korumak, kaynağı kullanıcılar arasında adil paylaştırmaktır.

## 6
Döngü `range(len(renkler) + 1)` ile 0'dan 3'e kadar dönüyor, ama listede yalnızca 0, 1 ve 2 numaralı öğeler var. 3. turda `renkler[3]` yok, hata orada çıkıyor. `+ 1`'i kaldır:

```python
for i in range(len(renkler)):
    print(renkler[i])
```

İndeks gerekmiyorsa daha sağlamı:

```python
for renk in renkler:
    print(renk)
```

## 7
Dosya boyutunu (MB) küçültmek istediğini varsaydım. En kolayı ücretsiz HandBrake:

1. Videoyu aç (Open Source).
2. Sağdaki Preset listesinden "Fast 1080p30" ya da boyut daha da küçük olsun istiyorsan "Fast 720p30" seç.
3. Summary sekmesinde Format olarak MP4'ü, Video sekmesinde Constant Quality'yi seç. Kalite değerini (RF) 22'den 24-26'ya çıkarırsan dosya küçülür.
4. Save As'ten çıktı yolunu ver ve Start Encode'a bas.

Çözünürlüğü (ekran boyutunu) küçültmek istiyorsan ya da telefondan yapacaksan yaz, ona göre anlatırım.

## 8
Kendi alan adınla bir site aç, Behance'i de yanında tut. Behance'te keşfedilirsin ama sayfan onların kurallarına, tasarımına ve sürekliliğine bağlı. Kendi sitende adresi sen belirlersin, işleri istediğin sırayla ve sunumla gösterirsin, `ad-soyad.com` adresini kartvizite ve e-posta imzasına koyarsın, platform değişse de adresin kalır. Sitenin büyük olması gerekmez: birkaç seçilmiş proje ve iletişim bilgisi yeter, projelerin tamamı Behance'te durabilir.

## 9
HTTPS, HTTP'nin TLS adlı bir şifreleme katmanının içinde çalışmasıdır. TLS üç şeyi sağlar: gizlilik (araya giren veriyi okuyamaz), bütünlük (veri değiştirilemez) ve kimlik doğrulama (bağlandığın sunucunun gerçekten o site olduğunu bilirsin). Aşağıda TLS 1.3'ü esas alıyorum, sınavda sorulabilecek TLS 1.2 farkları en sonda.

### 1. Bağlantı kurulumu
HTTPS isteği, sunucunun 443 numaralı portuna TCP bağlantısı kurulduktan sonra başlar. Ardından TLS el sıkışması (handshake) yapılır.

### 2. TLS 1.3 el sıkışması
1. **ClientHello:** İstemci desteklediği şifre takımlarını, TLS sürümünü, bir rastgele sayıyı ve anahtar değişimi için kendi geçici (ephemeral) açık anahtar payını (ECDHE) gönderir.
2. **ServerHello:** Sunucu şifre takımını seçer ve kendi ECDHE payını gönderir. Bu noktada iki taraf da ortak bir gizli anahtar (shared secret) hesaplayabilir ve geri kalan el sıkışma şifreli akar.
3. **Sertifika:** Sunucu sertifikasını ve bu sertifikaya ait özel anahtarla imzaladığı bir kanıtı (CertificateVerify) gönderir. Böylece el sıkışmanın bu sunucu tarafından yapıldığı doğrulanır.
4. **Finished:** İki taraf da el sıkışmanın tamamının özetini (MAC) birbirine gönderir. Biri değiştirilmişse uyuşmaz ve bağlantı kesilir.
5. **Uygulama verisi:** Artık HTTP istek ve cevapları, el sıkışmada türetilen **simetrik** anahtarla (ör. AES-GCM ya da ChaCha20-Poly1305) şifrelenir ve kimlik doğrulamalı olarak gönderilir.

Asimetrik şifreleme yalnızca anahtar anlaşması ve kimlik doğrulama için kullanılır, çünkü yavaştır. Asıl veriyi hızlı olan simetrik şifreleme taşır.

### 3. Sertifika doğrulaması
Tarayıcı, sunucunun sertifikasını şunlar için kontrol eder:
- Sertifikadaki alan adı (CN/SAN) girilen adresle uyuşuyor mu?
- Süresi dolmamış ve iptal edilmemiş mi (CRL, OCSP)?
- İmza zinciri, tarayıcının ya da işletim sisteminin güvendiği bir kök CA'ya (sertifika otoritesi) kadar gidiyor mu? Zincir: sunucu sertifikası, ara CA, kök CA.

Sertifikayı CA, sunucunun açık anahtarını kendi özel anahtarıyla imzalayarak verir. Tarayıcı kök CA'nın açık anahtarını zaten bildiği için zinciri doğrulayabilir.

### 4. İleri gizlilik (forward secrecy)
Anahtar değişimi her bağlantıda yeni geçici anahtarlarla yapıldığı için sunucunun özel anahtarı sonradan çalınsa bile geçmişte kaydedilmiş trafik çözülemez. Eski RSA ile anahtar taşıma yönteminde bu koruma yoktu.

### 5. HTTPS neye karşı korur, neye karşı korumaz
- **Korur:** dinleme (sniffing), ortadaki adam saldırısı (MITM) ve veri değiştirme. Sahte sertifikayla MITM, tarayıcıda sertifika uyarısı verir.
- **Korumaz:** istemci ya da sunucudaki zararlı yazılımı, oltalama sitesini (saldırgan kendi alan adı için de geçerli sertifika alabilir) ve sunucunun hangi IP/alan adı ile konuştuğunu (SNI ve IP açık görünebilir; ECH bunu gizlemeye çalışır).
- **HSTS**, tarayıcıya siteye yalnızca HTTPS ile bağlanmasını söyler; böylece HTTP'ye düşürme (SSL stripping) saldırısı engellenir.

### 6. TLS 1.2 ile farkları (sınavda sık sorulur)
- TLS 1.2'de el sıkışma 2 tur (2-RTT) sürer, TLS 1.3'te 1 tur (1-RTT). Daha önce bağlanılmış sunucuya 0-RTT ile de bağlanılabilir, ama bu mod tekrar oynatma (replay) saldırısına açıktır.
- TLS 1.3'te RSA ile anahtar taşıma, RC4, 3DES, SHA-1 ve CBC modları kaldırıldı. Yalnızca ileri gizlilik sağlayan anahtar değişimleri ve AEAD şifreleri kaldı.
- TLS 1.3'te sertifika da şifreli gönderilir, 1.2'de açık gider.
