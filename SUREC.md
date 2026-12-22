# Video ve arayüz süreci

Her yeni video bu sırayla yapılır. Yöntem Ekmek Parası'nda (Antik Mısır, iş ilanı) denendi. Yöntem tekrar edilir, görünüm tekrar edilmez: her dönem kendi fikrini bulur.

Başlamak için iki bilgi yeter: dönem ve uygulama türü.

## Hedef, hikâye ve akış
- Kullanıcı kim, ne başarmak istiyor?
- Hikâye en başta kurulur: kullanıcı bir şey ister, bir engelle karşılaşır, bir sonuca varır. Ekranlar tanıtım sırasıyla değil, bu olayın sırasıyla dizilir.
- Her ekranın tek görevi olur. Akış şöyle yazılır: kaynak ekran, tetik, eylem, hedef ekran.
- Seçim yapılan her yerde seçilince ne olacağı da yazılır.
- Uygulama adının gerekçesi bulunur; ad videoda gerekçesiyle söylenir.

## Dönem bilgisi
- `DONEM-OKUMA.md` soruları cevaplanır, her cevabın kaynağı yazılır.
- Kaynağı olmayan ayrıntı ekrana konmaz. Kurgu olan kısımlar ayrıca listelenir; videoda gerçekmiş gibi anlatılmaz.

## Moodboard
- Dört kare: Zemin, Renk, Süsleme, Nesne. Tasarımda karşılığı kalmayan kare sonradan çıkarılır.
- Kareler gerçek dönem parçalarıdır. Gelecekte geçen videolarda uzay ajanslarının gerçek fotoğrafları ve ekipmanları kullanılır.
- Yapay zekâ görseli dayanak olmaz.
- Videoda gösterilecek görseller kamu malı ya da CC0 olur. Esin görsellerinde lisans aranmaz; onlardan ilke alınır, tasarım kopyalanmaz, repoya gönderilmez.
- Görselleri bilgisayardaki Claude Code toplar (metin aşağıda). Seçimi Ahmet yapar.
- Her karenin yanına iki satır yazılır: "Gördüm" ve "Çevirdim".
- Tasarım bitince moodboard son hâle göre güncellenir.

## Trend
- Güncel arayüz trendleri araştırılır, 2 ya da 3 tanesi seçilir ve ilk taslağa girer.
- Malzeme dönemden, arayüz dili bugünden gelir.

## Tek büyük fikir
Moodboard ile trendin birleştiği yer burasıdır.
- Ekrandaki en önemli veri bulunur ve görsele çevrilir. Veri yalnızca yazılmaz, görülür.
- Bileşenin kendisi dönemin nesnesine dönüşür.
- Bir öğe çok büyük, gerisi sakin olur. Küçük yazı dokunun üstüne değil, düz panele konur.
- Hareketi baştan düşünülür; videonun ilk saniyesi bu hareket olur.
- Örnek: Ekmek Parası'nda maaş tahıldı, ilan kartı maaş kadar tahılla doldu.

## Ekranlar
- Önce tek ekran çizilir ve Ahmet'e gösterilir. Yön onaylanmadan diğer ekranlara geçilmez.
- Göstermeden önce sorulur: bu bugünün uygulamasına mı, basılı bir forma mı benziyor?
- Her ekranın kendi anı olur, aynı malzeme dili hepsinde sürer.
- Seçim hâlleri, ret ve başarı ekranları da çizilir. Kötü haber veren ekran çıkış yolu gösterir.
- Kontrast en az 4.5:1, dokunma alanı en az 44 piksel, metin en az 16 piksel.
- Kırmızı yazı yalnızca uyarıda kullanılır.

## Prototip
- Aynı kalan katmanların adı ekranlar arasında aynı olur, geçiş akıcı çalışır.
- Kullanıcının seçtiği bilgi sonraki ekranlarda da görünür (değişkenle).
- Ulaşılamayan ekran ve açık kalan bağlantı denetlenir. Hissini Ahmet dener.

## Metin, ses, kurgu
- Metin hikâyenin sırasını izler. Önce ekranda ne olduğu, sonra en fazla yarım cümle nedeni söylenir.
- Moodboard videoda tek kısa andır: 5 ile 8 saniye. Kareler arayüzdeki yerine uçar.
- Metin Ahmet ile birlikte yazılır. Ses parça parça üretilir ve dinletilir.
- Göndermeden önce videonun sesi, kırpmaları ve ekranların platform düğmelerinin altında kalmadığı denetlenir.

## Mısır'dan çıkan dersler
- Hikâye sonda bulununca bir ekran yeniden yapıldı, ek ekranlar çizildi. Hikâye en başta kurulur.
- Dönemi doğru vermek yetmedi: çerçeveli kutu, tüm zemine yayılan doku ve süs bordürü ekranı eskitti.
- Görsel olarak üretilmiş ekran referansı işe yaramadı. Gerçek parça hem dayanak hem malzeme oldu.
- Müze resminden kesilen figürler ve dokular en güçlü malzemeydi. Sonradan çizilen parçalar not edilir.
- Etiket komut gibi değil, sonuç gibi yazılır: "Kendin seç" yerine "Ailede ilk sen".

## Moodboard toplama metni (bilgisayardaki Claude Code için)
İlk altı satır her videoda değiştirilir.

```
Dönem:
Uygulama:
Klasör: donemler/[donem]/[uygulama]/moodboard
Zemin ve Renk için aranan:
Süsleme için aranan:
Nesne için aranan:

Görevin bu dönem için moodboard görsellerini toplamak. Arayüz tasarlama, tasarım kararı verme.

video/ klasörü:
- Yalnızca kamu malı ya da CC0. Önce Wikimedia Commons API'sinde ve müzelerin açık arşivlerinde ara.
- Her kare için en fazla 3 aday, uzun kenar en az 1500 piksel.
- Yalnızca gerçek dönem parçaları. Müze kopyasıysa belirt.
- İçinde insan figürü ya da dönemin nesnesi net görünen resimlere öncelik ver; bunlar arayüzde de kullanılabilir.

esin/ klasörü:
- Lisans şartı yok, en fazla 12 görsel. Her biri için tek cümle: buradan hangi ilke alınabilir?
- Film, oyun ve turistik eşya görseli alma.

Genel kurallar:
- Her görseli açıp bak, aranan şey net değilse ele.
- Yapay zekâ görseli alma.
- KANAL.md dosyasındaki uzak durulacak konulara ve dönemin klişelerine uy.
- Bir site erişimi engellerse zorlama, başka kaynağa geç.
- Bulamadığını boş bırak ve söyle, uydurma.
- Uzun kenarı 3000 pikselden büyükse küçült, her dosya 5 MB altında kalsın.
- Dosya adları küçük harf ve tire ile, numarasız. Mevcut dosyaları değiştirme.

Teslim:
- KAYNAKLAR.md: her görselin adı, tarihi, bağlantısı, lisansı ve tek cümlelik notu.
- video-onizleme.jpg ve esin-onizleme.jpg: adaylar tek görselde, altlarında dosya adları.
- İki önizlemeyi göster ve önerini söyle. GitHub'a yalnızca onaylanan video görsellerini ve KAYNAKLAR.md dosyasını gönder.
```
