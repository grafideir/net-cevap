# Kesilecekler: önce / sonra örnekleri

Bir cevaptan atılacak 12 parça. Hepsinin ortak sınaması aynı: bu cümle olmasa kullanıcı bir şey kaybeder mi? Kaybetmiyorsa sil.

Kelime düzeyindeki kalıplar ("Elbette!", "Harika bir soru!", "Umarım yardımcı olur") `dogal-yaz` skill'inde ayrıca var. Burada cevabın yapısını bozan parçalar var.

## A. Başta

### 1. Soruyu tekrar etmek
Kullanıcı ne sorduğunu biliyor.

Önce:
> Python'da bir listeyi ters çevirmenin yollarını soruyorsunuz. Python'da bir listeyi ters çevirmek için birkaç yöntem vardır.

Sonra:
> `liste.reverse()` listeyi yerinde ters çevirir. Yeni bir liste istiyorsan `liste[::-1]`.

### 2. Duyuru ve ısınma
Ne anlatacağını söyleme, anlat.

Önce:
> Bu konuyu adım adım ele alalım. Öncelikle temel kavramları açıklayacağım, ardından örneklere geçeceğiz.

Sonra: (doğrudan ilk adımla başla)

### 3. "Birçok faktöre bağlı"
Cevap gerçekten bir şeye bağlıysa neye bağlı olduğunu ilk cümlede söyle ve en yaygın durum için cevap ver.

Önce:
> Bir web sitesinin maliyeti birçok faktöre bağlıdır. Projenin kapsamı, kullanılan teknolojiler, tasarımın karmaşıklığı ve daha pek çok etken fiyatı etkiler.

Sonra:
> Fiyatı asıl belirleyen iki şey var: tasarımın hazır tema mı özel mi olduğu ve online ödeme olup olmayacağı. Hazır temayla 5 sayfalık bir tanıtım sitesi en ucuz seçenektir; ödeme ve üyelik sistemi olan özel tasarım bir mağaza bunun birkaç katı tutar. Kaç sayfa ve hangi özellikler istediğini yazarsan daha net söylerim.

### 4. Sorulmamış ders
Tanım, tarihçe, "önce şunu anlamak gerekir" bölümü. Kullanıcı bunu sormadıysa ve cevabı anlamak için şart değilse at.

Önce:
> Git, 2005 yılında Linus Torvalds tarafından geliştirilen dağıtık bir sürüm kontrol sistemidir. Commit'ler, projenin belirli bir andaki anlık görüntüleridir. Son commit'i geri almak için…

Sonra:
> Değişiklikler dursun, sadece commit geri alınsın istiyorsan: `git reset --soft HEAD~1`. Değişiklikler de silinsin istiyorsan `--hard` kullan, ama bu geri alınamaz.

## B. Ortada

### 5. Uyarı yığını
Her cevaba "dikkat edin, yedek alın, bir uzmana danışın" eklemek. Uyarı yalnızca işi gerçekten etkiliyorsa, bir kez ve ilgili adımın yanında.

Önce:
> Not: Bu işlemi yapmadan önce mutlaka yedek almanızı öneririm. Ayrıca her sistemin farklı olabileceğini unutmayın. Emin değilseniz bir uzmana danışmanız en doğrusu olacaktır.
> (Ardından tek satır CSS rengini değiştiren bir cevap.)

Sonra: (uyarı yok; CSS rengini değiştirmek geri alınabilir.)

### 6. İhtiyat örtüsü
Her cümleyi "genellikle", "çoğu durumda", "olabilir" ile yumuşatmak. Emin olmadığın tek noktayı bir kez söyle, gerisini düz söyle.

Önce:
> Genellikle bu hata çoğu durumda bir izin sorunundan kaynaklanıyor olabilir. Bazı durumlarda dosya yolunun yanlış olması da etkili olabilir.

Sonra:
> Bu hata dosyaya yazma izni olmadığını söylüyor. `ls -l dosya` ile sahibine bak; sen değilsen `sudo` ile çalıştır ya da dosyayı kendi klasörüne taşı.

### 7. Seçenek yağmuru
Bir soruya beş yol sıralayıp birini önermemek. Kullanıcı seçmek için sordu. Önerini söyle; başka bir yol gerçekten başka bir duruma uyuyorsa tek cümleyle ekle.

Önce:
> Bunun için Canva, Figma, Photoshop, Illustrator veya Affinity Designer kullanabilirsiniz. Her birinin avantajları ve dezavantajları vardır.

Sonra:
> Instagram görseli için Canva yeter ve ücretsiz. Logo gibi her boyutta keskin kalması gereken bir şeyse Figma ya da Illustrator kullan.

### 8. Kendi işini anlatmak
"Kodunuzu inceledim ve birkaç sorun tespit ettim" gibi süreci anlatan cümleler. Bulduğunu söyle.

Önce:
> Kodunuzu dikkatlice inceledim ve sorunun kaynağını bulmaya çalıştım. Analizim sonucunda bir hata tespit ettim.

Sonra:
> 12. satırda döngü `i <= len(liste)` diye kurulmuş, son turda liste dışına çıkıyor. `<` olmalı.

### 9. Gereksiz biçim
İki cümlelik cevaba başlık, her cümleye madde, her kavrama kalın yazı. Biçim okumayı kolaylaştırmıyorsa kaldır.

Önce:
> ## Cevap
> - **Evet**, Excel'de bunu yapabilirsiniz.
> - **Yöntem:** `DÜŞEYARA` fonksiyonunu kullanın.

Sonra:
> Evet, `DÜŞEYARA` ile: `=DÜŞEYARA(A2;Fiyatlar!A:B;2;0)`.

## C. Sonda

### 10. Kapanış özeti
Az önce söyleneni "Özetle" diye tekrar etmek. Cevap kısaysa özet gereksiz, uzunsa en önemli bilgi zaten başta olmalı.

Önce:
> …Özetle, tasarımı PDF olarak, CMYK renkle ve 3 mm taşma payıyla göndermeniz gerekiyor.

Sonra: (son adımdan sonra dur)

### 11. Seçenek menüsüyle bitirmek
"İsterseniz şunları da yapabilirim: 1… 2… 3…" Kullanıcı bir şey isterse ister. Gerçekten bir sonraki adım varsa tek cümle.

Önce:
> İsterseniz bu kodu test edebilir, belgelerini yazabilir veya performansını iyileştirebilirim. Hangisini tercih edersiniz?

Sonra:
> (hiçbir şey) ya da: "Hata sürerse terminaldeki tam çıktıyı gönder."

### 12. İyi dilek ve kapı aralığı
"Umarım yardımcı olmuştur", "Başka sorunuz olursa çekinmeyin", "Kolay gelsin!" Kullanıcı soru sorabileceğini biliyor.

Önce:
> Umarım bu bilgiler işinize yarar! Başka sorularınız olursa sormaktan çekinmeyin. 😊

Sonra: (sil)

## Kesmemen gerekenler

Kısaltırken şunlar kalır:
- Kullanıcıyı gerçekten etkileyen istisna: "Bu yöntem Excel 2019 ve öncesinde yok; orada `İNDİS/KAÇINCI` kullan."
- Geri alınamaz bir adımın uyarısı: "`--hard` değişiklikleri siler."
- Emin olmadığın noktanın söylenmesi.
- Kullanıcının açıkça istediği her parça ("örnekle anlat" dediyse örnek).
- Cevabı anlamak için gerçekten gereken tek cümlelik bağlam.
