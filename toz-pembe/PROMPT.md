# Claude Code'a ilk prompt

Aşağıdaki metni olduğu gibi kopyalayıp Claude Code'a (bu klasörün içinde) yapıştır.

---

Repo kökündeki CLAUDE.md'yi ve bu klasördeki BRIEF.md'yi oku, ikisine de uy. Şarkı: Toz Pembe. Sitede şarkıya dair hiçbir iz olmayacak; şarkı yalnızca BRIEF.md'deki kararları besliyor.

Bu klasörde Vite + vanilla JS projesi kur: GSAP + ScrollTrigger ve Lenis kurulu olsun. Dikey öncelikli (390x844), masaüstü ikincil.

Bu ilk teslimde yalnızca **Kapı** ve **Şeker** bölümlerini yap:

- Kapı: Yükleme ekranı. Pembe yüzey yavaşça parlıyor, kısa bir davet cümlesi (yer tutucu metin), "sesli gir / sessiz gir" iki buton. Seçim yapılınca Şeker bölümüne geçilir. Bu teslimde ses yok: ses dosyası ya da Web Audio kodu ekleme; seçimi yalnızca bir değişkende sakla, ses sonraki adımda eklenecek.
- Şeker: Tam ekran, pin'li. Ekranı dolduran yuvarlak pembe plastik nesneler; şimdilik yer tutucu olarak pembe daireler ve kalp SVG'leri. Üç katman parallax (arka plan yavaş, orta katman orta, ön plan hızlı). Nesneler hep birlikte nefes alır gibi hareket eder. Kaydırmaya bağlı scrub; kendi kendine akmaz.

Hareket: enerji yüksek. Süreler 0.3-0.5 sn, easing sıçramalı (back.out, hafif elastic). Elemanlar süzülmez, sert gelir; opaklıkla birlikte ölçek ve konum da değişir.

Renk: bu iki bölümde pudra pembe #F6D8E4 → şeker pembe #F4A6C8 geçişi. Asit yeşili henüz hiç görünmeyecek.

Tipografi: Google Fonts'tan şişkin, yuvarlak bir display ile dar, sert bir grotesk seç; bu iki bölümde yalnızca display kullanılır. Seçimini gerekçesiyle söyle.

İmleç: masaüstünde kalp şeklinde özel imleç; mobilde yok.

Aset dosya adlarını BRIEF.md'deki listeye göre `assets/` içinde yer tutucu SVG olarak oluştur; ileride dosyalar değişecek, kod değişmeyecek.

Bitince dev sunucuyu başlat, adresi ver ve hangi kararları neden verdiğini üç cümleyle açıkla. Onay vermeden diğer bölümlere geçme.

---

## Beklenen düzeltme cümleleri (ilk çıktıdan sonra gerekirse)
- "Elemanlar süzülmesin, sert gelsin; süreleri kısalt, easing'i back.out yap."
- "Bölüm geçişi kaydırmaya tam kilitli olsun, kendi kendine akmasın."
- "Katmanlar aynı hızda gidiyor; arka planı yavaşlat, ön planı hızlandır."
- "Nesneler tek tek değil, hep birlikte nefes alsın."
- "Bu bir landing page gibi duruyor; başlık-metin düzenini boz, nesneler ekranı doldursun."
