# 🔄 Kullanıcı Akışı: Health Compass

## Genel Bakış

Health Compass'da kullanıcı iki ana akıştan birini takip eder:

1. **Semptom Analizi & Triage Akışı** — "Ne yapmalıyım?" sorusuna yanıt
2. **Uzman Bulma Akışı** — "Kime gideyim?" sorusuna yanıt

---

## Akış 1: Semptom Analizi ve Triage

```
[BAŞLANGIÇ]
     |
     v
[Ana Sayfa]
     |
     v
Kullanıcı "Semptomlarımı Anlat" butonuna tıklar
     |
     v
[Semptom Giriş Ekranı]
  - Yazılı açıklama alanı
  - İsteğe bağlı: Sesli giriş butonu
     |
     v
[Ek Bilgi Formu] (opsiyonel, kısa)
  - Yaş aralığı
  - Kronik hastalık var mı? (Evet/Hayır)
  - Semptomlar ne kadar süredir devam ediyor?
     |
     v
[Yapay Zeka Analiz Ekranı]
  "Semptomlarınız değerlendiriliyor..." (yükleme animasyonu)
     |
     v
[Sonuç Ekranı — Triage Kartı]
     |
     +---> 🔴 ACİL: "Hemen Acil Servise Gidin"
     |         → Aciliyet gerekçesi gösterilir
     |         → "Uzman Bul" butonuna yönlendirme (Akış 2)
     |
     +---> 🟡 BUGÜN: "Aynı Gün Doktora Başvurun"
     |         → Hangi uzmana gidileceği belirtilir
     |         → "Uzman Bul" butonuna yönlendirme (Akış 2)
     |
     +---> 🟢 BEKLEYEBİLİR: "Yarın Aile Hekiminize Gidin"
     |         → Evde takip önerileri listelenir
     |
     +---> 🔵 EV TAKİBİ: "Şimdilik Evde Gözlemleyin"
               → 48 saat sonra tekrar değerlendirme hatırlatması
```

---

## Akış 2: Uzman Bulma

```
[Uzman Bul Ekranı]
  — Akış 1'den otomatik yönlendirme VEYA
  — Ana sayfadan doğrudan erişim
     |
     v
[Konum ve Tercih Girişi]
  - Şehir seçimi (dropdown)
  - Uzman türü (otomatik dolu veya manuel seçim)
  - Sağlık sistemi tercihi: Kamu / Özel / Fark Etmez
     |
     v
[Yapay Zeka Eşleştirme]
  "Uzmanlar aranıyor..." (yükleme animasyonu)
     |
     v
[Uzman Listesi Ekranı]
  Her kart şunları içerir:
  - Hekim adı ve uzmanlık alanı
  - Bağlı olduğu hastane / klinik
  - Şehir bilgisi
  - İletişim / randevu bilgisi (varsa)
     |
     v
Kullanıcı bir uzmana tıklar
     |
     v
[Uzman Detay Sayfası]
  - Hakkında kısa bilgi
  - Hangi hastanede çalıştığı
  - Nasıl randevu alınır (MHRS, telefon vb.)
```

---

## Ekran Haritası (Site Map)

```
Ana Sayfa
├── Semptom Analizi (Akış 1)
│   ├── Semptom Giriş Ekranı
│   ├── Ek Bilgi Formu
│   ├── Analiz Yükleme Ekranı
│   └── Triage Sonuç Ekranı
│       └── → Uzman Bul (Akış 2'ye bağlantı)
│
└── Uzman Bul (Akış 2)
    ├── Konum & Tercih Girişi
    ├── Eşleştirme Yükleme Ekranı
    ├── Uzman Listesi
    └── Uzman Detay Sayfası
```

---

## Önemli UX Kararları

| Karar | Gerekçe |
|---|---|
| Sesli giriş seçeneği | Okuma yazma güçlüğü olan veya yazmayı tercih etmeyen kullanıcılar için kapsayıcılık |
| Kısa form (3–4 soru) | Uzun formlar kullanıcıyı uygulamadan kaçırır |
| Renk kodlu triage sonucu | Okuma güçlüğü yaşayan kullanıcılar için görsel netlik |
| Kesin tanı YOK | Yasal ve etik sorumluluktan kaçınmak; yapay zeka doktor değildir |
| Kamu/özel filtresi | Farklı sosyoekonomik gruplara hitap etmek |
