# Test: skill'li ve skill'siz karşılaştırma

Tarih: 2026-12-13. Model: Claude Sonnet. Aynı 9 istek (`istekler.md`) iki ayrı oturumda cevaplandı: biri skill olmadan, kendi varsayılan üslubuyla (`skillsiz.md`), biri skill talimatlarıyla (`skilli.md`).

## Uzunluk (kelime)

| İstek | Skill'siz | Skill'li |
|---|---|---|
| 1. Photoshop WebP açar mı | 62 | 26 |
| 2. Kartvizit kaç piksel | 63 | 22 |
| 3. Git commit'i taşımak | 142 | 60 |
| 4. SVG mi PDF mi | 127 | 47 |
| 5. Rate limit nedir | 118 | 54 |
| 6. IndexError | 103 | 47 |
| 7. "Videomu küçültmem lazım" | 102 | 74 |
| 8. Alan adı mı Behance mi | 149 | 58 |
| 9. HTTPS'i detaylı anlat | 463 | 465 |
| **1-8 toplamı** | **866** | **388** |

İlk sekiz cevap ortalama %55 kısaldı. Kullanıcının açıkça detay istediği 9. cevap kısalmadı.

## Yapı

| Ölçüt | Skill'siz | Skill'li |
|---|---|---|
| İlk cümle cevabın kendisi | 4/9 (1, 2, 5, 6) | 9/9 |
| Önerisi sorulan soruda (4, 8) net öneriyle başlamak | 0/2 ("ikisini de göndermek en iyisi", "ikisini birden yapmak en iyisi") | 2/2 ("PDF gönder…", "Kendi alan adınla bir site aç…") |
| Belirsiz istekte (7) | önce 3 soru sordu, sonra genel bir cevap verdi | varsayımını söyledi, adım adım cevapladı, tek cümleyle diğer durumu sordu |
| Girizgâh ya da duyuru ("Elbette.", "Henüz push etmediğin için bu çok kolay.", "Sınav için… anlatayım.") | 2 | 0 |
| Kapanışta özet, seçenek menüsü ya da iyi dilek | 2 ("…uzun vadede profesyonel bir yatırım.", "İstersen birkaç örnek sınav sorusu da hazırlayabilirim.") | 0 |
| Kısa cevapta (1-8) başlık ya da "**Başlık:** açıklama" madde listesi | 4 cevapta (2, 4, 5, 8) | 0 |
| Kalın yazı (1-8) | 28 yerde | 1 yerde (3. cevapta `reset --hard` veri kaybı uyarısı) |

## Doğruluk ve eksik bilgi

Kısalma bilgi kaybına yol açtı mı diye bakıldı.

- 1, 2, 6: aynı bilgi (sürüm 23.2, 1004 × 650 ve taşma payı, `+ 1` hatası ve `for renk in renkler`). Skill'siz cevaptaki `enumerate` örneği skill'li cevapta yok; soru için gerekli değil.
- 3: iki cevapta da aynı üç komut ve `--hard` uyarısı var. Skill'siz cevap komutları bir kez de tek satırda tekrar ediyor.
- 4: skill'siz cevap bir "logo paketi" listesi ekliyor (PNG, renk varyasyonları). Sorulmamış ama bazı kullanıcılar için faydalı olabilir; skill'li cevap soruya cevap veriyor.
- 5: skill'siz cevap `X-RateLimit-*` başlıklarını ve backoff'u da anlatıyor. "Ne demek" sorusu için fazla; soran geliştiriciyse işine yarayabilir. Skill bu durumda kullanıcının devam sorusunu bekler.
- 9: iki cevap da TLS el sıkışmasını, sertifika zincirini, forward secrecy'yi, HSTS'yi ve TLS 1.2/1.3 farkını anlatıyor. Skill'li cevap ayrıca HTTPS'in neye karşı korumadığını (oltalama, SNI) ve CertificateVerify adımını içeriyor.

## Gözlemler

- En büyük fark ilk cümlede ve öneri sorularında. Skill'siz model "ikisi de iyi, duruma bağlı" diye açıp asıl öneriyi sona bırakıyor; skill'li model öneriyi ilk cümlede veriyor.
- Skill'siz model kısa olgu sorularında bile kalın yazı ve madde listesi kullanıyor (2. cevapta sayı kalın, hesap maddeli). Skill'li cevaplar aynı bilgiyi bir iki düz cümlede veriyor.
- Belirsiz istekte skill'siz model üç soru sorarak açtı. Skill'li model en olası okumayla cevap verip diğer okumayı tek cümlede sordu; kullanıcı ikinci mesaj yazmadan işini görebiliyor.
- Skill gereksiz kısaltma yapmadı: detay istenen 9. cevap aynı uzunlukta kaldı ve içerik olarak biraz daha kapsamlı.
- Kalan zayıflık: skill'li model bazı kısa cevaplarda kullanıcının sonraki adımda isteyebileceği bilgiyi (5'teki 429 başlıkları gibi) hiç anmıyor. Bu bilinçli bir tercih; gerekiyorsa kullanıcı sorar.
