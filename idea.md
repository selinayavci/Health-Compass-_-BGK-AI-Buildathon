# 💡 Proje Fikri: Sağlık Pusulası

## Problem Tanımı

### Bağlam

Türkiye'de ve birçok gelişmekte olan ülkede sağlık hizmetlerine erişimde iki kritik boşluk bulunmaktadır. Bu boşluklar yalnızca coğrafi bir erişim sorunu değil; aynı zamanda **doğru bilgiye ve doğru uzmana ulaşma sorunudur.**

### Sorun 1: Aciliyet Belirsizliği (Triage Boşluğu)

Bireyler günlük yaşamda çeşitli semptomlar yaşadıklarında şu soruyla karşı karşıya kalırlar:

> *"Bu belirtiler için hemen acil servise mi gitmeliyim, yoksa yarın aile hekimime mi başvursam yeterli?"*

Bu belirsizliğin iki tehlikeli sonucu vardır:

- **Aşırı başvuru:** Acil olmayan vakalar acil servislere yığılır, gerçek acil hastalara müdahale gecikmesi yaşanır.
- **Geç başvuru:** Gerçekten acil olan vakalar hafife alınır ve ciddi sağlık kayıplarına yol açar.

### Sorun 2: Uzmanlık Eşitsizliği (Kritik Vakalarda Yönlendirme Boşluğu)

Karmaşık bir ameliyat veya nadir bir hastalık söz konusu olduğunda bireyler şu soruyla baş başa kalır:

> *"Bu alanda deneyimli, güvenilir bir uzman hekime nasıl ulaşabilirim? Şehrimde yoksa nereye gitmeliyim?"*

Sosyoekonomik açıdan dezavantajlı bireyler, bu bilgiye erişmekte en fazla güçlük çeken gruptur. Doğru uzmana ulaşmak çoğunlukla kişisel ilişkilere veya şansa bağlıdır.

---

## Kullanıcı Profili

### Birincil Kullanıcı

- Dijital araçlara erişimi olan, ancak tıbbi konularda profesyonel yönlendirmeden yoksun bireyler
- Yaş aralığı: 25–55
- Semptom yaşayan kişi ya da hasta yakını
- Acil mi değil mi kararını vermekte zorlanan herkes

### İkincil Kullanıcı

- Uzman hekim bulmakta güçlük çeken, küçük şehirlerde veya kırsal alanda yaşayan bireyler
- Yurtdışında yaşayan ve Türkiye'deki sağlık sistemine yabancı olan Türk vatandaşları

---

## Yapay Zekanın Rolü

Sağlık Pusulası, yapay zekayı iki kritik aşamada kullanır:

### Aşama 1 — Semptom Analizi ve Öncelik Belirleme

| Girdi | Çıktı |
|---|---|
| Kullanıcının tarif ettiği semptomlar | Aciliyet seviyesi (Acil / Bugün / Yarın / Evde Takip) |
| Kısa tıbbi geçmiş (kronik hastalık, ilaç vb.) | Hangi uzmana başvurulması gerektiği |
| Semptomların ne zamandır sürdüğü | Net ve anlaşılır eylem önerisi |

> **Not:** Yapay zeka kesin tıbbi tanı koymaz; yalnızca yönlendirme ve önceliklendirme yapar.

### Aşama 2 — Konum Bazlı Uzman Eşleştirme

| Girdi | Çıktı |
|---|---|
| Kullanıcının bulunduğu şehir | İlgili alanda deneyimli hekim listesi |
| İhtiyaç duyulan uzmanlık alanı | Erişilebilir hastane ve klinik önerileri |
| Tercih (kamu/özel) | Randevu veya iletişim bilgileri |

---

## Sağlık Pusulası'nı Farklı Kılan Nedir?

| Özellik | Genel Semptom Uygulamaları | Sağlık Pusulası |
|---|---|---|
| Odak | "Ne hastalığım var?" | "Şimdi ne yapmalıyım?" |
| Uzman Yönlendirme | ❌ Yok | ✅ Var (konuma göre) |
| Aciliyet Sınıflandırma | Genel | Kişiselleştirilmiş |
| Kritik Vaka Desteği | ❌ Yok | ✅ Var |
| Hedef Kitle | Genel | Dezavantajlı gruplara öncelik |

---

## Sosyal Etki Hedefi

Sağlık Pusulası, YGA'nın sosyal adalet misyonu doğrultusunda:

- Sağlık okuryazarlığını artırmayı,
- Acil servis yükünü azaltmayı,
- Ekonomik ve coğrafi engellerden bağımsız olarak herkesin doğru sağlık kararı alabilmesini

hedeflemektedir.
