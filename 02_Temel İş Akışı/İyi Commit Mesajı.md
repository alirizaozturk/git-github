---
tags: [git, temel-is-akisi, claude-notu]
created: 2026-12-12
modul: "[[02_Temel İş Akışı]]"
---

# İyi Commit Mesajı Yazmak

## Ne İşe Yarar?

Commit mesajı, altı ay sonra `git log`'a bakan kişiye (çoğu zaman kendine) **bu değişikliğin neden yapıldığını** anlatır. "düzeltme", "asdf", "son hali" gibi mesajlar geçmişi okunmaz hale getirir.

## Yapısı

```
Kısa özet: en fazla ~50 karakter, emir kipinde

Gerekirse bir boş satırdan sonra detaylı açıklama.
Ne değişti değil (onu diff zaten gösteriyor), NEDEN
değişti anlatılır. Satırlar ~72 karakterde kırılır.
```

Uzun mesaj yazmak için `-m` kullanmadan sadece `git commit` yazılır, editör açılır → [[git commit]]

## Kurallar

1. **Başlık kısa olsun** (≈50 karakter). `git log --oneline` sadece bu satırı gösterir.
2. **Emir kipi kullan:** "Giriş sayfasına doğrulama ekle" ✅ — "Doğrulama eklendi" / "Ekledim" ❌. (İngilizcede: "Add login validation")
3. **Başlığın sonuna nokta koyma.**
4. **Başlık ile gövde arasında bir boş satır bırak.**
5. **Gövdede "neden"i anlat**; "nasıl"ı kod zaten gösteriyor.
6. **Bir commit = bir mantıksal değişiklik.** "Butonun rengini değiştir ve veritabanı bağlantısını düzelt" iki ayrı commit olmalı.

## Conventional Commits

Birçok açık kaynak projede kullanılan, başlığa tür ön eki ekleyen kural:

| Ön ek | Ne zaman |
|---|---|
| `feat:` | Yeni özellik |
| `fix:` | Hata düzeltme |
| `docs:` | Sadece dokümantasyon |
| `refactor:` | Davranışı değiştirmeyen kod düzenlemesi |
| `style:` | Biçim (boşluk, girinti vb.) |
| `test:` | Test ekleme / düzeltme |
| `chore:` | Bakım işleri (bağımlılık, ayar dosyası) |

Örnek: `fix: boş e-posta ile giriş yapılabilmesini engelle`

## Örnekler

| ❌ Kötü | ✅ İyi |
|---|---|
| `düzeltme` | `Sepette ürün adedinin negatif girilmesini engelle` |
| `güncelleme` | `README'ye kurulum adımlarını ekle` |
| `son hali` | `Giriş formuna e-posta doğrulaması ekle` |

## Bağlantılar

- [[git commit]]
- [[git commit --amend]]
- [[git log]]
