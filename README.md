# Net Cevap

Claude'un cevabı ilk cümlede vermesi ve sorunun gerektirdiği kadar uzun yazması için bir skill. / A Claude skill that makes Claude answer in the first sentence and match the length of its reply to the question.

[Türkçe](#türkçe) · [English](#english)

---

## Türkçe

Net Cevap, Claude bir soruya ya da isteğe cevap verdiğinde devreye girer. İlk cümlede cevabı verir: "Evet", sayı, öneri, hatanın sebebi. Soruyu tekrar etmeyi, "bu birçok faktöre bağlı" diye açmayı, sorulmamış tanım ve tarihçeyi, işe etkisi olmayan uyarıları, kapanış özetini ve "isterseniz şunları da yapabilirim" menüsünü atar. Uzunluğu ve biçimi soruya göre seçer: evet/hayır sorusuna iki cümle, nasıl yapılır sorusuna numaralı adımlar, karşılaştırmaya önce öneri, kısa cevapta başlık ve kalın yazı yok. Belirsiz bir istekte önce en olası okumayla cevap verir ve varsayımını söyler; yalnızca yanlış tahmin pahalıya patlayacaksa önce sorar. "Detaylı anlat" dersen kısaltmaz.

[Doğal Yaz](https://github.com/grafideir/dogal-yaz) ve [Türkçe İmla](https://github.com/grafideir/turkce-imla) ile birlikte kullanmak için tasarlandı: Net Cevap cevabın yapısına (ne önce, ne kadar, hangi biçimde), Doğal Yaz kelime ve üsluba, Türkçe İmla yazıma bakar.

### İçerik

```
net-cevap/
├── SKILL.md                 iş akışı, uzunluk ve biçim tablosu, soru sorma kuralı, son kontrol
└── references/
    ├── soru-turleri.md      10 soru türü için cevabın şekli, önce/sonra örnekli
    └── kesilecekler.md      cevaptan atılacak 12 parça, önce/sonra örnekli
tests/                       skill'li ve skill'siz karşılaştırma (bkz. tests/SONUC.md)
```

### claude.ai'ye kurulum
1. [Son sürüm sayfasından](https://github.com/grafideir/net-cevap/releases/latest) `net-cevap.zip` dosyasını indir. Açmana gerek yok.
2. claude.ai'de **Ayarlar → Yetenekler (Capabilities) → Skills** bölümünü aç.
3. **Skill yükle** ile zip dosyasını seç.

Sürüm sayfasında zip yoksa: repoyu indir, içindeki `net-cevap` klasörünü zip'le ve onu yükle.

### Claude Code'a kurulum
Tüm projelerde kullanmak için:
```bash
git clone https://github.com/grafideir/net-cevap.git
mkdir -p ~/.claude/skills
cp -r net-cevap/net-cevap ~/.claude/skills/
```
Sadece bir projede kullanmak için `net-cevap` klasörünü o projedeki `.claude/skills/` içine kopyala.

### Test
Dokuz soru (evet/hayır, olgu, nasıl yapılır, karşılaştırma, kavram, kod hatası, belirsiz istek, görüş ve detay istenen bir konu) skill'li ve skill'siz soruldu. İlk sekiz cevap ortalama %55 kısaldı ve dokuzunda da ilk cümle cevabın kendisiydi (skill'siz: dokuzda dört). Skill'siz model öneri sorularında "ikisi de iyi" diye açtı, belirsiz istekte önce üç soru sordu, kısa cevaplarda 28 yerde kalın yazı kullandı. Detay istenen HTTPS sorusunda skill'li cevap kısalmadı. Ayrıntı: [tests/SONUC.md](tests/SONUC.md).

### Lisans
MIT, bkz. [LICENSE](LICENSE).

---

## English

Net Cevap ("straight answer") loads whenever Claude answers a question or request. It puts the answer in the first sentence: "yes", the number, the recommendation, the cause of the bug. It cuts restating the question, "it depends on many factors" openers, background nobody asked for, warnings that don't affect the task, closing summaries and "I can also do X, Y or Z" menus. It picks length and format by question type: two sentences for a yes/no question, numbered steps for a how-to, the recommendation first for a comparison, and no headings or bold in a short answer. On an ambiguous request it answers the most likely reading and states its assumption, asking first only when a wrong guess would be costly. If you ask for detail, it doesn't cut. The skill's instructions are in Turkish and work for answers in any language.

It's designed to work alongside [Doğal Yaz](https://github.com/grafideir/dogal-yaz) and [Türkçe İmla](https://github.com/grafideir/turkce-imla): Net Cevap handles the structure of an answer (what comes first, how long, which format), Doğal Yaz the wording, Türkçe İmla the spelling.

### Install on claude.ai
1. Download `net-cevap.zip` from the [latest release](https://github.com/grafideir/net-cevap/releases/latest). No need to unzip it.
2. On claude.ai, open **Settings → Capabilities → Skills**.
3. Choose **Upload skill** and pick the zip.

If the release has no zip, download the repo, zip the inner `net-cevap` folder and upload that.

### Install in Claude Code
```bash
git clone https://github.com/grafideir/net-cevap.git
mkdir -p ~/.claude/skills
cp -r net-cevap/net-cevap ~/.claude/skills/
```

### Test
Nine questions (yes/no, fact, how-to, comparison, concept, bug, ambiguous request, opinion, and one that asks for detail) were run with and without the skill. The first eight answers got 55% shorter on average, and all nine opened with the answer itself (without the skill: four of nine). Without the skill, the model opened comparison questions with "both are good", asked three questions before answering the ambiguous one, and used bold 28 times in short answers. The detailed HTTPS answer kept its full length with the skill. Details: [tests/SONUC.md](tests/SONUC.md).

### License
MIT, see [LICENSE](LICENSE).
