# 🛠️ Teknoloji Yığını: Health Compass

## Mimari Karar: Neden Bu Yapı?

Health Compass için **hafif, hızlı geliştirilebilir ve deploy edilmesi kolay** bir mimari seçilmiştir.

Proje iki katmandan oluşur:

```
[KULLANICI TARAYICISI]
        |
        | HTTP İstekleri (JSON)
        v
[BACKEND — Python + Flask]
        |
        | API Çağrısı
        v
[GOOGLE GEMİNİ API]
```

Neden karmaşık bir mimari (mikroservis, veritabanı, authentication vb.) tercih edilmedi?

- Proje, tek bir görev odaklıdır: semptom al → analiz et → göster
- Kullanıcı verisi saklanmayacak → veritabanı gerekmez
- Hız ve basitlik, maintainability açısından en uygun seçimdir
- Bireysel buildathon projesinde aşırı karmaşıklık zaman kaybıdır

---

## 1. Frontend — Kullanıcının Gördüğü Katman

### Teknoloji: Saf HTML5 + CSS3 + JavaScript (Vanilla ES6+)

**React, Vue, Angular gibi framework'ler neden seçilmedi?**

| Kriter | Framework (React vb.) | Vanilla JS |
|---|---|---|
| Öğrenme eğrisi | Yüksek | Düşük |
| Kurulum karmaşıklığı | `npm`, `node_modules`, build süreci gerektirir | Hiçbir şey gerekmez |
| Deploy kolaylığı | Build adımı zorunlu | HTML dosyasını direkt yükle |
| Bu proje için yeterlilik | Fazla güçlü (overkill) | ✅ Tam yeterli |
| Lovable / Netlify uyumu | Ek yapılandırma gerekir | ✅ Direkt çalışır |

Health Compass'ın arayüzü 4–5 ekrandan oluşur. React'in sunduğu component yönetimi, state management gibi avantajlar bu ölçekte anlamsız karmaşıklık yaratır.

### Frontend Dosya Yapısı

```
features/
├── static/
│   ├── css/
│   │   └── style.css          # Tüm görsel tasarım
│   └── js/
│       ├── main.js            # Sayfa geçişleri ve genel mantık
│       ├── symptom-form.js    # Semptom formu ve giriş yönetimi
│       ├── triage-result.js   # Triage sonucunu ekranda render etme
│       └── expert-search.js   # Uzman arama ve listeleme
└── templates/
    ├── index.html             # Ana sayfa — iki akışa giriş
    ├── symptoms.html          # Semptom giriş ekranı
    ├── loading.html           # Analiz yükleme ekranı (animasyonlu)
    ├── result.html            # Triage sonuç kartı
    └── experts.html           # Uzman listesi
```

### CSS Yaklaşımı

Framework kullanılmaz (Bootstrap, Tailwind vb. tercih edilmez). Gerekçe:
- Bootstrap projeye jenerik bir görünüm kazandırır
- Tailwind build süreci gerektirir
- El yazısı CSS, projeye özel, temiz ve kontrol edilebilir bir tasarım sağlar

CSS değişkenleri (`:root`) ile tutarlı renk ve tipografi sistemi kurulur:

```css
:root {
  /* Renk Sistemi — Triage Seviyeleri */
  --renk-acil: #DC2626;         /* Kırmızı — ACİL */
  --renk-bugun: #D97706;        /* Turuncu — BUGÜN */
  --renk-bekleyebilir: #2563EB; /* Mavi — YARINa bırakılabilir */
  --renk-ev-takibi: #16A34A;    /* Yeşil — EV TAKİBİ */

  /* Tipografi */
  --yazi-ana: 'IBM Plex Sans', sans-serif;  /* Tıbbi/profesyonel his */
  --yazi-baslik: 'Syne', sans-serif;        /* Modern, güçlü başlıklar */

  /* Aralıklar */
  --bosluk-s: 8px;
  --bosluk-m: 16px;
  --bosluk-l: 32px;
  --bosluk-xl: 64px;
}
```

### JavaScript Yaklaşımı

Vanilla JS ile yapılacaklar:

```javascript
// 1. Sayfa geçişleri (SPA benzeri davranış — sayfa yenilemeden geçiş)
function sayfayiGoster(sayfaId) { ... }

// 2. Semptom formunu Flask backend'e gönderme
async function semptomuGonder(semptomMetni) {
  const yanit = await fetch('/api/analiz', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ semptom: semptomMetni })
  });
  const veri = await yanit.json();
  triageSonucunuGoster(veri);
}

// 3. Triage sonucunu dinamik olarak ekrana yaz
function triageSonucunuGoster(veri) {
  document.getElementById('aciliyet-seviyesi').textContent = veri.aciliyet;
  // ...
}
```

---

## 2. Backend — Sunucu Katmanı

### Teknoloji: Python 3.11 + Flask 3.x

**Neden Python?**

- Google Gemini API'nin en olgunlaşmış resmi kütüphanesi Python için mevcuttur (`google-generativeai`)
- Yapay zeka / ML ekosisteminin dili Python'dur — ileride genişletme kolaylaşır
- Sözdizimi sade ve okunabilirdir

**Neden Flask ve FastAPI değil?**

| Kriter | Flask | FastAPI |
|---|---|---|
| Öğrenme eğrisi | Çok düşük | Orta |
| Kurulum | `pip install flask` | Ek bağımlılıklar gerekir |
| Bu proje için yeterlilik | ✅ Tam yeterli | Fazla güçlü (overkill) |
| Dokümantasyon | Çok zengin, Türkçe kaynak bol | İngilizce ağırlıklı |
| Asenkron destek | Temel düzeyde | Güçlü — ama bu projede kritik değil |

Flask, bu projenin ihtiyaçları için mükemmeldir. FastAPI'nin asenkron ve otomatik dokümantasyon avantajları Health Compass'ın kapsamında anlamsız karmaşıklık yaratır.

### Backend Dosya Yapısı

```
health-compass/
├── app.py                     # Flask uygulamasının kalbi — tüm route'lar burada
├── gemini_service.py          # Gemini API ile konuşan modül
├── prompt_templates.py        # AI'a gönderilen prompt şablonları
├── requirements.txt           # Bağımlılıklar
└── .env                       # API anahtarı (Git'e yüklenmez!)
```

### `app.py` — Flask Route Tasarımı

```python
from flask import Flask, request, jsonify, render_template
from gemini_service import semptomu_analiz_et, uzman_bul

app = Flask(__name__)

# Ana sayfa
@app.route('/')
def anasayfa():
    return render_template('index.html')

# Semptom analizi endpoint'i
@app.route('/api/analiz', methods=['POST'])
def semptomu_analiz_et_endpoint():
    veri = request.get_json()
    semptom = veri.get('semptom', '')
    ek_bilgi = veri.get('ek_bilgi', {})
    sonuc = semptomu_analiz_et(semptom, ek_bilgi)
    return jsonify(sonuc)

# Uzman bulma endpoint'i
@app.route('/api/uzman-bul', methods=['POST'])
def uzman_bul_endpoint():
    veri = request.get_json()
    uzman_turu = veri.get('uzman_turu')
    sehir = veri.get('sehir')
    uzmanlar = uzman_bul(uzman_turu, sehir)
    return jsonify(uzmanlar)
```

### `gemini_service.py` — AI Entegrasyon Modülü

```python
import google.generativeai as genai
import os, json
from prompt_templates import TRIAGE_PROMPT, UZMAN_PROMPT

genai.configure(api_key=os.environ['GEMINI_API_KEY'])
model = genai.GenerativeModel('gemini-1.5-flash')

def semptomu_analiz_et(semptom: str, ek_bilgi: dict) -> dict:
    prompt = TRIAGE_PROMPT.format(
        semptom=semptom,
        yas=ek_bilgi.get('yas', 'Belirtilmedi'),
        kronik=ek_bilgi.get('kronik_hastalik', 'Hayır'),
        sure=ek_bilgi.get('semptom_suresi', 'Belirtilmedi')
    )
    yanit = model.generate_content(prompt)
    return json.loads(yanit.text)

def uzman_bul(uzman_turu: str, sehir: str) -> dict:
    prompt = UZMAN_PROMPT.format(uzman_turu=uzman_turu, sehir=sehir)
    yanit = model.generate_content(prompt)
    return json.loads(yanit.text)
```

### `prompt_templates.py` — AI Prompt Tasarımı

Bu dosya, Gemini'ye ne söyleneceğini belirler. Prompt kalitesi = uygulama kalitesi.

```python
TRIAGE_PROMPT = """
Sen bir tıbbi yönlendirme asistanısın. Görevin tanı koymak değil,
kullanıcının semptomlarına göre doğru aciliyet seviyesini belirlemektir.

KULLANICI BİLGİLERİ:
- Semptomlar: {semptom}
- Yaş: {yas}
- Kronik hastalık: {kronik}
- Semptom süresi: {sure}

Yalnızca aşağıdaki JSON formatında yanıt ver, başka hiçbir şey yazma:
{{
  "aciliyet": "ACİL" | "BUGÜN" | "YARIN" | "EV_TAKİBİ",
  "aciliyet_gerekce": "Neden bu seviye seçildi (1-2 cümle)",
  "uzman_turu": "kardiyoloji | nöroloji | ortopedi | ...",
  "onerilen_adimlar": ["adım 1", "adım 2", "adım 3"],
  "uyari": "Bu bir tıbbi tanı değildir."
}}
"""

UZMAN_PROMPT = """
Sen bir sağlık hizmetleri rehberisin.
{sehir} şehrinde veya yakınında {uzman_turu} alanında deneyimli,
erişilebilir uzman hekimleri ve kurumları listele.

Yalnızca gerçek ve yasal olarak erişilebilir bilgi ver.
Aşağıdaki JSON formatında yanıt ver:
{{
  "uzmanlar": [
    {{
      "ad": "Prof. Dr. ...",
      "uzmanlik": "...",
      "kurum": "... Hastanesi",
      "sehir": "...",
      "randevu": "MHRS üzerinden | Telefon: ... | Özel randevu"
    }}
  ]
}}
"""
```

---

## 3. Yapay Zeka Katmanı

### Teknoloji: Google Gemini 1.5 Flash

**Neden Gemini ve OpenAI (ChatGPT) değil?**

| Kriter | Gemini 1.5 Flash | GPT-4o Mini |
|---|---|---|
| Türkçe anlama kalitesi | ✅ Çok güçlü | İyi |
| Ücretsiz kullanım kotası | ✅ Yüksek (buildathon için ideal) | Sınırlı |
| Yanıt hızı | ✅ Çok hızlı | Orta |
| JSON çıktı güvenilirliği | ✅ Yüksek | Yüksek |

**Neden "Flash" modeli, "Pro" değil?**

- Flash, Pro'dan çok daha hızlı yanıt verir
- Maliyet açısından çok daha ekonomiktir
- Triage yönlendirme görevi için Flash'ın kapasitesi fazlasıyla yeterlidir
- Pro modeli; akademik makale analizi, çok adımlı karmaşık akıl yürütme gibi görevler için gereklidir

---

## 4. Deployment (Yayınlama)

### Frontend: Netlify

```
GitHub'a push et → Netlify otomatik deploy eder → Canlı link hazır
```

- Tamamen ücretsiz
- HTTPS otomatik
- Saniyeler içinde canlıya alır

### Backend: Render.com

```
GitHub'a push et → Render otomatik deploy eder → Flask API canlıda
```

- Ücretsiz katman mevcut (750 saat/ay — buildathon için yeterli)
- Environment variable olarak `GEMINI_API_KEY` güvenle saklanır
- Herhangi bir sunucu bilgisi gerekmez

---

## 5. Geliştirme Ortamı

### Gerekli Kurulumlar

```bash
# 1. Python kontrolü
python --version   # 3.9+ olmalı

# 2. Bağımlılıkları yükle
pip install flask google-generativeai python-dotenv

# 3. API anahtarını ayarla (.env dosyası oluştur)
echo "GEMINI_API_KEY=buraya_anahtarini_yaz" > .env

# 4. Uygulamayı başlat
python app.py

# Tarayıcıda aç: http://localhost:5000
```

### `requirements.txt`

```
flask==3.0.3
google-generativeai==0.7.2
python-dotenv==1.0.1
```

---

## 6. Güvenlik Kararları

| Risk | Çözüm |
|---|---|
| API anahtarının sızması | `.env` dosyasına saklanır, `.gitignore`'a eklenir — asla kaynak koduna yazılmaz |
| Kullanıcı verisi gizliliği | Hiçbir semptom verisi veritabanına kaydedilmez |
| Yanlış tıbbi bilgi riski | Her yanıtta zorunlu uyarı: *"Bu uygulama tıbbi tanı koymaz"* |
| Kötüye kullanım (spam) | Flask'ta basit rate limiting (flask-limiter paketi) |

---

## Özet Tablo

| Katman | Teknoloji | Gerekçe |
|---|---|---|
| Kullanıcı Arayüzü | HTML5 + CSS3 + Vanilla JS | Sade, hızlı, deploy kolaylığı |
| Sunucu | Python 3.11 + Flask 3.x | Gemini entegrasyonu, düşük karmaşıklık |
| Yapay Zeka | Google Gemini 1.5 Flash | Türkçe güç, hız, ücretsiz kota |
| Frontend Deploy | Netlify | Ücretsiz, otomatik, anlık |
| Backend Deploy | Render.com | Ücretsiz Flask barındırma |
| Ortam Yönetimi | python-dotenv | API anahtarı güvenliği |
