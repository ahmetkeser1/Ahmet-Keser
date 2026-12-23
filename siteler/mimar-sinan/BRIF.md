# Brif: Sinan, Hassa Mimarları Ocağı

Bu dosya, bu klasördeki site üzerinde çalışan herkesin ilk okuyacağı dosyadır. Koda dokunmadan önce baştan sona oku.

Not: Reponun kökündeki `CLAUDE.md` ve diğer kural dosyaları bırakılan "Tarihte Uygulama" serisi için yazıldı. Bu site için geçerli olan kararlar bu dosyadadır. İki dosya çelişirse Ahmet'e sor.

## Ne yapıyoruz

Mimar Sinan'ın bugün çalışan bir mimarlık ofisi varmış gibi hazırlanmış, ciddi bir portfolyo sitesi. Kısa videoda gösterilecek. Hedef: izleyen kişi "ne güzel site" desin. "Ne ilginç fikir" ya da "ne güzel animasyon" demesi hedefi kaçırmaktır.

Bu bir deneme bölümüdür. Tutarsa "tanınan kişi artı bildik site tipi" serisi olur.

## His cümlesi

Beş yüz yıldır ayakta duran işlerin sahibi, kendini anlatmaya ihtiyaç duymaz.

Sonuçları: site az konuşur, büyük boşluk bırakır, hiçbir yerde bağırmaz.

## Akış

- Kurgudaki ziyaretçi: bir yapı yaptırmak isteyen biri. Amacı "bu ofis benim yapımı yapabilir mi" sorusuna cevap bulmak ve görüşme istemek.
- Gerçek izleyici: kısa videoyu izleyen, Ahmet'i tanımayan kişi. İlk üç saniyede anlaması gereken tek şey: "Mimar Sinan'ın sitesi bu."

Bölümler sırasıyla:

- Açılış: küçük satır, yapı fotoğrafı, kenardan kenara "Sinan". Kuruldu.
- Seçilmiş işler: üç yapı, yıllarıyla ve çırak, kalfa, usta etiketleriyle. Liste kuruldu, satırlar henüz bir yere gitmiyor.
- Proje sayfası: seçilen yapının fotoğrafı, planı, birkaç satır bilgi. Kurulmadı.
- Ofis: Sinan'ı anlatan kısa bölüm. Kurulmadı.
- Müşteriler: saray, hanım sultanlar, vezirler. Kurulmadı.
- Görüşme isteği: "Ne yaptırmak istiyorsunuz?" ve "Yapı kimin adına?" soran form. Sitenin aksiyonu budur. Kurulmadı.

## Dönem yalnızca üç yerde görünür

Site şimdiki zamanla konuşur, yıllar ve kurum gerçek kalır. Geri kalan her şey bugünün mimarlık sitesi gibidir.

- Ofisin adı: Hassa Mimarları Ocağı. "Mimarbaşı, 1538'den beri."
- Müşteri bölümü: saray, hanım sultanlar, vezirler.
- Görüşme formu: "Ocak, sarayın ve vezirlerin ısmarladığı yapıları üstlenir."

Siteyi baştan sona döneme uyarlama. O zaman fikir sitenin önüne geçer.

## Doğrulanmış bilgiler

Ekrana yalnızca bunlar girer. Yeni bir bilgi eklenecekse önce kaynağından doğrulanır ve buraya yazılır. Emin olunmayan bilgi ekrana konmaz.

- Şehzade Camii, İstanbul, 1548, çıraklık eseri.
- Süleymaniye Camii, İstanbul, 1557, kalfalık eseri.
- Selimiye Camii, Edirne, 1575, ustalık eseri.
- Sinan 1538'de Hassa Mimarları Ocağı'nın başına geçti.
- Ocak, sarayın ve vezirlerin ısmarladığı yapıların tasarımını, maliyet hesabını ve denetimini yapardı.
- İş verenler arasında padişahlar, hanım sultanlar ve veziriazamlar var.
- Sinan'ın yaptığı yapı türleri arasında cami, köprü, hamam ve su yolu var.

Kaynaklar: TRT Haber, Habertürk, Belleten, DergiPark, OMÜ mimarlık ders notu, FSM Üniversitesi açık erişim yayını.

## Yasak listesi

- Çini deseni ve lale motifi.
- Altın rengi.
- Eskitilmiş kâğıt dokusu.
- Hat yazısını süs olarak kullanmak.
- Camilerin iç mekân renklerini siteye taşımak. İç mekân çok renklidir ve his cümlesiyle çelişir. İç mekân fotoğrafı az ve seçilerek kullanılır.
- Ortada başlık ve üç kart düzeni, mor geçişli zemin, her yerde aynı belirme efekti.
- Görsel olarak üretilmiş, birbirini tutmayan parlak görseller.

## Yazı

- Başlık ve gövde: Newsreader. Başlık 300 kalınlıkta, gövde 400.
- Küçük etiketler: Hanken Grotesk, 500 kalınlık, 13 piksel.
- Gövde metni en az 16 piksel.
- Başlığın ince çizgileri videoda sıkıştırma yüzünden bozulursa bir kademe kalına geçilir. Bu ilk video kaydında kontrol edilecek.
- Yazı dosyaları `fonts/` klasöründe, dışarıdan yüklenmez.

## Renk

- Zemin, taş: `#EFE9E0`
- Mürekkep: `#2A2A2C`
- Soluk metin: `#655D59`
- Görsel yeri: `#D9D0C4`

Kontrast: mürekkep 11,9, soluk metin 5,3. İkisi de 4,5 sınırının üstünde. Yeni renk eklenirse kontrastı ölçülür.

Renkler tek bir eski fotoğraftan örneklendi, kesin palet değil.

## Boşluk ve düzen

- 8 piksel tabanlı boşluk sistemi.
- Ana hedef telefon: 390x844.
- Yan boşluk 24, üst boşluk 48, alt boşluk 96. Alt boşluk her bölümde üstün iki katıdır.
- Başlık kenardan kenara oturur.
- Yazı alanında tek ince çizgi kullanılır, bir pikseldir. Süs değildir, sayfayı kuran çizgidir.
- Ekranın yarısına kadar boş alan bırakılabilir.
- Dokunma alanı en az 44x44.

## Hareket kuralları

- Her şey yalnızca dikey hareket eder. Yana kayma, dönme, büyüyüp küçülme yok.
- Hiçbir şey belirerek gelmez. Yazılar ve görseller çizginin arkasından yükselerek açılır.
- Hareket yavaş başlar, yavaşlayarak durur ve kullanıcıyı bekletmez. Açılış hareketleri yaklaşık 0,6 saniye, dokunma tepkileri bunun üçte biri kadar.
- Hareket azaltmayı seçmiş kullanıcıda hiçbir şey oynamaz.

Yeni bir hareket eklenecekse önce şu üç soru cevaplanır: ne, neden, kaldırırsak ne olur. Cevabı olmayan hareket eklenmez.

## Tek keşif anı: ışığın geçişi

Açılıştaki yapı fotoğrafının üstünden, sayfa açılırken ve kaydırdıkça bir ışık şeridi geçer.

Anlamı: günler geçer, ışık değişir, yapı durur.

Sitede başka bir keşif anı olmaz. İkinci bir tane eklemek ikisini de zayıflatır.

Açık soru: ışık fazla incelikli kalabilir. Ahmet telefonda bakıp karar verecek.

Elenen aday: çizimden yapıya geçiş. Çizim ile fotoğrafın birebir örtüşmesi gerekir, bu aseti bulmak zor. Proje sayfasında denenebilir.

## Asetler

- `img/suleymaniye.jpg`: Süleymaniye, 1890 dolayı fotokrom baskı, kamu malı. Çözünürlüğü deneme için yeterli, son site için daha büyüğü gerekir.
- Çizim dili için referans: Cornelius Gurlitt, Die Baukunst Konstantinopels, 1912, kamu malı. İnce, tek kalınlıkta çizgi; kesitte dolu siyah duvar. MIT Dome arşivinde duruyor.
- Her asetin gerçek bir kaynağı ve kullanım hakkı olur. Kaynağı buraya yazılır.

## Pano ve denemeler

Figma dosyasında iki sayfa var: "Sinan Pano" (dünya referansları), "Sinan Yazı" (yazı denemesi). Görüntü üretmeden ya da yeni bölüm kurmadan önce panoya bak.

## Çalışma biçimi

- Her şey Türkçe yazılır, kod yorumları dahil.
- Orta nokta karakteri hiçbir yerde kullanılmaz.
- Bölüm ve katman adlarında numara kullanılmaz.
- Bir seferde tek iş. Bir bölüm kurulur, Ahmet telefonda bakar, onaylarsa sıradakine geçilir.
- Yeni bir bölümü çizmeden ya da kodlamadan önce akışı anlatılır: kim giriyor, ne görüyor, ne yapıyor.
- Ahmet'in söylediği hemen onaylanmaz; görüş söylenir, katılınmayan yer belirtilir.
- Sayfanın altında "Bu sayfa bir tasarım çalışmasıdır" notu durur.
- Tek dosyalık yapı korunur: `index.html` içinde stil ve betik, yanında `fonts/` ve `img/`.
