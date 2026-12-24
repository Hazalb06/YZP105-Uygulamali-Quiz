# Görev 1 – Veri Analizi ve Olasılık

## Kullanılan veri seti (aralık: 8-9)

| Bilgi | Sayı |
|---|---|
| Toplam e-posta | 400 |
| Gerçek spam | 80 |
| Spam olarak işaretlenen | 100 |
| Tespit edilemeyen gerçek spam | 20 |

## Sayıların hesaplanması

1. **Normal e-posta sayısı:** 400 − 80 = **320**
2. **Doğru tespit edilen spam:** 80 − 20 = **60**
3. **Yanlışlıkla spam olarak işaretlenen normal e-posta:** 100 − 60 = **40**
4. **Doğru sınıflandırılan normal e-posta:** 320 − 40 = **280**

## Sınıflandırma tablosu

| | Sistem "spam" dedi | Sistem "normal" dedi | Toplam |
|---|---|---|---|
| **Gerçekte spam** | 60 (doğru tespit) | 20 (tespit edilemeyen spam) | 80 |
| **Gerçekte normal** | 40 (yanlış alarm) | 280 (doğru sınıflandırma) | 320 |
| **Toplam** | 100 | 300 | 400 |

**Kontrol:** 60 + 20 + 40 + 280 = 400

## Olasılıklar

### 1. Bir e-postanın gerçekten spam olma olasılığı

Gerçek spam / Toplam e-posta = 80 / 400 = 0,20 = **%20**

### 2. Gerçek bir spam e-postanın tespit edilme olasılığı

Doğru tespit edilen spam / Gerçek spam = 60 / 80 = 0,75 = **%75**

### 3. Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı

Doğru tespit edilen spam / Spam olarak işaretlenen = 60 / 100 = 0,60 = **%60**

### 4. Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

Yanlışlıkla işaretlenen normal / Normal e-posta = 40 / 320 = 0,125 = **%12,5**

## Yorum

Sistem her 4 spamdan 3'ünü yakalıyor. Ancak spam olarak işaretlediği her 10 e-postanın 4'ü aslında normal. Bu yüzden sistemin "spam" kararına tek başına güvenmek doğru değildir.
