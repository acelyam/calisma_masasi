# Öğretmen Masası — Kişisel Eğitim ve Belge Yönetim Portalı

Öğrenci takip çizelgesi, görsel arşivi, saat/takvim, notlarım, oyunlarım ve **Marifet Projesi belgeleri** (Sınavlar, Cevap Anahtarı, Çalışma Notları) tek bir sol menü altında toplanmıştır.

## Sol Menüdeki Belge Klasörleri

- **Sınavlar** (`public/belgeler/sinavlar/`) — 50 soruluk, 5 seçenekli Öğretmen Değerlendirme Sınavı ve optik cevap formu
- **Cevap Anahtarı** (`public/belgeler/cevap-anahtari/`) — Hızlı kontrol tablosu ve açıklamalı çözüm rehberi
- **Çalışma Notları** (`public/belgeler/calisma-notlari/` ve `public/belgeler/rehber/`) — 12 modül özeti ve Marifet Eğitim Paketi Rehberi

## GitHub ve GitHub Pages'e Yükleme

Bu klasör (`öğretmen-masası`) doğrudan GitHub deposu olarak yüklenmeye ve GitHub Pages üzerinden otomatik yayımlanmaya hazırdır.

1. GitHub'da yeni bir **Public** depo (repository) oluşturun (ör. `ogretmen-masasi`).
2. `öğretmen-masası` klasörünün **içindeki tüm dosya ve klasörleri** (`.github`, `public`, `src`, `index.html`, `package.json`, `vite.config.ts` vb.) deponun ana (`main`) dalına yükleyin.
   - Komut satırından yüklemek için:
     ```bash
     git init
     git branch -M main
     git add .
     git commit -m "Öğretmen Masası ve belge menüleri eklendi"
     git remote add origin https://github.com/KULLANICI_ADINIZ/DEPO_ADINIZ.git
     git push -u origin main
     ```
3. GitHub deponuzda **Settings → Pages → Build and deployment → Source** bölümünü **GitHub Actions** olarak seçin.
4. `.github/workflows/deploy.yml` iş akışı otomatik çalışarak projeyi derleyecek ve birkaç dakika içinde `https://KULLANICI_ADINIZ.github.io/DEPO_ADINIZ/` adresinde yayımlayacaktır.

> **Not:** `vite.config.ts` içinde `base: './'` tanımlıdır ve `public/.nojekyll` dosyası eklenmiştir; bu sayede hem tüm PDF dosyaları hem de `assets/` klasöründeki veriler GitHub Pages alt dizininde sorunsuz açılır.

## Yeni PDF Belgesi Ekleme

1. Yeni PDF dosyanızı `public/belgeler/` altındaki ilgili klasöre (`sinavlar`, `cevap-anahtari` veya `calisma-notlari`) kopyalayın (URL uyumluluğu için Türkçe karakter ve boşluk içermeyen dosya adları önerilir).
2. `src/data/documents.ts` dosyasında ilgili klasörün `files` dizisine yeni dosya kaydını ekleyin ve değişikliği GitHub'a gönderin.

## Yerel Geliştirme (İsteğe Bağlı)

```bash
npm install
npm run dev
```
