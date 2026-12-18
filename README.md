# İlan Panosu

Ad Soyad: Ramazan Dudu

Canlı site: https://duduramazan925.github.io/webtek-ilan-panosu/

## Adımlar

### Adım 0: Depo ve ilk sayfa
GitHub'da `webtek-ilan-panosu` adında herkese açık bir depo açıp bilgisayarıma bağladım. İçine boş bir başlık sayfası koyup GitHub Pages'i `main` dalından açtım.

### Adım 1: Anlamsal iskelet
Sayfayı `header`, `nav`, `main`, `section` ve `footer` etiketleriyle böldüm. Böylece sayfanın hangi bölümün ne işe yaradığı hem bana hem tarayıcıya daha net oluyor.

### Adım 2: Başvuru formu
Ad soyad, e-posta, telefon, bağlantı, ilgi alanı ve onay kutusu olan bir form yaptım. `required`, `type` ve telefon için `pattern` ile hataları tarayıcının göstermesini sağladım. `form.js` ise form gönderilince "Başvurunuz alındı." yazıp formu temizliyor.

### Adım 3: Renk teması
Renkleri `:root` içinde `--ton` ve `--ana` CSS değişkenleriyle ayarladım. `--ton` değerini ödevdeki formülle hesapladım ve 93 oldu. Değeri değiştirince tüm başlık ve düğme renkleri birlikte değişiyor.

### Adım 4: Duyarlı ızgara
İlan listesini `repeat(auto-fit, minmax(280px, 1fr))` ile CSS Grid yaptım. Ekran daralınca kartlar tek sütuna iniyor, genişleyince sütun sayısı artıyor.

### Adım 5: İlanları JSON'dan çekme
`app.js` içinde `fetch` ile `ilanlar.json` dosyasını okuyup her ilan için JavaScript ile kart ürettim. Yanıt başarılı değilse (örneğin 404) hata fırlatıyorum ve sayfada "yükleniyor, boş, hata, veri" durumlarından uygun olanı gösteriyorum. `await`'i silince ve JSON dosyasına fazladan virgül koyunca çıkan hataları da deneyip okudum. Listeye iki yeni ilan da ekledim.

### Adım 6: Filtre ve arama
Alan seçimi ve arama kutusuyla ilanları `filter` ile süzüyorum. Arama büyük küçük harf fark etmeden pozisyon ve firma adında bakıyor. Sonuç yoksa "Gösterilecek ilan yok." yazıyor.

### Adım 7: Başvuracaklarım listesi
Her kartta "Listeme ekle / Listemden çıkar" düğmesi var. Seçilen ilanların `id`'lerini `localStorage`'da `basvuracaklarim` anahtarında saklıyorum, bu yüzden sayfa yenilenince de kalıyor. Tek bir dinleyiciyi `#ilanlar` listesine koydum (event delegation). `dataset.id` metin geldiği için `Number` ile sayıya çevirdim.

### Adım 8: Modüllere ayırma
Veri çekme işini `veri.js` dosyasına taşıyıp `export` ettim, `app.js`'te `import` ile kullanıyorum. `index.html`'de `type="module"` olmazsa "Cannot use import statement outside a module" hatası çıkıyor, bunu da denedim.

## Yapay zekâ kullanımı
Konuları anlamak, hata mesajlarını okumak ve bazı kod parçaları için Claude'dan yardım aldım. Kodları kendim yapıştırıp çalıştırdım, "Deneyin" kutularını kendim yaptım. Ödevin sorumluluğu bende.