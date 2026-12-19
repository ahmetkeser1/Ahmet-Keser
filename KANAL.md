# Kanal kararları

## Kimlik
- Kanal adı: **Ahmet Keser** (yüz gösterilen kişisel kanal; kanal profili kendi fotoğrafı)
- Seri adı: **Şarkı Site Olsaydı** (her başlıkta ve açıklamada geçer, hashtag olarak da kullanılır)
- Platformlar: YouTube Shorts, Instagram Reels, TikTok. Aynı video üçüne de yüklenir.
- Kanalın gerçek getirisi: tasarımcı olarak kişisel marka ve müşteri. Reklam geliri ikincil.

## Kanca (sabit, değişmez)
"[Sanatçı]'nın [Şarkı] şarkısı bir web sitesi olsaydı nasıl görünürdü?"

## Fikrin özü
Şarkıyı tanıtan bir site yapmıyoruz. Şarkı bir şarkı değil de bir web sitesi olarak doğsaydı ne olurdu, onu yapıyoruz. Sitede şarkıdan iz yok: söz, ad, sanatçı, klip görseli, fotoğraf yok. Şarkı yalnızca tasarım kararlarını besler. Site bir şey anlatmaz, bir şey yaşatır.

## Video akışı (sabit kalıp)
1. Kanca cümlesiyle açılış; aynı anda sitenin yarım saniyelik bir flaşı.
2. Karar anlatımı: "Şarkıda şunu fark ettim, şu kararı aldım, şuradan esinlendim." En fazla üç karar anlatılır (genelde renk, tipografi, hareket). Her anlatım cümlesinin ekranda bir karşılığı vardır.
3. Düzeltme anları: "Araç ilk denemede şöyle yaptı, beğenmedim, şöyle düzelttirdim." Bu anlar ayrı bölüm değil, karar anlatımının içinde geçer.
4. Final: site telefon ekranında, kaydırılarak, animasyonlarıyla gösterilir.
Hedef süre: 35-45 saniye. Fazlası varsa aynı şarkıdan ikinci video olur.

## Dürüstlük kuralı
Sitenin yapay zekâyla (Claude Code, GPT görselleri) yapıldığı videoda açıkça söylenir. Kararlar Ahmet'in, üretim aracın. "Ben karar verdim, araç üretti, olmadı tekrar denedim" anlatımı kanalın asıl değeridir.

## Müzik kullanımı
- Şarkı videoda kısa kullanılır: girişte, gerekirse sonda.
- Tercih edilen yol: platformun kendi müzik kütüphanesinden eklemek (keşfedilme avantajı, telif güvenliği). Kütüphane sesi bölünemediği için akış buna göre kurulur.
- Gömülü kullanılırsa Content ID işareti beklenir; süre kısa olsa da "sorun olmaz" diye bir kural yoktur.
- Sanatçı fotoğrafı, klip görüntüsü, albüm kapağı hiçbir yerde kullanılmaz.

## Şarkı seçimi
O hafta Türkiye'de ya da dünyada popüler olan şarkı. Şarkı dikkati çeker, süreç izleme sebebi olur. Başlıkta sanatçı ve şarkı adı geçer.

## Üretim sırası (her şarkı için)
1. Şarkıyı oku (SARKI-OKUMA.md), BRIEF.md yaz.
2. Siteyi yer tutucu görsellerle kur, hareketi oturt. İlk teslim yalnızca iki bölüm; "oha" testi burada yapılır.
3. GPT'den asetleri üret (istemler Claude ile yazılır, tek malzeme tanımıyla), yer tutucularla değiştir.
4. Siteyi yayına al (Vercel, her klasör ayrı proje). Video açıklamasına link konur.
5. Ekran kaydı: prompt yapıştırma anı, ilk çıktı, düzeltmeler, final kaydırma.
6. Seslendirme Ahmet'in kendi sesi; metin birlikte yazılır.

## Çıta
Referans seviye: ysuriadesign.co (tam ekran, sinematik, az yazı, kaydırdıkça dönüşen dünya, pürüzsüz geçişler). 3D şart değil; 2D katmanlı parallax ile aynı his hedeflenir. Pinterest/Behance tarzı "güzel ama durağan" site yapılmaz. Bu seviye tutmuyorsa video yayınlanmaz.

## Repo yapısı
Tek repo, her şarkı kendi klasöründe. `sablon/` yeni şarkıların başlangıç noktası. Claude Code her zaman şarkı klasörünün içinde açılır.

## Beklenen zorluklar
- İlk çıktı hep fazla yumuşak ve "web sitesi gibi" olur; her site 3-5 tur düzeltme ister. Üretim süresine baştan yazılır.
- GPT görselleri tutarsız ışık ve dokuda gelir; her şarkı için tek "malzeme tanımı" yazılıp tüm istemlere eklenir. Sahne değil parça üretilir (arka plan, orta katman, ön plan nesneleri ayrı ayrı).
- Seslendirme ile şarkı çakışmasın: giriş cümlesi ses, sonra müzik ve görsel.
