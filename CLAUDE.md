# Hydro — Niş Parfüm Evi

Canlı: https://hydro567.github.io/Hydro-parf-m-evi/
Kullanıcıyla Türkçe konuş.

## Önemli: canlı site `gh-pages` dalından yayınlanır
- `gh-pages` dalı: canlı statik site (index.html, css/style.css, js/*.js). Asıl düzenleme burada yapılır.
- `main` dalı: `client/index.html` ve `client/public/` aynı statik dosyaların kopyası; `client/src/` kullanılmayan eski bir React sürümü (canlıda yok).
- Bir değişiklik yaptığında: `gh-pages`'e gönder, aynı dosyaları `main`'deki `client/` kopyasına da yansıt.
- `index.html`'deki `?v=N` sürüm numaralarını dosya değişince artır (tarayıcı önbelleği için).

## Yapı
- `js/data.js` — dört koku (Aqua, Seyf, Marjinal, Vento): notalar, renkler, `noteTheme.arch` = nota kemeri fotoğraf anahtarları.
- `js/note-photos.js` — nota kemeri fotoğrafları (Wikimedia Commons, lisans bilgisi sayfada gösterilir).
  Sayfa açılınca 12 fotoğrafın hepsi önce küçük sonra büyük boyutta iner.
- `js/art.js` — nota sahnesini çizer. Kemerde yalnızca fotoğraf kullanılır; kodla çizilmiş sahneye düşme kaldırıldı.
- `js/bottle.js`, `js/bottle-forms.js` — 3D şişeler (Three.js CDN). Etiket logosu italik "H" monogram.
- `js/main.js` — sayfa akışı, kaydırma animasyonları.

## Kullanıcının kararları
- Sitede mızrak/trident olmayacak; marka işareti italik **H** (yükleme ekranı, üst menü, şişe etiketi, sekme simgesi).
- Nota görselleri her zaman Wikimedia fotoğrafı olacak; kodla çizilmiş görsel istenmiyor.
