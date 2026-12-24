# Görev 3 – Karar Mekanizması Tasarlama

## Karar aralıkları

| Karar | Sistem 1 (daha fazla spam engeller) | Sistem 2 (normal mesajları korur) |
|---|---|---|
| Spam | %60 – %100 | %90 – %100 |
| İnsan kontrolü | %25 – %59 | %50 – %89 |
| Normal | %0 – %24 | %0 – %49 |

**Sistem 1'in mantığı:** Spam sınırı düşük tutulmuştur. Böylece daha çok spam engellenir, ama normal mesajların engellenme riski artar.

**Sistem 2'nin mantığı:** Spam sınırı yüksek tutulmuştur. Yalnızca çok emin olunan mesajlar engellenir, ama bazı spamlar gelen kutusuna ulaşabilir.

## Altı e-postanın sonuçları

| E-posta | Spam skoru | Sistem 1 | Sistem 2 | Aynı mı? |
|---|---|---|---|---|
| A | %98 | Spam | Spam | Evet |
| B | %85 | Spam | İnsan kontrolü | Hayır |
| C | %67 | Spam | İnsan kontrolü | Hayır |
| D | %52 | İnsan kontrolü | İnsan kontrolü | Evet |
| E | %29 | İnsan kontrolü | Normal | Hayır |
| F | %8 | Normal | Normal | Evet |

## Karşılaştırma

| | Sistem 1 | Sistem 2 |
|---|---|---|
| Spam | 3 (A, B, C) | 1 (A) |
| İnsan kontrolü | 2 (D, E) | 3 (B, C, D) |
| Normal | 1 (F) | 2 (E, F) |

## Tercihim: Sistem 2

- Üniversite e-postalarında sınav, burs ve ders duyuruları bulunur. Böyle bir mesajın kaybolması, gelen kutusuna bir spam düşmesinden daha zararlıdır.
- Veri setimde 40 normal e-posta yanlışlıkla spam sayılmıştı (%12,5). Öncelikle bu hatanın azaltılması gerekir.
- Sistem 2, B ve C gibi kesin olmayan mesajları doğrudan engellemek yerine insana gönderir.

**Zayıf yönü:** Sistem 2'de insan kontrolüne daha fazla mesaj gider ve bazı spamlar normal sayılabilir. Örneğin E gerçekte spam ise gelen kutusuna ulaşır. Bunu azaltmak için kullanıcılara "spam olarak bildir" seçeneği sunulabilir.
