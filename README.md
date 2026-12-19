# Staj ve İş İlanı Panosu

- **Ad Soyad:** ADINIZ SOYADINIZ
- **GitHub Pages Adresi:** https://<KULLANICI-ADINIZ>.github.io/webtek-ilan-panosu/

*(Not: Depo herkese açık olduğu için öğrenci numarası buraya yazılmamıştır.)*

## Adım Adım Yapılanlar

- **Adım 0:** `webtek-ilan-panosu` deposu oluşturuldu, ilk `index.html` dosyası eklendi ve GitHub Pages yayına alındı.
- **Adım 1:** `header`, `nav`, `main`, `section` ve `footer` öğeleriyle anlamsal HTML5 iskeleti kuruldu; `#durum` ve `#ilanlar` eklendi.
- **Adım 2:** HTML5 doğrulama kurallarına sahip `#basvuru` formu eklendi ve sayfa yenilenmeden bildirim gösteren `form.js` yazıldı.
- **Adım 3:** `stil.css` oluşturuldu ve öğrenci numarasına göre belirlenen `--ton` değişkeni ile renk teması ayarlandı.
- **Adım 4:** İlan kartları için mobil öncelikli (`@media`) duyarlı CSS Grid yerleşimi yapıldı.
- **Adım 5:** `ilanlar.json` içine iki yeni ilan eklendi ve `app.js` dosyasındaki `fetch` ve JSON okuma eksikleri tamamlandı.
- **Adım 6:** Alan süzgeci (`#alan`) ve arama kutusu (`#arama`) eklenip birlikte çalışacak şekilde bağlandı.
- **Adım 7:** Kartlara `.basvur` düğmesi, başlık yanına `#liste-sayisi` sayacı eklendi ve seçilen ilan id'leri `localStorage` içinde `basvuracaklarim` anahtarıyla saklandı.
- **Adım 8:** Veri çekme işlemi `veri.js` modülüne taşındı ve `app.js` sayfaya `type="module"` olarak bağlandı.

## Yapay Zekâ Kullanımı

Adımların düzenlenmesi, CSS yerleşimi ve JavaScript kodunun kontrolünde yapay zekâdan destek aldım; kodları inceleyip kendi tarayıcımda Live Server ve DevTools ile test ettim.
