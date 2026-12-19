# Şablon

Yeni şarkı için bu klasör kopyalanır ve şarkı adıyla yeniden adlandırılır (küçük harf, tire ile: `toz-pembe`).

İlk şarkı (toz-pembe) tamamlanınca iskeleti (Vite yapılandırması, GSAP + Lenis kurulumu, yükleme ekranı, sesli/sessiz giriş, bölüm ve katman sistemi) buraya taşınacak. O zamana kadar bu klasör yalnızca yapıyı tutar.

Her şarkı klasöründe bulunması gerekenler:
- `BRIEF.md` — şarkının tasarım kararları (SARKI-OKUMA.md'ye göre yazılır)
- `PROMPT.md` — Claude Code'a verilecek ilk prompt
- `assets/` — GPT'den üretilen görseller; dosya adları BRIEF.md'de sabitlenir
- Vite projesi (index.html, src/, package.json)
