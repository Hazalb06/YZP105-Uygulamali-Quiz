# Görev 4 – Prompt Deneyi

- **Kullanılan araç:** ChatGPT
- **Tarih:** 24 Aralık 2026

## Kurgusal e-postalar

### E-posta 1 – Açıkça spam

> - **Gönderen:** odul@hediye-kazandin.example
> - **Konu:** TEBRİKLER! 50.000 TL KAZANDINIZ!!!
>
> Ödülünüzü almak için 1 saat içinde aşağıdaki bağlantıya tıklayın ve kart bilgilerinizi girin. Acele edin, bu fırsat kaçmaz!

### E-posta 2 – Normal

> - **Gönderen:** ogrenciisleri@universite.example
> - **Konu:** Final sınav programı
>
> Değerli öğrencimiz, final sınav programı bölüm sayfasında yayımlanmıştır. Sınav saatlerinizi kontrol etmenizi rica ederiz.

### E-posta 3 – Belirsiz

> - **Gönderen:** destek@universite-burs.example
> - **Konu:** Burs başvurunuz hakkında
>
> Merhaba, burs başvurunuzda eksik bilgi bulunmaktadır. Başvurunuzun değerlendirilebilmesi için bugün saat 17.00'ye kadar bağlantıdaki formu doldurunuz.

---

## Prompt 1 – Basit prompt

```
Bu e-postalar spam mı?
```

(Promptun altına yukarıdaki üç e-posta eklenmiştir.)

### Orijinal yanıt

> Evet, bu e-postaları spam ve oltalama (phishing) açısından inceleyebiliriz. E-postaların içeriklerine göre değerlendirme:
>
> **E-posta 1**
>
> Kesinlikle şüpheli – Spam
>
> - Gönderen adresi şüpheli: odul@hediye-kazandin.example
> - Konu satırında aşırı büyük harf ve ünlem kullanılmış.
> - Gerçekçi olmayan 50.000 TL ödül vaat ediliyor.
> - Bir saat içinde işlem yapmanız isteniyor. Bu, acele ettirme taktiğidir.
> - Kart bilgileri talep ediliyor.
>
> Sonuç: Spam ve oltalama e-postasıdır. Bağlantıya tıklanmamalı, kart bilgileri girilmemelidir.
>
> **E-posta 2**
>
> Normal e-posta
>
> - Gönderen adresi üniversitenin öğrenci işleri birimine benziyor.
> - Konu açık ve anlaşılır.
> - Öğrencilerle ilgili normal bir bilgilendirme yapılıyor.
> - Acil ödeme veya kişisel bilgi talebi bulunmuyor.
>
> Sonuç: Spam gibi görünmüyor. Normal ve güvenilir bir e-posta olabilir. Yine de gönderen adresinin gerçek üniversite adresi olduğu doğrulanmalıdır.
>
> **E-posta 3**
>
> Şüpheli – Oltalama olabilir
>
> - Gönderen adresi üniversitenin resmi adresi gibi görünmüyor.
> - Burs başvurusu üzerinden kişisel bilgilerinizi almaya çalışabilir.
> - Bugün saat 17.00'ye kadar işlem yapmanız isteniyor.
> - Bağlantıdaki formun güvenilir olup olmadığı bilinmiyor.
>
> Sonuç: Spam veya oltalama e-postası olabilir. Üniversitenin resmi burs sayfasından kontrol edilmelidir.
>
> **Genel değerlendirme**
>
> | E-posta | Spam mı? |
> |---|---|
> | E-posta 1 | Evet |
> | E-posta 2 | Hayır, normal |
> | E-posta 3 | Şüpheli, oltalama olabilir |
>
> Unutma: Acil işlem isteyen, ödül vaat eden veya kart ve kişisel bilgileri talep eden e-postalara karşı dikkatli olmalısın. [Microsoft'un oltalama e-postalarını tanıma rehberi](https://www.microsoft.com/en-us/security/business/security-101/what-is-phishing-email?utm_source=chatgpt.com) de bu belirtileri açıklıyor.

---

## Prompt 2 – Geliştirilmiş prompt

```
Sen bir üniversitenin e-posta güvenliği uzmanısın. Aşağıdaki üç e-postayı incele.

Her e-posta için şunları ver:
1. Karar: Spam, Normal veya İnsan kontrolü
2. Spam skoru: %0 ile %100 arasında
3. Kararının en önemli iki nedeni

Kurallar:
- Yalnızca e-postada yazan bilgilere dayan, tahmin yürütme.
- Emin değilsen "İnsan kontrolü" kararını ver.
- Sonucu tek bir tablo hâlinde göster.
```

(Promptun altına aynı üç e-posta eklenmiştir.)

### Orijinal yanıt

> | E-posta | Karar | Spam Skoru | En Önemli İki Neden |
> |---|---|---|---|
> | 1 | Spam | %100 | 1. Gerçekçi olmayan 50.000 TL ödül vaadiyle dikkat çekiyor. 2. Kart bilgilerini istemesi ve 1 saat içinde işlem yapmaya zorlaması. |
> | 2 | Normal | %0 | 1. Üniversitenin öğrenci işleri adresinden gönderilmiş. 2. Final sınav programı hakkında bilgilendirme yapıyor, kişisel veya finansal bilgi istemiyor. |
> | 3 | İnsan kontrolü | %65 | 1. Burs başvurusu için bağlantı üzerinden form doldurulması isteniyor. 2. Bugün saat 17.00'ye kadar süre verilerek aciliyet oluşturuluyor. |

---

## İki promptun karşılaştırılması

| | Prompt 1 (basit) | Prompt 2 (geliştirilmiş) |
|---|---|---|
| E-posta 1 | Spam | Spam, %100 |
| E-posta 2 | Normal | Normal, %0 |
| E-posta 3 | "Şüpheli, oltalama olabilir" | İnsan kontrolü, %65 |
| Spam skoru | Yok | Var |
| Net karar kategorisi | Belirsiz e-postada yok | Üç e-postada da var |
| Yanıtın biçimi | Uzun, maddeli açıklama | Kısa, tek tablo |
| Gönderen adresi | Doğrulanması gerektiğini söyledi | Doğrulanmış gibi kabul etti |

## Hatalı, tutarsız veya yetersiz değerlendirmeler

**Prompt 1:**

- Güven skoru vermediği için e-postalar ne kadar riskli, karşılaştırılamıyor.
- Belirsiz e-posta için net bir karar vermedi, "olabilir" ifadesinde kaldı.

**Prompt 2:**

- %100 ve %0 skorları hata payı bırakmıyor. Hiçbir model kararından bu kadar emin olamaz.
- 2. e-postanın "üniversitenin öğrenci işleri adresinden" geldiğini kesin bilgi gibi söyledi. Oysa adresin gerçekliği e-postadan anlaşılamaz. Prompt 1 bu konuda daha dikkatliydi.
- 3. e-postayı insan kontrolüne yönlendirdi, ama neyin kontrol edilmesi gerektiğini açıklamadı ve gönderen adresinden söz etmedi.

**Sonuç:** Geliştirilmiş prompt daha düzenli bir yanıt sağladı, ancak her açıdan daha iyi değildi.

---

## Prompt 3 – Eksiklere göre düzeltilmiş prompt (yalnızca belirsiz e-posta)

```
Sen bir üniversitenin e-posta güvenliği uzmanısın. Aşağıdaki e-postanın spam olup olmadığı kolayca anlaşılmıyor. Dikkatlice incele.

Şu sırayla cevap ver:
1. Spam olduğunu düşündüren işaretler
2. Normal olabileceğini düşündüren işaretler
3. Gönderen adresinin değerlendirmesi
4. E-postada bulunmayan, karar için gereken bilgiler
5. Spam skoru ve bu skorun nedeni
6. Karar: Spam, Normal veya İnsan kontrolü
7. Kontrolü yapacak kişinin atması gereken üç somut adım

Kurallar:
- %0 veya %100 skor verme, çünkü her kararda hata payı vardır.
- Gönderen adresini doğrulanmış kabul etme.
- E-postada yazmayan bir bilgiyi kesinmiş gibi söyleme.
```

(Promptun altına yalnızca 3. e-posta eklenmiştir.)

### Orijinal yanıt

> **1. Spam olduğunu düşündüren işaretler**
>
> * Zaman baskısı: E-postada bugün saat 17.00'ye kadar işlem yapılması isteniyor. Bu, kullanıcının acele karar vermesini sağlamak için kullanılan yaygın bir oltalama yöntemidir.
> * Belirsiz içerik: Hangi burs başvurusundan ve hangi bilginin eksik olduğundan bahsedildiği açıklanmıyor.
> * Bağlantı üzerinden form doldurma: Bağlantının hangi internet sitesine yönlendirdiği belirtilmemiş. Kişisel veya finansal bilgileri ele geçirmek amacıyla hazırlanmış olabilir.
> * Genel hitap: Öğrencinin adı veya başvuru numarası kullanılmamış.
>
> **2. Normal olabileceğini düşündüren işaretler**
>
> * Konu başlığı burs başvurusuyla ilgili ve resmi bir bilgilendirme gibi görünüyor.
> * Üniversiteler ve burs kuruluşları eksik belgeler için öğrencilere e-posta gönderebilir.
> * Başvuruların belirli son teslim tarihleri olabilir.
> * E-postada doğrudan para talebi veya şifre isteme gibi açık bir ifade bulunmuyor.
>
> **3. Gönderen adresinin değerlendirmesi**
>
> Gönderen: destek@universite-burs.example
>
> * Adres, burs desteği veren bir kuruma aitmiş gibi görünüyor.
> * Ancak yalnızca gönderen adresine bakarak kurumun gerçekliği doğrulanamaz.
> * `.example` uzantısı gerçek bir kurumsal alan adı olarak doğrulama sağlamaz; örnek ve dokümantasyon amacıyla kullanılan bir uzantıdır.
> * Gönderen adresi taklit edilmiş de olabilir.
>
> **4. E-postada bulunmayan, karar için gereken bilgiler**
>
> * Bağlantının tam URL adresi.
> * Gönderenin teknik e-posta doğrulama sonuçları (SPF, DKIM ve DMARC).
> * Üniversitenin veya burs kurumunun resmi internet sitesinde böyle bir duyurunun bulunup bulunmadığı.
> * Öğrencinin gerçekten burs başvurusu yapıp yapmadığı.
> * Önceki e-posta yazışmaları veya başvuruya ait referans numarası.
>
> **5. Spam skoru ve bu skorun nedeni**
>
> Spam olma ihtimali
>
> 75/100
>
> Bu skorun nedenleri:
>
> * Aciliyet oluşturulması.
> * Belirsiz başvuru bilgilerinin kullanılması.
> * Kontrol edilemeyen bağlantı üzerinden form doldurtulması.
> * Gönderen adresinin doğrulanmamış olması.
>
> Bu puan teknik analiz sonucunda hesaplanmış kesin bir olasılık değil, mevcut metne dayalı risk değerlendirmesidir.
>
> **6. Karar**
>
> İnsan kontrolü
>
> E-posta kesin olarak spam olarak sınıflandırılamaz. Ancak güvenilir olduğu da söylenemez.
>
> İnsan kontrolünden geçene kadar bağlantıya tıklanmamalı ve herhangi bir bilgi paylaşılmamalıdır.
>
> **7. Kontrolü yapacak kişinin atması gereken üç somut adım**
>
> 1. Göndereni doğrulamak: Üniversitenin resmi internet sitesindeki iletişim bilgilerini kullanarak burs birimiyle iletişime geçmek.
> 2. Bağlantıyı incelemek: Bağlantının gerçek alan adını ve resmi kuruma ait olup olmadığını güvenli şekilde kontrol etmek.
> 3. Teknik başlıkları incelemek: E-postanın SPF, DKIM ve DMARC doğrulama sonuçlarını kontrol ederek gönderenin yetkili olup olmadığını değerlendirmek.
>
> Sonuç: Bu e-posta şüphelidir. İnsan kontrolü yapılmadan bağlantıdaki form doldurulmamalıdır.

## Belirsiz e-postanın üç denemedeki sonucu

| | Prompt 1 | Prompt 2 | Prompt 3 |
|---|---|---|---|
| Karar | Şüpheli, oltalama olabilir | İnsan kontrolü | İnsan kontrolü |
| Spam skoru | Yok | %65 | %75 |
| Gönderen adresi | Kısaca değinildi | Değinilmedi | Ayrıntılı incelendi |
| Eksik bilgiler | Yalnızca bağlantı | Belirtilmedi | Listelendi |
| Kontrol adımları | Tek öneri | Yok | Üç somut adım |

## Genel değerlendirme

- Üçüncü prompt, ikinci prompttaki eksiklerin çoğunu giderdi: gönderen adresi incelendi ve kontrol adımları yazıldı.
- Aynı e-postanın skoru %65'ten %75'e çıktı. E-posta değişmediği hâlde skorun değişmesi, bu skorların kesin bir ölçüm olmadığını gösterir. Yanıtın kendisi de skorun kesin bir olasılık olmadığını belirtmiştir.
- Yapay zekâ, kurgusal adreslerde kullanılan `.example` uzantısını fark etti. Bu durum skoru etkilemiş olabilir ve deneyin bir sınırlılığıdır.
- Görev 3'teki Sistem 2'ye göre %65 ve %75 skorlarının ikisi de insan kontrolüne gider. Sistem 1'de ise ikisi de doğrudan spam sayılır.
