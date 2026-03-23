# 📋 Ürün Gereksinim Belgesi (PRD)
# Health Compass

| Alan | Bilgi |
|---|---|
| **Ürün Adı** | Health Compass |
| **Belge Versiyonu** | v1.0 |
| **Tarih** | Mart 2025 |
| **Kapsam** | AI Buildathon — MVP |
| **Durum** | Taslak |

---

## 1. Ürün Vizyonu

### 1.1 Misyon

Health Compass, yapay zeka destekli semptom analizi ve uzman hekim yönlendirmesi aracılığıyla sağlık hizmetlerine erişimdeki bilgi boşluğunu kapatmayı hedefleyen bir mini web uygulamasıdır. YGA'nın sosyal fayda misyonu ve UpSchool'un kapsayıcılık ilkelerinden ilham alınarak geliştirilmiştir.

### 1.2 Vizyon Cümlesi

> "Herkes, nerede yaşadığından veya sosyal çevresinden bağımsız olarak, sağlıkla ilgili kararlarında doğru yönlendirmeye anında erişebilmelidir."

### 1.3 Temel Değer Önerisi

Health Compass, piyasadaki genel semptom kontrol uygulamalarından farklı olarak **"ne hastalığın var?"** sorusuna değil, **"şimdi ne yapmalısın?"** sorusuna yanıt verir. Bu yaklaşım uygulamayı bir tıbbi bilgi bankası değil, gerçek bir karar rehberi haline getirir.

---

## 2. Problem Tanımı

### 2.1 Sorun 1 — Aciliyet Belirsizliği (Triage Boşluğu)

Bireyler günlük semptomlar karşısında durumun aciliyetini doğru değerlendirememektedir. Bu belirsizlik iki kritik sonuç doğurur:

- **Aşırı başvuru:** Acil olmayan vakalar acil servislere yığılır, gerçek acil hastalara müdahale gecikmesi yaşanır.
- **Geç başvuru:** Gerçekten acil olan vakalar hafife alınır ve ciddi sağlık kayıplarına yol açar.

### 2.2 Sorun 2 — Uzmanlık Eşitsizliği (Yönlendirme Boşluğu)

Karmaşık ya da nadir bir hastalık söz konusu olduğunda bireyler ilgili alanda deneyimli uzmana nasıl ulaşacaklarını bilememektedir. Doğru uzmana erişim büyük ölçüde kişisel ilişkilere veya şansa bağlıdır; bu durum sosyoekonomik eşitsizliği derinleştirir.

### 2.3 Etkilenen Kullanıcı Grupları

| Grup | Sorun |
|---|---|
| Şehir merkezindeki ortalama birey | Hangi semptomu ciddiye alacağını bilemiyor |
| Kırsal/küçük şehir sakini | Uzmana ulaşma yolunu bilemiyor |
| Hasta yakını | Sevdiklerini doğru yönlendiremiyor |
| Yurtdışındaki Türk vatandaşı | Türkiye sağlık sistemine yabancı |

---

## 3. Hedef Kullanıcılar

### 3.1 Birincil Kullanıcı (Primary Persona)

**"Kaygılı Aile Ferdi"**

- Yaş aralığı: 25–55
- Dijital araçlara temel düzeyde erişimi olan
- Semptom yaşayan ya da hasta yakını olan
- Tıbbi konularda profesyonel yönlendirmeden yoksun
- Acil mi değil mi kararını vermekte zorlanan herkes

### 3.2 İkincil Kullanıcı (Secondary Persona)

**"Uzak Şehirdeki Hasta"**

- Küçük şehir veya kırsal alanda yaşayan
- İlgili uzmana şehrinde ulaşamayan
- Hangi şehre, hangi hastaneye gideceğini bilemeyen

---

## 4. Ürün Kapsamı (Scope)

### 4.1 MVP Kapsamında OLAN Özellikler

| # | Özellik | Açıklama | Öncelik |
|---|---|---|---|
| F-01 | Semptom Girişi | Kullanıcı semptomlarını yazılı olarak girer | 🔴 Zorunlu |
| F-02 | Ek Bilgi Formu | Yaş, kronik hastalık, semptom süresi | 🔴 Zorunlu |
| F-03 | AI Triage Analizi | Gemini API ile aciliyet seviyesi belirleme | 🔴 Zorunlu |
| F-04 | Triage Sonuç Kartı | Renk kodlu aciliyet + eylem önerisi | 🔴 Zorunlu |
| F-05 | Uzman Yönlendirme | Uzmanlık alanı önerisi | 🔴 Zorunlu |
| F-06 | Uzman Arama | Şehir bazlı uzman/hastane listesi | 🔴 Zorunlu |
| F-07 | Yasal Uyarı | Her sonuçta "tanı değildir" uyarısı | 🔴 Zorunlu |

### 4.2 MVP Kapsamında OLMAYAN Özellikler

| Özellik | Gerekçe |
|---|---|
| Kullanıcı hesabı / giriş sistemi | Kapsam dışı, veri saklanmayacak |
| Randevu alma entegrasyonu | MHRS API entegrasyonu zaman alır |
| Sesli giriş | Opsiyonel — ileriki versiyona bırakıldı |
| Çoklu dil desteği | MVP tek dil (Türkçe) |
| Mobil uygulama (iOS/Android) | Web uygulaması öncelikli |
| Tıbbi görüntü analizi | Kapsam dışı |

---

## 5. Fonksiyonel Gereksinimler

### 5.1 F-01 — Semptom Girişi

**Açıklama:** Kullanıcı yaşadığı semptomları serbest metin olarak sisteme girer.

**Kabul Kriterleri:**
- Metin alanı minimum 10, maksimum 1000 karakter kabul eder
- Boş form gönderildiğinde uyarı mesajı gösterilir
- Giriş alanı Türkçe karakter destekler
- Kullanıcı "Analiz Et" butonuna tıkladığında F-02'ye geçilir

### 5.2 F-02 — Ek Bilgi Formu

**Açıklama:** Triage kalitesini artırmak için kısa bir ek bilgi formu sunulur.

**Alanlar:**

| Alan | Tip | Seçenekler | Zorunlu mu? |
|---|---|---|---|
| Yaş aralığı | Dropdown | 0–17 / 18–39 / 40–64 / 65+ | Hayır |
| Kronik hastalık | Radio | Evet / Hayır / Bilmiyorum | Hayır |
| Semptom süresi | Dropdown | Bugün / 2–3 gün / 1 haftadan fazla | Hayır |

**Kabul Kriterleri:**
- Form atlanabilir ("Devam Et" butonu mevcut)
- Doldurulan alanlar AI promptuna eklenir, boş alanlar "Belirtilmedi" olarak iletilir

### 5.3 F-03 — AI Triage Analizi

**Açıklama:** Kullanıcı girdisi Gemini API'ye gönderilir, yapılandırılmış JSON yanıt alınır.

**Sistem Davranışı:**
- İstek gönderildiğinde yükleme animasyonu gösterilir
- Gemini'den yanıt 10 saniye içinde gelmezse hata mesajı gösterilir
- Yanıt JSON formatında parse edilir

**Gemini'ye Gönderilen Veri Yapısı:**
```
semptom: [kullanıcı metni]
yas: [seçilen aralık veya "Belirtilmedi"]
kronik_hastalik: [Evet/Hayır/Belirtilmedi]
semptom_suresi: [seçilen süre veya "Belirtilmedi"]
```

**Gemini'den Beklenen Yanıt Yapısı:**
```json
{
  "aciliyet": "ACİL | BUGÜN | YARIN | EV_TAKİBİ",
  "aciliyet_gerekce": "string",
  "uzman_turu": "string",
  "onerilen_adimlar": ["string"],
  "uyari": "string"
}
```

### 5.4 F-04 — Triage Sonuç Kartı

**Açıklama:** Analiz sonucu kullanıcıya renk kodlu kart olarak sunulur.

**Aciliyet Seviyeleri:**

| Seviye | Renk | Mesaj | Kullanıcı Aksiyonu |
|---|---|---|---|
| 🔴 ACİL | #DC2626 Kırmızı | "Hemen Acil Servise Gidin" | Uzman Bul butonu aktif |
| 🟡 BUGÜN | #D97706 Turuncu | "Aynı Gün Doktora Başvurun" | Uzman Bul butonu aktif |
| 🟢 YARIN | #2563EB Mavi | "Yarın Aile Hekiminize Gidin" | Evde takip önerileri |
| 🔵 EV TAKİBİ | #16A34A Yeşil | "Şimdilik Evde Gözlemleyin" | 48 saat sonra tekrar değerlendirme hatırlatması |

**Kabul Kriterleri:**
- Aciliyet seviyesi büyük, okunaklı şekilde gösterilir
- Gerekçe kısa açıklama olarak gösterilir
- Önerilen adımlar liste halinde sıralanır
- Her kartın altında yasal uyarı metni bulunur

### 5.5 F-05 — Uzman Yönlendirme

**Açıklama:** Triage sonucunda kullanıcıya hangi uzmanlık alanına başvurması gerektiği belirtilir.

**Kabul Kriterleri:**
- Uzmanlık alanı Türkçe ve anlaşılır biçimde yazılır (örn: "Kardiyoloji (Kalp)" )
- "Uzman Bul" butonu tıklandığında F-06 ekranına yönlendirme yapılır
- Uzman türü otomatik olarak F-06 arama formuna aktarılır

### 5.6 F-06 — Uzman Arama

**Açıklama:** Kullanıcı, bulunduğu şehri girerek ilgili uzmanlık alanında hekim ve kurumları listeler.

**Form Alanları:**

| Alan | Tip | Zorunlu mu? |
|---|---|---|
| Şehir | Metin / Dropdown | Evet |
| Uzman türü | Metin (F-05'ten otomatik gelir) | Hayır (düzenlenebilir) |
| Sağlık sistemi tercihi | Radio: Kamu / Özel / Fark Etmez | Hayır |

**Listelenen Uzman Kartı İçeriği:**
- Hekim adı ve unvanı
- Uzmanlık alanı
- Bağlı olduğu kurum / hastane
- Şehir bilgisi
- Randevu yöntemi (MHRS / telefon / özel)

**Kabul Kriterleri:**
- En az 1, en fazla 5 uzman listelenir
- Gemini gerçek ve erişilebilir bilgi veremiyorsa "Bilgi bulunamadı, MHRS üzerinden arama yapınız" mesajı gösterilir

### 5.7 F-07 — Yasal Uyarı

**Açıklama:** Her analiz sonucunda ve uzman listesinde zorunlu yasal uyarı gösterilir.

**Uyarı Metni:**
> "⚠️ Health Compass bir tıbbi tanı aracı değildir. Sunulan bilgiler yalnızca genel yönlendirme amaçlıdır. Sağlık kararlarınız için mutlaka bir sağlık profesyoneliyle görüşünüz."

---

## 6. Fonksiyonel Olmayan Gereksinimler

### 6.1 Performans

| Kriter | Hedef |
|---|---|
| Gemini API yanıt süresi | ≤ 10 saniye |
| Sayfa yükleme süresi | ≤ 3 saniye |
| API timeout durumunda kullanıcı bildirim süresi | ≤ 10 saniye |

### 6.2 Kullanılabilirlik

- Arayüz mobil uyumlu (responsive) olmalıdır
- Minimum 14px font boyutu kullanılmalıdır
- Renk körü kullanıcılar için aciliyet seviyeleri yalnızca renkle değil, ikonla da gösterilmelidir
- Türkçe karakter desteği tüm giriş alanlarında sağlanmalıdır

### 6.3 Güvenlik

| Risk | Önlem |
|---|---|
| API anahtarı sızması | `.env` dosyasında saklanır, `.gitignore`'a eklenir |
| Kullanıcı verisi gizliliği | Semptom verileri sunucuda depolanmaz |
| Spam / kötüye kullanım | `flask-limiter` ile rate limiting (IP başına dakikada 10 istek) |
| Yanlış tıbbi yönlendirme | Her yanıtta zorunlu yasal uyarı |

### 6.4 Erişilebilirlik

- WCAG 2.1 AA standardına uyum hedeflenir
- Tüm butonlar klavye ile erişilebilir olmalıdır
- Yükleme durumları ekran okuyuculara bildirilmelidir (`aria-live`)

---

## 7. Teknik Gereksinimler

### 7.1 Sistem Mimarisi

```
[KULLANICI TARAYICISI]
  HTML5 + CSS3 + Vanilla JS
        |
        | HTTP POST (JSON)
        v
[BACKEND — Python 3.11 + Flask 3.x]
  app.py / gemini_service.py / prompt_templates.py
        |
        | google-generativeai SDK
        v
[GOOGLE GEMİNİ 1.5 FLASH API]
```

### 7.2 Teknoloji Kararları

| Katman | Teknoloji | Gerekçe |
|---|---|---|
| Frontend | HTML5 + CSS3 + Vanilla JS | Sade, hızlı, deploy kolaylığı, framework gerektirmez |
| Backend | Python 3.11 + Flask 3.x | Gemini SDK desteği, düşük karmaşıklık |
| Yapay Zeka | Google Gemini 1.5 Flash | Türkçe güç, hız, ücretsiz kota |
| Frontend Deploy | Netlify | Ücretsiz, otomatik CI/CD |
| Backend Deploy | Render.com | Ücretsiz Flask barındırma |
| Ortam Yönetimi | python-dotenv | API anahtarı güvenliği |

### 7.3 API Endpoint Tanımları

| Endpoint | Method | Girdi | Çıktı |
|---|---|---|---|
| `/` | GET | — | `index.html` |
| `/api/analiz` | POST | `{semptom, ek_bilgi}` | `{aciliyet, gerekce, uzman_turu, adimlar, uyari}` |
| `/api/uzman-bul` | POST | `{uzman_turu, sehir, tercih}` | `{uzmanlar: [...]}` |

### 7.4 Hata Yönetimi

| Durum | Kullanıcıya Gösterilen Mesaj |
|---|---|
| Gemini API yanıt vermedi | "Şu an sunucuya ulaşamıyoruz. Lütfen birkaç dakika sonra tekrar deneyin." |
| Geçersiz JSON yanıtı | "Analiz tamamlanamadı. Semptomlarınızı daha ayrıntılı yazarak tekrar deneyiniz." |
| Boş semptom girişi | "Lütfen semptomlarınızı açıklayan en az birkaç kelime giriniz." |
| Uzman bulunamadı | "Bu şehir için kayıtlı uzman bulunamadı. MHRS (mhrs.gov.tr) üzerinden arama yapabilirsiniz." |

---

## 8. Kullanıcı Hikayeleri (User Stories)

| # | Hikaye | Kabul Kriteri |
|---|---|---|
| US-01 | Semptom yaşayan bir kullanıcı olarak, durumun aciliyetini öğrenmek istiyorum, böylece gereksiz yere acil servise gitmeyeyim. | Kullanıcı semptomunu girdiğinde renk kodlu aciliyet kartı gösterilir. |
| US-02 | Hasta yakını olarak, sevdiğimin semptomlarını girerek ne yapması gerektiğini anlamak istiyorum. | Semptom başkası adına da girilebilir, sonuç anlaşılır Türkçe ile sunulur. |
| US-03 | Küçük bir şehirde yaşayan biri olarak, uzmana ulaşmak için hangi şehre gitmem gerektiğini bilmek istiyorum. | Uzman arama sonuçlarında farklı şehirlerdeki kurumlar listelenebilir. |
| US-04 | Uygulamayı kullanan biri olarak, yapay zekanın kesin tanı koymadığını bilmek istiyorum. | Her sonuç ekranında yasal uyarı metni görünür. |
| US-05 | Kullanıcı olarak, hangi uzman türüne başvurmam gerektiğini anlamak istiyorum. | Triage sonucunda uzmanlık alanı açıkça belirtilir ve uzman aramaya otomatik aktarılır. |

---

## 9. Başarı Metrikleri

### 9.1 Buildathon Kapsamı (Kısa Vadeli)

| Metrik | Hedef |
|---|---|
| Triage akışının baştan sona çalışması | %100 |
| Uzman arama akışının çalışması | %100 |
| Gemini API entegrasyonunun çalışması | %100 |
| Mobil uyumluluk | Tüm modern tarayıcılarda çalışır |
| Demo videosunun hazır olması | Evet |

### 9.2 Sosyal Etki Hedefleri (Uzun Vadeli)

| Hedef | Gösterge |
|---|---|
| Sağlık okuryazarlığını artırma | Kullanıcıların triage sonucunu anlayıp uygulaması |
| Acil servis yükünü azaltma | Gereksiz acil başvurularının önüne geçilmesi |
| Eşit erişim sağlama | Kırsal/küçük şehir kullanıcılarının da uzman bilgisine ulaşması |

---

## 10. Riskler ve Azaltma Stratejileri

| Risk | Olasılık | Etki | Azaltma Stratejisi |
|---|---|---|---|
| Gemini API yanlış triage seviyesi verebilir | Orta | Yüksek | Prompt mühendisliği + zorunlu yasal uyarı |
| Gemini gerçek olmayan uzman bilgisi verebilir | Orta | Yüksek | "Bilgiyi doğrulayın" uyarısı + MHRS yönlendirmesi |
| API kotasının dolması | Düşük | Orta | Rate limiting + fallback mesajı |
| Kullanıcının yanlış semptomu girmesi | Yüksek | Orta | Açık yönlendirici form + örnek semptom ipuçları |
| Deploy sürecinde teknik sorun | Düşük | Yüksek | Netlify + Render alternatif olarak birbirini destekler |

---

## 11. Ekler

### 11.1 Proje Dosya Yapısı

```
health-compass/
├── README.md
├── idea.md
├── user-flow.md
├── tech-stack.md
├── prd.md
├── app.py
├── gemini_service.py
├── prompt_templates.py
├── requirements.txt
├── .env                    # Git'e yüklenmez
├── .gitignore
└── features/
    ├── static/
    │   ├── css/
    │   │   └── style.css
    │   └── js/
    │       ├── main.js
    │       ├── symptom-form.js
    │       ├── triage-result.js
    │       └── expert-search.js
    └── templates/
        ├── index.html
        ├── symptoms.html
        ├── loading.html
        ├── result.html
        └── experts.html
```

### 11.2 Bağımlılıklar

```
flask==3.0.3
google-generativeai==0.7.2
python-dotenv==1.0.1
flask-limiter==3.5.0
```

### 11.3 Referans Belgeler

- `idea.md` — Problem tanımı ve ürün fikri
- `tech-stack.md` — Teknoloji kararları ve gerekçeleri
- `user-flow.md` — Kullanıcı akış diyagramları
- `README.md` — Kurulum ve çalıştırma talimatları
