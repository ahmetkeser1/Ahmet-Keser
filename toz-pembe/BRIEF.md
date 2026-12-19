# Toz Pembe — Brief

Şarkı: Manifest, Toz Pembe (2026). Bu dosya tasarım kararlarını tutar; sitede şarkıdan hiçbir iz olmaz.

## Şarkı okuması (hammadde, sitede görünmez)
- Enerji: eğlenceli, yüksek; dans pop.
- Duygu: yüzeyde tatlı ve flörtöz; sözlerde kontrolü ele alan, manipülatif, zehirli bir aşk. Çelişki şarkının karakteri.
- Dünya: 2000'ler pop şekerliğinin bugünden hatırlanan hali; parlak plastik, krom, gradyan, kalp ve yıldız. Klipte özel dekor ve dönem estetiği var; esinlenilir, kopyalanmaz.
- Dans: altı kişi, senkron koreografi.

## Kavram
Şeker kaplamanın altındaki zehir. İçine girilen pembe bir dünya; seni tatlılıkla içeri alır, fazla yakınlaşır, sonra kontrolü ele geçirir ve seni orada bırakır. İşlevi yok, karakteri var. Ziyaretçi bir şey okumaz, bir şey yaşar.

Anlatım: "Şarkı dışarıdan 2000'ler şekeri gibi ama sözleri bir güç oyunu anlatıyor. Ben de siteyi bu çelişkinin üstüne kurdum: önce tatlı, sonra zehirli."

## Dünya ve malzeme
Tüm görseller tek malzemeden: parlak plastik ve erimiş şeker, aynı pembe ışık, aynı kamera açısı. Krom yansımalar. Fotoğraf yok, yüz yok.

Anlatım: "Asetlerin hepsini aynı malzemeden ürettim; plastik ve şeker. Klibin dönem havasından esinlendim ama hiçbir şeyi kopyalamadım."

## Renk eğrisi
Arka plan kaydırmaya bağlı akar: pudra pembe `#F6D8E4` → şeker pembe `#F4A6C8` → fuşya `#E8359A` → kırmızımsı `#B8123F`.
Zehir rengi: asit yeşili `#B6FF3B`. "Damla" bölümüne kadar hiç görünmez, orada tek nokta olarak belirir, "Zehir"de baskınlaşır.
(Hex kodları başlangıç önerisi; ekranda görünce ayarlanır.)

Anlatım: "Renkler şarkının tonundan geldi. Pembeyle başladım ama sayfa ilerledikçe pembeyi doygunlaştırdım ve içine tek bir yabancı renk soktum: asit yeşili."

## Tipografi
İki ses: şişkin, yuvarlak, krom parlaklığında bir display yazı (başta baskın) ile dar, sert, büyük harfli bir grotesk (sonda baskın). Sayfa boyunca yer değiştirirler. Metinler bizim yazdığımız, şarkıyla ilgisiz, çok kısa cümleler; davet, oyun, soğuma tonunda.

Anlatım: "Şarkıda iki ses var, tatlı vokal ve altındaki sert ton. Ben de iki font kullandım ve sayfa boyunca yer değiştirdiler."

## Hareket dili
Enerji eğrisi: canlı → canlı → yavaşlama → sessizlik.
Başta süreler kısa (0.3-0.5 sn), easing sıçramalı (back.out, hafif elastic); elemanlar süzülmez, "pat" diye gelir. Sona doğru süreler uzar (1.2-2 sn), easing yumuşar; finalde hareket durur.
Kaydırma = zaman; bölümler tam ekran, pin'li, scrub ile geçer. Katmanlı parallax: arka plan yavaş, orta katman orta, ön plan hızlı.

Anlatım: "Şarkının enerjisi yüksek, o yüzden hareketler kısa ve sert. Ama sona doğru her şeyi yavaşlattım, çünkü şarkı da öyle bitiyor: yalnız."

## Bölümler
- **Kapı** — Yükleme ekranı. Pembe bir yüzey yavaşça parlıyor, kısa bir davet cümlesi, "sesli gir / sessiz gir".
- **Şeker** — Açılış. Ekranı dolduran pembe plastik nesneler, hepsi birlikte nefes alır gibi hareket eder. En tatlı an. Üç katman parallax.
- **Yakınlık** — Nesneler kameraya fazla yaklaşır, büyür, ekranı sıkıştırır. Hover'da tek nesne değil, aynı gruptaki tüm nesneler aynı anda tepki verir (koreografinin karşılığı). Metin "biraz daha kal" tonunda.
- **Damla** — Pembe doygunlaşır. Ekranın bir köşesinde asit yeşili tek bir damla belirir ve yavaşça yayılır. Sert font ilk kez görünür.
- **Zehir** — Yeşil pembeyi ele geçirir, plastik nesneler erir (ölçek ve bulanıklıkla), hareket yavaşlar. Butonlar seçenek sunar ama hangisine tıklanırsa tıklansın aynı tepkiyi verir.
- **Boşluk** — Final. Hareket durur, ekran kararır, ortada tek bir sert cümle kalır. Kapı kapanır; geri dönüş hissi yok.

Anlatım: "Siteyi bölüm bölüm kurdum: şeker, yakınlık, damla, zehir, boşluk. Kaydırdıkça pembe dünya yavaş yavaş zehirleniyor."

## Etkileşim
İmleç bir kalp; kaydırma ilerledikçe içi pembeden yeşile döner. Mobilde imleç yok; aynı renk geçişi ekranın kenar parlamasında olur. Butonlar önce "evet" der, sonra "vazgeç" der ama vazgeçmeye izin vermez.

## Ses
Sitenin sesi şarkı değil; sitenin kendi ses dünyası. Ses dosyası yok, tamamı kodla (Web Audio API) üretilir; telif ve aset gerekmez. "Sesli gir" butonu, telefonların sesi başlatmak için istediği dokunuşu da sağlar.
- **Kapı:** sessiz; ses yalnızca "sesli gir" ile başlar.
- **Şeker:** nesneler gelirken kısa, tiz plastik "pat" sesleri; arkada nefes ritmiyle şişip sönen yumuşak bir uğultu.
- **Yakınlık:** uğultu yaklaşır, yoğunlaşır.
- **Damla:** uğultunun perdesi hafifçe kayar; ses bozulmaya başlar.
- **Zehir:** ses boğuklaşır ve yavaşlar (filtre kapanır, perde düşer).
- **Boşluk:** sessizlik.

Ses ilk teslimde yok; hareket oturduktan sonra ayrı adımda denenir. Kulağa ucuz ya da "8-bit oyun" gibi gelirse çıkarılır, "sessiz gir" kalır. Final ekran kaydı sessiz alınır ya da site sesi kısık tutulur; arkadaki şarkıyla çakışmamalı.

Anlatım: "Sitenin sesini de kodla ürettim, şarkıyı değil. Pembe zehirlendikçe ses de bozuluyor."

## GPT aset listesi
Hepsi düz zeminde, ayrı ayrı, aynı malzeme tanımıyla üretilir. Dosya adları sabittir; yer tutucular bu adlarla kurulur, sonra yalnızca dosya değişir.

| Dosya | İçerik |
|---|---|
| kalp-01.webp, kalp-02.webp, kalp-03.webp | pembe plastik kalp, üç açı |
| yildiz-krom.webp | krom yıldız |
| damla-pembe.webp | erimiş şeker damlası, pembe |
| damla-yesil.webp | erimiş şeker damlası, asit yeşili |
| top-plastik.webp | parlak plastik top |
| kalp-eriyen.webp | eriyen kalp |
| leke-asit.webp | asit yeşili sıvı lekesi |
| doku-parlama.webp | 2000'ler ekran parlaması dokusu |
| zemin-pudra.webp | pudra pembe arka plan gradyanı |

Malzeme tanımı (her isteme eklenir): "parlak pembe plastik ve erimiş şeker dokusu, yumuşak pembe stüdyo ışığı, hafif krom yansıma, düz tek renk zemin, ürün fotoğrafı açısı, 2000'ler pop estetiği".

## Bu sitenin Toz Pembe olduğunu kanıtlayan üç karar
1. Pembenin yeşile zehirlenmesi (sözlerdeki çelişki).
2. Grup halinde tepki veren nesneler (senkron koreografi).
3. Sona doğru hareketin ölüp ekranın kararması (şarkının yalnız bitişi).

## Video anlatımı için en güçlü an
"Pembe yavaş yavaş zehirleniyor." Kanca buradan çıkar; final kaydırmasında Damla → Zehir geçişi gösterilir.
