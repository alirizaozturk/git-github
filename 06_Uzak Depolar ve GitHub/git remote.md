---
tags: [git, github, uzak-depo, claude-notu]
created: 2026-12-12
modul: "[[06_Uzak Depolar ve GitHub]]"
---

# git remote

## Ne İşe Yarar?

Yerel deponun hangi uzak depolarla (GitHub, GitLab...) konuştuğunu yönetir. Her uzak deponun bir **kısa adı** ve bir **URL'si** vardır. `origin`, `git clone` ile indirilen ya da ilk eklenen uzak deponun geleneksel adıdır.

## Komutlar

| Komut | Ne yapar |
|---|---|
| `git remote -v` | Bağlı uzak depoları ve URL'lerini listeler |
| `git remote add origin <url>` | `origin` adıyla yeni bir uzak depo ekler |
| `git remote set-url origin <yeni_url>` | Uzak deponun adresini değiştirir (ör. HTTPS'ten SSH'a geçerken) |
| `git remote rename <eski> <yeni>` | Uzak deponun kısa adını değiştirir |
| `git remote remove <isim>` | Uzak depo bağlantısını kaldırır |

## Yerel Projeyi GitHub'a Bağlama Akışı

1. GitHub'da **New repository** ile boş bir depo aç. Burada **Public** (herkes görebilir) ya da **Private** (sadece sen ve eklediğin kişiler) seçilir. Yerelde zaten commit'in varsa "Add a README" seçeneğini işaretleme; yoksa iki ayrı geçmiş oluşur ve ilk push reddedilir.
2. Yerelde:

```bash
git remote add origin https://github.com/kullanici/depo.git
git branch -M main
git push -u origin main
```

`git branch -M main` dalın adını `main` yapar; `-u` sonraki gönderimlerde sadece `git push` yazmanı sağlar → [[git push]]

## Denedim

<!-- Terminalde çalıştırdığın komutu ve çıktısını buraya yapıştır -->

## Dikkat / Tuzaklar

- `origin` özel bir kelime değil, sadece bir gelenek. Bir depoya birden fazla uzak depo eklenebilir (ör. fork'larda asıl depo için `upstream`).
- `remote origin already exists` hatası → zaten bir `origin` var; adresini `git remote set-url` ile değiştir.

## Bağlantılar

- [[git push]]
- [[git clone]]
- [[git fetch]]
- [[SSH Anahtarı Kurulumu]]
