# Görev 2 – Yapay Zekânın Hatalarını Bulma

Kullanılan veri seti aralığı: 8-9

## Özet

| İfade | Sonuç |
|---|---|
| 1. E-postaların tamamı doğru sınıflandırılmıştır. | Yanlış |
| 2. İki olasılık her zaman aynıdır. | Yanlış |
| 3. %95 güven skorunda hata ihtimali yoktur. | Yanlış |
| 4. Normal e-postanın spama gitmesi önemsizdir. | Yanlış |
| 5. İnsan kontrolüne ihtiyaç yoktur. | Yanlış |

## 1. "Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."

**Sonuç:** Yanlış

**Neden:** Sistem iki tür hata yapmıştır: 20 spamı kaçırmış, 40 normal e-postayı spam saymıştır.

**Sayısal kontrol:**
- Doğru sınıflandırılan: 60 + 280 = 340
- Yanlış sınıflandırılan: 20 + 40 = 60
- Doğruluk oranı: 340 / 400 = %85

**Düzeltilmiş ifade:** 400 e-postanın 340'ı (%85) doğru, 60'ı (%15) yanlış sınıflandırılmıştır.

## 2. "Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."

**Sonuç:** Yanlış

**Neden:** İki olasılığın payı aynıdır (60), ama paydaları farklıdır. Birincisi gerçek spamlara, ikincisi spam olarak işaretlenenlere bölünür.

**Sayısal kontrol:**
- Gerçek spamın tespit edilme olasılığı: 60 / 80 = %75
- Spam işaretli e-postanın gerçekten spam olma olasılığı: 60 / 100 = %60

**Düzeltilmiş ifade:** Bu iki olasılık farklı şeyleri ölçer. Yalnızca kaçırılan spam sayısı ile yanlış alarm sayısı eşitse aynı çıkar. Bu veri setinde sayılar 20 ve 40 olduğu için eşit değildir.

## 3. "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."

**Sonuç:** Yanlış

**Neden:** Güven skoru kesinlik değil, modelin kendi tahminidir. Skor gerçeği tam yansıtsa bile %95, yaklaşık 100 kararın 5'inin yanlış olabileceği anlamına gelir. Model kendine fazla güveniyorsa hata daha da yüksek olabilir.

**Sayısal kontrol:** Veri setinde tek tek güven skorları verilmediği için bu ifade doğrudan kontrol edilemez. Ancak sistemin spam dediği 100 e-postanın 40'ının normal çıkması, modelin kararlarının kesin olmadığını gösterir.

**Düzeltilmiş ifade:** %95 güven skoru yüksek bir ihtimali gösterir, fakat yanlış karar ihtimalini ortadan kaldırmaz.

## 4. "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."

**Sonuç:** Yanlış

**Neden:** Üniversitede sınav tarihi, burs başvurusu veya ders duyurusu gibi önemli bir mesaj spama düşerse öğrenci bunu göremeyebilir ve hak kaybı yaşayabilir.

**Sayısal kontrol:** 320 normal e-postanın 40'ı (%12,5) yanlışlıkla spam sayılmıştır. Yani her 8 normal e-postadan 1'i spama gitmiştir.

**Düzeltilmiş ifade:** Normal bir e-postanın spam klasörüne gönderilmesi önemli bir hatadır ve azaltılmalıdır.

## 5. "Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."

**Sonuç:** Yanlış

**Neden:** Sistem hata yapmaktadır ve bazı e-postalar gerçekten belirsizdir. Bu durumlarda mesajın bağlamını bir insan daha iyi değerlendirebilir.

**Sayısal kontrol:** Sistem 60 e-postada (%15) yanlış karar vermiştir. Belirsiz e-postalar insana yönlendirilseydi bu hataların bir kısmı fark edilebilirdi.

**Düzeltilmiş ifade:** Yapay zekâ kararları hızlandırır, ancak belirsiz ve önemli durumlarda insan kontrolü gereklidir.
