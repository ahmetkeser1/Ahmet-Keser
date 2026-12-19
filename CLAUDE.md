# Kanal şablonu: "Şarkı Site Olsaydı"

Bu repo "Şarkı Site Olsaydı" serisinin kütüphanesidir. Her şarkı kendi klasöründe, kendi başına çalışan bir Vite projesidir. Yalnızca içinde açıldığın şarkı klasöründe çalış; diğer şarkı klasörlerine dokunma.

## Ne yapıyoruz
Bir şarkının web sitesi biçiminde var olmuş halini yapıyoruz. Site şarkıyı anlatmaz, şarkı gibi davranır.
Sitede şarkı adı, söz, sanatçı adı, albüm kapağı, klip görseli, fotoğraf OLMAZ. Şarkı yalnızca tasarım kararlarını besler; her şarkının kararları kendi klasöründeki `BRIEF.md` dosyasındadır.

Test: siteden şarkıya dair her ipucu çıkarıldığında site hâlâ o şarkı gibi hissettiriyorsa doğru yoldayız.

## Teknik iskelet
- Vite + vanilla JS + CSS. React yok.
- GSAP + ScrollTrigger (scrub ve pin), Lenis yumuşak kaydırma.
- Tek sayfa, tam ekran bölümler. Kaydırma = zaman çizgisi.
- Dikey öncelikli: 9:16 (390x844) ana hedef, masaüstü ikincil. Site videoda telefon ekranında kaydırılarak gösterilecek.
- 60 fps hedefi: yalnızca transform, opacity ve filter animasyonu; will-change dikkatli; görseller WebP.
- Yer tutucu modu: görseller gelene kadar her aset düz renkli SVG/CSS şekil olarak kurulur. Aset dosya adları baştan sabittir (`assets/` içinde, BRIEF.md'deki liste), sonra yalnızca dosya değişir, kod değişmez.

## Yapı
- Bölümler isimle adlandırılır, numara kullanılmaz (kodda da: `bolum-seker`, `bolum-damla`).
- Her bölüm tam ekran ve pin'li, kendi zaman çizgisi vardır; bölümler arası geçiş kaydırmayla scrub edilir, kendi kendine akmaz.
- Katmanlı parallax: arka plan (yavaş), orta katman (orta), ön plan (hızlı). Her bölümde en az üç katman.
- Yükleme ekranı ve "sesli gir / sessiz gir" seçimi şablonun parçasıdır.
- 8 piksel tabanlı boşluk sistemi.

## Hareket kuralları
- Her sitenin bir enerji eğrisi vardır; süreler ve easing bu eğriden türer. Eğri BRIEF.md'de verilir.
- Elemanlar yalnızca opaklıkla gelmez; ölçek, konum ve bulanıklık birlikte değişir.
- Hover ve imleç davranışı her sitede özeldir, BRIEF.md'de tanımlanır.
- Kurumsal landing page kalıpları (hero + özellikler + CTA, kart ızgarası, navbar) yasaktır.
- Çıta: ödül alan deneysel siteler seviyesinde pürüzsüzlük ve sinematik his. "Güzel sayfa" yetmez; kaydırırken "nasıl yapmış" dedirtmeli.

## Çalışma biçimi
- Önce iskelet ve bölüm geçişleri yer tutucularla kurulur, hareket oturtulur; aset sonra gelir.
- İlk teslim her zaman yalnızca ilk iki bölümdür; onay gelmeden diğer bölümlere geçilmez.
- Her adımda çalışan bir sayfa bırak; yarım bölüm bırakma.
- Her teslimin sonunda hangi kararları neden verdiğini üç cümleyle açıkla; bu açıklama videoda kullanılacak.
- Türkçe yaz: yorumlar, commit mesajları, açıklamalar.
