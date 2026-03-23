# ✅ Görev Listesi — Health Compass
> `prd.md` belgesinden türetilmiştir. Her görev bağımsız olarak tamamlanabilir.

**Durum İşaretleri:**
`[ ]` Yapılmadı &nbsp;|&nbsp; `[x]` Tamamlandı &nbsp;|&nbsp; `[~]` Devam ediyor

---

## 🗂️ FAZA 0 — Proje Kurulumu

> Geliştirmeye başlamadan önce tamamlanması gereken altyapı adımları.

- [ ] **T-00.1** GitHub'da `health-compass` adında yeni bir repository oluştur
- [ ] **T-00.2** Yerel bilgisayarda proje klasörünü oluştur ve GitHub'a bağla
- [ ] **T-00.3** Aşağıdaki klasör ve dosya yapısını oluştur:
  ```
  health-compass/
  ├── app.py
  ├── gemini_service.py
  ├── prompt_templates.py
  ├── requirements.txt
  ├── .env
  ├── .gitignore
  └── features/
      ├── static/css/style.css
      ├── static/js/main.js
      ├── static/js/symptom-form.js
      ├── static/js/triage-result.js
      ├── static/js/expert-search.js
      └── templates/
          ├── index.html
          ├── symptoms.html
          ├── loading.html
          ├── result.html
          └── experts.html
  ```
- [ ] **T-00.4** `.gitignore` dosyasına `.env` satırını ekle (API anahtarının GitHub'a yüklenmemesi için)
- [ ] **T-00.5** `requirements.txt` dosyasını oluştur ve şu paketleri yaz:
  ```
  flask==3.0.3
  google-generativeai==0.7.2
  python-dotenv==1.0.1
  flask-limiter==3.5.0
  ```
- [ ] **T-00.6** Terminal'de `pip install -r requirements.txt` komutunu çalıştır
- [ ] **T-00.7** [aistudio.google.com](https://aistudio.google.com) adresinden Gemini API anahtarı al
- [ ] **T-00.8** `.env` dosyasına `GEMINI_API_KEY=aldigin_anahtar` satırını yaz
- [ ] **T-00.9** `README.md`, `idea.md`, `user-flow.md`, `tech-stack.md`, `prd.md` dosyalarını projeye ekle

---

## 🐍 FAZA 1 — Backend: Flask Sunucusu

> Python + Flask ile uygulamanın sunucu tarafı kurulur.

### 1A — Temel Flask Uygulaması

- [ ] **T-01.1** `app.py` dosyasında Flask uygulamasını başlat
- [ ] **T-01.2** Ana sayfa route'unu ekle: `GET /` → `index.html` döndür
- [ ] **T-01.3** `python app.py` komutuyla sunucunun `http://localhost:5000` adresinde çalıştığını doğrula

### 1B — Gemini API Entegrasyonu

- [ ] **T-01.4** `gemini_service.py` dosyasında Gemini API bağlantısını kur (`genai.configure`)
- [ ] **T-01.5** `gemini-1.5-flash` modelini seçerek model nesnesini oluştur
- [ ] **T-01.6** `semptomu_analiz_et(semptom, ek_bilgi)` fonksiyonunu yaz
- [ ] **T-01.7** `uzman_bul(uzman_turu, sehir)` fonksiyonunu yaz
- [ ] **T-01.8** Her iki fonksiyonun da Gemini'den dönen metni JSON olarak parse ettiğini doğrula

### 1C — Prompt Şablonları

- [ ] **T-01.9** `prompt_templates.py` dosyasında `TRIAGE_PROMPT` şablonunu yaz
  - Şablon şu alanları içermeli: `{semptom}`, `{yas}`, `{kronik}`, `{sure}`
  - Gemini'den yalnızca JSON döndürmesini iste
  - Beklenen JSON yapısı: `aciliyet`, `aciliyet_gerekce`, `uzman_turu`, `onerilen_adimlar`, `uyari`
- [ ] **T-01.10** `UZMAN_PROMPT` şablonunu yaz
  - Şablon şu alanları içermeli: `{uzman_turu}`, `{sehir}`
  - Beklenen JSON yapısı: `uzmanlar` listesi (ad, uzmanlik, kurum, sehir, randevu)

### 1D — API Endpoint'leri

- [ ] **T-01.11** `POST /api/analiz` endpoint'ini yaz
  - Gelen JSON'dan `semptom` ve `ek_bilgi` alanlarını al
  - `semptomu_analiz_et()` fonksiyonunu çağır
  - Sonucu JSON olarak döndür
- [ ] **T-01.12** `POST /api/uzman-bul` endpoint'ini yaz
  - Gelen JSON'dan `uzman_turu`, `sehir`, `tercih` alanlarını al
  - `uzman_bul()` fonksiyonunu çağır
  - Sonucu JSON olarak döndür

### 1E — Hata Yönetimi

- [ ] **T-01.13** Gemini API'den yanıt gelmezse (timeout) hata mesajı döndür
- [ ] **T-01.14** Geçersiz JSON yanıtı gelirse hata mesajı döndür
- [ ] **T-01.15** Boş semptom girişi gelirse hata mesajı döndür
- [ ] **T-01.16** `flask-limiter` ile rate limiting ekle (IP başına dakikada 10 istek)

---

## 🎨 FAZA 2 — Frontend: HTML Sayfaları

> Kullanıcının gördüğü ekranlar oluşturulur.

### 2A — Ana Sayfa (`index.html`)

- [ ] **T-02.1** Sayfa başlığı ve Health Compass logosunu/ismini ekle
- [ ] **T-02.2** "Semptomlarımı Analiz Et" butonu ekle → `symptoms.html`'e yönlendir
- [ ] **T-02.3** "Uzman Bul" butonu ekle → `experts.html`'e yönlendir
- [ ] **T-02.4** Kısa açıklama metni ekle ("Bu uygulama ne yapar?")

### 2B — Semptom Giriş Ekranı (`symptoms.html`)

- [ ] **T-02.5** Serbest metin giriş alanı ekle (min 10 / max 1000 karakter)
- [ ] **T-02.6** Örnek semptom ipucu metni ekle (placeholder)
- [ ] **T-02.7** "Analiz Et" butonunu ekle
- [ ] **T-02.8** Boş form gönderildiğinde uyarı mesajı göster

### 2C — Ek Bilgi Formu (`symptoms.html` içinde veya ayrı adım)

- [ ] **T-02.9** Yaş aralığı dropdown'ı ekle (0–17 / 18–39 / 40–64 / 65+)
- [ ] **T-02.10** Kronik hastalık radio butonu ekle (Evet / Hayır / Bilmiyorum)
- [ ] **T-02.11** Semptom süresi dropdown'ı ekle (Bugün / 2–3 gün / 1 haftadan fazla)
- [ ] **T-02.12** "Atla ve Devam Et" butonu ekle (form doldurulmak zorunda değil)

### 2D — Yükleme Ekranı (`loading.html`)

- [ ] **T-02.13** CSS animasyonlu yükleme göstergesi ekle
- [ ] **T-02.14** "Semptomlarınız analiz ediliyor..." metni ekle
- [ ] **T-02.15** `aria-live` özelliği ekle (ekran okuyucu desteği)

### 2E — Triage Sonuç Ekranı (`result.html`)

- [ ] **T-02.16** Aciliyet seviyesini büyük ve okunaklı şekilde göster
- [ ] **T-02.17** Aciliyet seviyesine göre arka plan rengini değiştir:
  - ACİL → `#DC2626`
  - BUGÜN → `#D97706`
  - YARIN → `#2563EB`
  - EV TAKİBİ → `#16A34A`
- [ ] **T-02.18** Renk körü kullanıcılar için ikon ekle (🔴🟡🟢🔵)
- [ ] **T-02.19** Aciliyet gerekçesini kısa açıklama olarak göster
- [ ] **T-02.20** Önerilen adımları liste halinde göster
- [ ] **T-02.21** Önerilen uzman türünü göster
- [ ] **T-02.22** "Uzman Bul" butonunu ekle (uzman türünü otomatik taşısın)
- [ ] **T-02.23** Yasal uyarı metnini her kartın altına ekle

### 2F — Uzman Arama Ekranı (`experts.html`)

- [ ] **T-02.24** Şehir giriş alanı ekle (metin veya dropdown)
- [ ] **T-02.25** Uzman türü alanı ekle (result.html'den otomatik gelsin, düzenlenebilir olsun)
- [ ] **T-02.26** Sağlık sistemi tercihi radio butonu ekle (Kamu / Özel / Fark Etmez)
- [ ] **T-02.27** "Uzman Ara" butonunu ekle
- [ ] **T-02.28** Uzman kartlarını listele (ad, uzmanlık, kurum, şehir, randevu)
- [ ] **T-02.29** Uzman bulunamazsa MHRS yönlendirme mesajını göster

---

## 🎨 FAZA 3 — Frontend: CSS Tasarımı

> Uygulamanın görsel tasarımı tamamlanır.

- [ ] **T-03.1** `style.css` dosyasında CSS değişkenlerini (`:root`) tanımla:
  - Triage renkleri (ACİL, BUGÜN, YARIN, EV TAKİBİ)
  - Font ailesi: `IBM Plex Sans` (ana metin) + `Syne` (başlıklar)
  - Boşluk değişkenleri (8px, 16px, 32px, 64px)
- [ ] **T-03.2** Temel sayfa düzenini (layout) oluştur
- [ ] **T-03.3** Buton stillerini tasarla
- [ ] **T-03.4** Form elemanlarını (input, dropdown, radio) stillendir
- [ ] **T-03.5** Triage sonuç kartını stillendir (renkli arka plan, ikon, büyük başlık)
- [ ] **T-03.6** Uzman listesi kartlarını stillendir
- [ ] **T-03.7** Yükleme animasyonunu CSS ile yaz
- [ ] **T-03.8** Responsive (mobil uyumlu) tasarımı ekle — tüm ekranlarda çalışsın
- [ ] **T-03.9** Minimum 14px font boyutunu tüm metinlerde kontrol et
- [ ] **T-03.10** Yasal uyarı metninin her sayfada görünür olduğunu doğrula

---

## ⚙️ FAZA 4 — Frontend: JavaScript

> Sayfa etkileşimleri ve API bağlantıları yazılır.

### 4A — `main.js` — Genel Mantık

- [ ] **T-04.1** Sayfa geçişlerini yönet (SPA benzeri davranış — sayfa yenilemeden geçiş)
- [ ] **T-04.2** Yükleme ekranını göster/gizle fonksiyonlarını yaz

### 4B — `symptom-form.js` — Semptom Formu

- [ ] **T-04.3** "Analiz Et" butonuna tıklandığında form verilerini topla
- [ ] **T-04.4** Boş semptom kontrolü yap, uyarı göster
- [ ] **T-04.5** Form verilerini `POST /api/analiz` endpoint'ine gönder (`fetch` ile)
- [ ] **T-04.6** İstek gönderilirken yükleme ekranını göster
- [ ] **T-04.7** Yanıt geldiğinde `result.html`'e yönlendir ve veriyi aktar

### 4C — `triage-result.js` — Triage Sonucu

- [ ] **T-04.8** API'den gelen JSON verisini ekrana render et
- [ ] **T-04.9** Aciliyet seviyesine göre dinamik renk ataması yap
- [ ] **T-04.10** "Uzman Bul" butonuna tıklandığında `uzman_turu` değerini `experts.html`'e taşı

### 4D — `expert-search.js` — Uzman Arama

- [ ] **T-04.11** `result.html`'den gelen `uzman_turu` değerini form alanına otomatik yaz
- [ ] **T-04.12** "Uzman Ara" butonuna tıklandığında form verilerini topla
- [ ] **T-04.13** Veriyi `POST /api/uzman-bul` endpoint'ine gönder
- [ ] **T-04.14** Gelen uzman listesini ekrana dinamik olarak render et
- [ ] **T-04.15** Uzman bulunamazsa MHRS yönlendirme mesajını göster

---

## 🧪 FAZA 5 — Test

> Her özelliğin doğru çalıştığı doğrulanır.

### 5A — Backend Testleri

- [ ] **T-05.1** `POST /api/analiz` endpoint'ini test et — geçerli semptom gir, doğru JSON dön
- [ ] **T-05.2** `POST /api/analiz` endpoint'ini boş semptomla test et — hata mesajı dönmeli
- [ ] **T-05.3** `POST /api/uzman-bul` endpoint'ini test et — şehir + uzman türü gir, liste dön
- [ ] **T-05.4** Gemini'nin her 4 aciliyet seviyesini de dönebildiğini doğrula (ACİL / BUGÜN / YARIN / EV_TAKİBİ)
- [ ] **T-05.5** Rate limiting'in çalıştığını test et (dakikada 10'dan fazla istek gönder)

### 5B — Frontend Testleri

- [ ] **T-05.6** Ana sayfadan triage akışını baştan sona test et
- [ ] **T-05.7** Ana sayfadan uzman arama akışını baştan sona test et
- [ ] **T-05.8** Ek bilgi formunu atlayarak devam etmenin çalıştığını doğrula
- [ ] **T-05.9** Triage sonucundaki "Uzman Bul" butonunun uzman türünü doğru aktardığını doğrula
- [ ] **T-05.10** Yasal uyarı metninin tüm sonuç ekranlarında göründüğünü doğrula

### 5C — Görsel ve Erişilebilirlik Testleri

- [ ] **T-05.11** Mobil ekranda (375px genişlik) uygulamanın düzgün göründüğünü kontrol et
- [ ] **T-05.12** Tüm butonların klavye (Tab) ile erişilebildiğini doğrula
- [ ] **T-05.13** Minimum 14px font boyutunun tüm metinlerde uygulandığını doğrula
- [ ] **T-05.14** Her aciliyet seviyesinin hem renkle hem ikonla gösterildiğini kontrol et

---

## 🚀 FAZA 6 — Deploy (Yayınlama)

> Uygulama internete alınır.

### 6A — Backend Deploy (Render.com)

- [ ] **T-06.1** [render.com](https://render.com) adresinde ücretsiz hesap aç
- [ ] **T-06.2** GitHub repository'sini Render'a bağla
- [ ] **T-06.3** "Web Service" oluştur, başlangıç komutu olarak `python app.py` gir
- [ ] **T-06.4** Render'ın Environment Variables bölümüne `GEMINI_API_KEY` değerini ekle
- [ ] **T-06.5** Deploy'un başarılı olduğunu ve Flask API'nin canlıda çalıştığını doğrula
- [ ] **T-06.6** Canlı URL'yi not al (örn: `https://health-compass.onrender.com`)

### 6B — Frontend Deploy (Netlify)

- [ ] **T-06.7** [netlify.com](https://netlify.com) adresinde ücretsiz hesap aç
- [ ] **T-06.8** GitHub repository'sini Netlify'a bağla
- [ ] **T-06.9** `features/` klasörünü yayınlama dizini olarak ayarla
- [ ] **T-06.10** Deploy'un başarılı olduğunu ve ana sayfanın açıldığını doğrula
- [ ] **T-06.11** Frontend'deki API çağrılarının Render URL'sine işaret ettiğini doğrula
- [ ] **T-06.12** Canlı URL'yi `README.md` dosyasına ekle

---

## 🎬 FAZA 7 — Teslim Hazırlığı

> Buildathon teslimi için gerekli son adımlar.

- [ ] **T-07.1** Uygulamanın canlı linkini (`yayin-linki`) `README.md`'ye ekle
- [ ] **T-07.2** Demo videosu çek (Loom veya YouTube) — uygulamanın baştan sona kullanımını göster
- [ ] **T-07.3** Demo video linkini `README.md`'ye ekle
- [ ] **T-07.4** Tüm zorunlu dosyaların mevcut olduğunu kontrol et:
  - [ ] `README.md` ✅
  - [ ] `idea.md` ✅
  - [ ] `user-flow.md` ✅
  - [ ] `tech-stack.md` ✅
  - [ ] `prd.md` ✅
  - [ ] `features/` klasörü (kaynak kodlar)
- [ ] **T-07.5** GitHub repository'sinin herkese açık (public) olduğunu doğrula
- [ ] **T-07.6** `.env` dosyasının GitHub'a yüklenmediğini doğrula (`.gitignore` kontrolü)

---

## 📊 İlerleme Özeti

| Faz | Görev Sayısı | Tamamlanan |
|---|---|---|
| Faz 0 — Proje Kurulumu | 9 | 0 |
| Faz 1 — Backend | 16 | 0 |
| Faz 2 — Frontend HTML | 29 | 0 |
| Faz 3 — CSS Tasarımı | 10 | 0 |
| Faz 4 — JavaScript | 15 | 0 |
| Faz 5 — Test | 14 | 0 |
| Faz 6 — Deploy | 12 | 0 |
| Faz 7 — Teslim | 10 | 0 |
| **Toplam** | **115** | **0** |
