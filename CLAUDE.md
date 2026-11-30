# Mizan · Proje haritası (token tasarrufu için önce bunu oku)

Gelir, gider ve borç takibi (PWA). https://tcmustafacelik.github.io/mizan/
Veri bu depoda değil: kullanıcı cihazında + isteğe bağlı özel `mizan-data` deposuyla GitHub eşitlemesi.
Kullanıcı kuralları hafızada zaten var; burada tekrar edilmez.

## Dosyalar
- `index.html` (~1,6 MB, ~880 satır, küçültülmüş) — **uygulamanın tamamı**.
- `Gelir-Gider-Takip.html` — aynı uygulamanın tek dosya kopyası (farklı CSP, betikleri github.io'dan alır). **Her kod değişikliği iki dosyaya da aynen uygulanır.**
- `version.json` — `{"build":N,"ver":"N","date":"YYYY-MM-DD","note":"vN: ..."}`; uygulama güncelleme kontrolünü buradan yapar.
- `sw.js` — çevrimdışı + paylaş menüsü + ödeme bildirimleri. Önbellek `V='mizan-vN'`; yalnız kabuk dosyaları değişince artır.
- `bins/*.json` (400 dosya) — kart BIN (ilk 6 hane) → banka/ülke tablosu. Veri dosyası, okuma/düzenleme gerekmez.
- `ocr/` (tesseract + Türkçe), `pdf/` (pdf.js) — yerel kütüphaneler, dokunma.
- `404.html`, `sitemap.xml`, `robots.txt`, `og.png`, ikonlar.

## index.html'i OKUMA — böyle çalış
Satırlar çok uzun; Read tüm dosyayı yükler.
- Bul: `grep -n -o '.\{60\}aranan.\{60\}' index.html`, `grep -o 'function draw[A-Za-z]*' index.html`
- Parça gör: `awk 'NR==N{print substr($0,BAŞ,UZ)}' index.html`
- Düzenle: Python ile tek eşleşmeli değiştirme (`assert s.count(eski)==1`), aynı betikle iki HTML'e birden.

## Ana alanlar (fonksiyon adıyla grep et)
- Çizim: `draw*` (drawLedger, drawPay, drawMonths, drawChart, drawTiles, drawWeek, drawRemind, drawSaveBar…)
- GitHub eşitleme: `gh*` (ghConnect, ghPull, ghPush, ghPack/ghUnpack, ghStart, ghDraw), `GH.repo`
- Diller: `UX.tr / UX.en / UX.ru / UX.ar` + `ux("anahtar")`; yeni metin dört dile de eklenir.
- Sürüm: `APP_VER="N"`; güncelleme: `upCheck`, `upAct`. Hata günlüğü: `tapLog`.

## Sürüm yayınlama
1. `APP_VER="N"` → iki HTML'de de +1.
2. `version.json`: build, ver, date, note (`"vN: kısa açıklama"`).
3. Commit mesajı: `Mizan vN: vN: kısa açıklama`. Doğrudan `main`.
4. "Derle" denince `mizan-derle` becerisi uygulanır.

## Çalışma araçları
- Belgeler: MarkItDown, sonra oku. Graphify bu depoda az işe yarar (küçültülmüş tek dosya); grep yöntemi önce gelir.
- Büyük işte danışman stratejisi: Opus planlar/denetler, mekanik parçalar alt ajana.
