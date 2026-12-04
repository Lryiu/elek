# Elek

**Yazıyı ele, takılanı gör.**

Elek, Türkçe yazanlar için bir tekrar eleği. Yazını yapıştırırsın; Elek okurun kulağına takılabilecek yerleri işaretler. Yazım hatası aramaz, üslubuna karışmaz; yalnızca gösterir, kararı sen verirsin.

![Elek](elek-og.jpg)

Canlı sürüm: [gamzeguckiran.com/elek.html](https://gamzeguckiran.com/elek.html)

## Neleri işaretler

- **Yakın tekrar.** Aynı kök kısa aralıkla yeniden geliyor. Türkçe ekleri tanır; *kitap, kitabı, kitaplarından* aynı kelime sayılır. Yakınlık 15, 35 ya da 70 kelime olarak ayarlanabilir.
- **Ek yankısı.** Aynı ek ya da ses üst üste çalınıyor: *-ıp* ve *-ken* zincirleri, aynı sesle biten yakın kelimeler (*karıştım, yaslandım, kapattım*) ya da aynı sesle biten ardışık cümleler.
- **Cümle başı.** Yakın cümleler aynı kelimeyle açılıyor: *Bu… Bu… Bu…*
- **Kalıp ifade.** *Aslında, sanki, bir şekilde* gibi dolgu kelimeleri ve yazıda birden çok kez geçen söz öbekleri. Kendi dolgu kelimelerini de ekleyebilirsin; bunlar tek geçişte bile işaretlenir.

## Nasıl çalışır

1. Metnini **Yaz** sekmesine yapıştır. İşaretler yazarken de görünür; işaretli bir kelimeye çift tıklayınca ayrıntısı açılır.
2. **Ele** düğmesine bas. Metni okuma düzeninde, cümle ritmini gösteren bir şeritle birlikte görürsün.
3. İşaretli bir kelimeye dokun. Geçtiği yerleri tek tek gez, metinde düzelt, TDK sözlüğünde bak ya da bilerek yaptıysan işareti kaldır.

Özel isimler varsayılan olarak sayılmaz; öyküde kahramanın adı tekrar etmek zorundadır.

## Gizlilik

Metnin cihazından çıkmaz. Bütün eleme tarayıcıda yapılır; sunucu, hesap ya da API anahtarı yok. Metin, ayarlar ve listeler yalnızca tarayıcının kendi deposunda (localStorage) saklanır. Dışarıya giden tek şey, "Sözlükte bak" düğmesine bastığında TDK'ya gönderilen o tek kelimedir.

## Kurulum

Tek dosya: `elek.html`. İndirip tarayıcıda açman ya da kendi sitene yüklemen yeterli. Yazı tipleri Google Fonts'tan yüklenir; internet yoksa sistem yazı tipleriyle çalışmaya devam eder.

## Sınırlar

Kökleri sözlükle değil kurallarla bulur. Çoğu zaman doğru gruplar ama ara sıra alakasız iki kelimeyi aynı sayabilir ya da bir türevi kaçırabilir. Son söz her zaman yazarındır.

## Lisans

[MIT](LICENSE). Elek'i herkes ücretsiz kullanabilir, değiştirebilir ve paylaşabilir; tek koşul, telif satırının (Gamze Güçkıran Chartrand Cossette, Lryiu) kopyalarda korunması.

---

*In English:* Elek is a sieve for Turkish prose. It marks near repetitions (aware of Turkish suffixes), suffix echoes, sentences that open with the same word and filler phrases, with a rhythm strip of your sentences. It runs entirely in your browser; your text never leaves your device. The interface is in Turkish. Released under the MIT License.

Bir [Lryiu Labs](https://gamzeguckiran.com/apps.html) projesi · Gamze Güçkıran Chartrand Cossette
