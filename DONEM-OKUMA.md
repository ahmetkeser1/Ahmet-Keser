# Dönemi tasarıma çevirme

Her dönem aynı sorulardan geçer. Cevaplar o dönemin `KIMLIK.md` dosyasını oluşturur. Kimlik bir kez yazılır, o dönemin bütün videolarında yeniden kullanılır; her dönem küçük bir tasarım sistemidir.

## Sorular
1. **Malzemesi ne?** İnsanlar neyin üstüne yazıyor, neyle çiziyor? (kâğıt, parşömen, taş, ahşap, deri) Zemin ve dokuyu belirler.
2. **Rengi ne?** Dönemin boyaları, kumaşları, yapıları hangi renklerde? Paleti belirler.
3. **Yazısı ne?** Dönemin yazı karakteri nasıl? Okunabilirlik için Latin harfleri kullanılır; başlık fontu dönemin yazısını hatırlatır, metin fontu okunaklı kalır.
4. **Süslemesi ne?** Dönemin motifleri, kenar süsleri, sembolleri. İkon kuralını belirler.
5. **Gündelik hayatı nasıl işliyor?** Arayüzün içeriğini belirler:
   - Para: ne ile ödeniyor?
   - Zaman: gün nasıl bölünüyor?
   - Ulaşım: bir şey bir yerden bir yere nasıl gidiyor?
   - Ölçü: ağırlık, uzunluk, mesafe nasıl söyleniyor?
   - Hitap: insanlar birbirine nasıl sesleniyor?

## Doğrulama
Her cevabın yanına kaynağı yazılır. Kaynağı bulunamayan ayrıntı kimliğe girmez. Tahmin, "muhtemelen" diye işaretlenir ve ekrana konmaz.

## Çıktı: KIMLIK.md başlıkları
- Dönem ve kapsam (hangi yüzyıl, hangi coğrafya)
- Malzeme ve doku
- Palet
- Tipografi
- İkon kuralı (çizgi kalınlığı, köşe, ızgara, motif)
- Gündelik hayat sözlüğü (para, zaman, ulaşım, ölçü, hitap)
- GPT malzeme tanımı (her doku istemine eklenen tek cümle)
- Bilinçli tavizler
- Kaynaklar

## Çıktı: uygulama BRIEF.md başlıkları
- Eşleşme (dönem ve uygulama)
- Ekran listesi (isimle, numarasız)
- Her ekranda gösterilen tasarım kararı ve gerekçesi
- Prototip etkileşimleri
- Gereken yeni asetler

## Testler
- Dönem testi: dönemin adı ekrandan silinince arayüz hâlâ o dönem mi?
- Herhangilik testi: bu arayüz başka bir dönem için de yapılmış olabilir mi? Olabiliyorsa kimlik zayıf.
- Uygulama testi: arayüz bugünkü karşılığı kadar kullanılabilir mi? Süs kullanımı bozuyorsa süs gider.
- Video testi: anlatılan her kararın ekranda bir karşılığı var mı?
