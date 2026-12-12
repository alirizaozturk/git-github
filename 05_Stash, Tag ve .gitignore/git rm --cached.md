---
tags: [git, gitignore, claude-notu]
created: 2026-12-12
modul: "[[05_Stash, Tag ve .gitignore]]"
---

# git rm --cached — Takip Edilen Dosyayı Takipten Çıkarma

## Ne İşe Yarar?

`.gitignore` **sadece henüz takip edilmeyen** dosyalar için çalışır. Bir dosya bir kez commit'lendiyse, sonradan `.gitignore`'a eklemek onu takipten çıkarmaz. `git rm --cached` dosyayı diskten silmeden Git'in takibinden çıkarır.

Tipik durum: `.env`, `node_modules/` ya da IDE ayar klasörü yanlışlıkla commit'lendi.

## Nasıl Çalışır?

- `git rm <dosya>` → dosyayı hem diskten hem Git'ten siler.
- `git rm --cached <dosya>` → dosyayı **sadece Git'ten** (staging area'dan) çıkarır, dosya diskte kalır. Sonraki commit'te dosya depodan silinmiş olarak kaydedilir.

## Komutlar

```bash
# 1. Dosyayı .gitignore'a ekle
echo ".env" >> .gitignore

# 2. Takipten çıkar (dosya bilgisayarında kalır)
git rm --cached .env

# Klasör için -r gerekir
git rm -r --cached node_modules/

# 3. Commit'le
git commit -m "chore: .env dosyasını takipten çıkar"
```

| Komut | Ne yapar |
|---|---|
| `git rm <dosya>` | Dosyayı diskten ve Git'ten siler |
| `git rm --cached <dosya>` | Dosyayı sadece Git'ten çıkarır, diskte kalır |
| `git rm -r --cached <klasör>` | Klasör için aynısı |
| `git mv <eski> <yeni>` | Dosyayı taşır / yeniden adlandırır ve Git'e de bildirir |

## Denedim

<!-- Terminalde çalıştırdığın komutu ve çıktısını buraya yapıştır -->

## Dikkat / Tuzaklar

- **Şifre / API anahtarı gibi gizli bilgiler için yeterli değildir.** Dosya eski commit'lerde hâlâ durur; push'landıysa herkes geçmişten görebilir. Böyle bir durumda önce anahtarı **iptal edip yenile**.
- Takipten çıkarılan dosya, depoyu `pull` eden diğer kişilerin bilgisayarından **silinir** (onlara "dosya silindi" değişikliği olarak gider).

## Bağlantılar

- [[gitignore|.gitignore]]
- [[git status]]
