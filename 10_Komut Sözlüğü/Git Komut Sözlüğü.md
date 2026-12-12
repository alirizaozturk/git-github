---
tags: [git, referans, cheatsheet]
created: 2026-10-18
baglanti: "[[Git Kursu BTK Akademi]]"
---

# 📖 Git Komut Sözlüğü

Tek sayfalık hızlı referans. Her satırdaki link, komutun ayrıntılı notuna gider. Bir komutu buraya ancak ilgili modülde notunu yazdıktan sonra ekle; burası özet, öğrenme yeri değil.

---

## Kurulum ve Yapılandırma

| Komut | Ne yapar |
|---|---|
| `git config --global user.name "Ad"` | Commit'lerde görünecek isim → [[git config]] |
| `git config --global user.email "mail"` | Commit'lerde görünecek e-posta |
| `git config --global init.defaultBranch main` | Yeni depolarda ilk dalın adını `main` yapar → [[Git Kurulumu]] |
| `git config --list` | Tüm ayarları listeler |

## Depo Başlatma

| Komut | Ne yapar |
|---|---|
| `git init` | Bulunduğun klasörde yeni bir depo başlatır (`.git` klasörü) → [[git init]] |
| `git clone <url>` | Uzak depoyu tüm geçmişiyle bilgisayarına kopyalar → [[git clone]] |

## Günlük Döngü

| Komut | Ne yapar |
|---|---|
| `git status` | Hangi dosyaların değiştiğini / staging'de olduğunu gösterir → [[git status]] |
| `git add <dosya>` | Değişikliği staging area'ya ekler (`.` → tümü) → [[git add]] |
| `git commit -m "mesaj"` | Staging'deki değişiklikleri kalıcı olarak kaydeder → [[git commit]] |
| `git commit --amend` | Son commit'in mesajını / içeriğini düzeltir → [[git commit --amend]] |
| `git log --oneline --graph` | Geçmişi tek satır ve dal grafiğiyle listeler → [[git log]] |
| `git diff` | Henüz add yapılmamış değişiklikleri satır satır gösterir → [[git diff]] |
| `git diff --staged` | Staging'deki (commit'e girecek) değişiklikleri gösterir |

## Geri Alma

| Komut | Ne yapar | Tehlike |
|---|---|---|
| `git restore <dosya>` | Dosyadaki commit'lenmemiş değişiklikleri iptal eder → [[git restore]] | ⚠️ Değişiklikler kalıcı silinir |
| `git restore --staged <dosya>` | Dosyayı staging'den çıkarır, değişiklik kalır | Güvenli |
| `git reset --soft/--mixed/--hard` | Dalı geçmişteki bir commit'e geri sarar → [[git reset]] | ⚠️ `--hard` veri siler |
| `git revert <commit>` | Commit'i tersine çeviren yeni bir commit ekler → [[git revert]] | Güvenli, geçmişi bozmaz |
| `git reflog` | HEAD'in tüm hareketlerini listeler, kaybolan commit'leri bulur → [[git reflog]] | Güvenli |

## Branch ve Merge

| Komut | Ne yapar |
|---|---|
| `git branch` | Branch'leri listeler (isim verilirse yeni branch açar) → [[Branch İşlemleri]] |
| `git switch <dal>` | Başka bir branch'e geçer |
| `git switch -c <dal>` | Yeni branch açar ve ona geçer → [[Branch Yönetimi]] |
| `git branch -d <dal>` | Birleştirilmiş branch'i siler (`-D` zorla siler) |
| `git merge <dal>` | Belirtilen dalı bulunduğun dala birleştirir → [[git merge]] |
| `git merge --abort` | Çakışan merge'i iptal eder, öncesine döner → [[Merge Conflict Çözümü]] |
| `git rebase <dal>` | Commit'lerini belirtilen dalın ucuna yeniden yazar → [[git rebase]] |

## Stash, Tag ve .gitignore

| Komut | Ne yapar |
|---|---|
| `git stash` | Commit'lenmemiş değişiklikleri geçici olarak rafa kaldırır → [[git stash]] |
| `git stash pop` | Son stash'i geri getirir ve listeden siler |
| `git tag -a v1.0 -m "..."` | Son commit'e açıklamalı sürüm etiketi ekler → [[git tag]] |
| `git rm --cached <dosya>` | Dosyayı diskten silmeden Git'in takibinden çıkarır → [[git rm --cached]] |

## Uzak Depo

| Komut | Ne yapar |
|---|---|
| `git remote -v` | Bağlı uzak depoları listeler → [[git remote]] |
| `git remote add origin <url>` | `origin` adıyla uzak depo ekler |
| `git push -u origin main` | Dalı ilk kez gönderir ve uzak dala bağlar → [[git push]] |
| `git fetch` | Uzaktaki yenilikleri indirir, **birleştirmez** → [[git fetch]] |
| `git pull` | İndirir **ve** birleştirir (fetch + merge) → [[git pull]] |

---

## ⚠️ Geri Dönüşü Olmayanlar

Bu komutları çalıştırmadan önce iki kez düşün — listeyi kursta öğrendikçe genişlet.

- `git reset --hard` — commit'lenmemiş değişiklikleri kalıcı siler
- `git restore <dosya>` — dosyadaki commit'lenmemiş değişiklikler geri gelmez
- `git push --force` — uzak depodaki geçmişi seninkiyle ezer; başkalarının commit'leri kaybolabilir
- `git clean -fd` — takip edilmeyen (untracked) dosya ve klasörleri kalıcı siler
- `git branch -D <dal>` — birleştirilmemiş commit'ler ancak [[git reflog]] ile kurtarılabilir
