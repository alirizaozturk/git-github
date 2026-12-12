---
tags: [git, referans, cheatsheet]
created: 2026-10-18
baglanti: "[[Git Kursu BTK Akademi]]"
---

# 📖 Git Komut Sözlüğü

Tek sayfalık hızlı referans. **Kurs ilerledikçe sen dolduracaksın** — aşağıdaki iskelet, hangi komutun nereye yazılacağını gösteriyor. Bir komutu buraya ancak ilgili modülde notunu yazdıktan sonra ekle; burası özet, öğrenme yeri değil.

---

## Kurulum ve Yapılandırma

| Komut | Ne yapar |
|---|---|
| `git config --global user.name "Ad"` | Commit'lerde görünecek isim |
| `git config --global user.email "mail"` | Commit'lerde görünecek e-posta |
| `git config --list` | Tüm ayarları listeler |

## Depo Başlatma

| Komut | Ne yapar |
|---|---|
| `git init` |  |
| `git clone <url>` |  |

## Günlük Döngü

| Komut | Ne yapar |
|---|---|
| `git status` |  |
| `git add <dosya>` |  |
| `git commit -m "mesaj"` |  |
| `git log --oneline --graph` |  |
| `git diff` |  |

## Geri Alma

| Komut | Ne yapar | Tehlike |
|---|---|---|
| `git restore <dosya>` |  |  |
| `git reset --soft/--mixed/--hard` |  | ⚠️ `--hard` veri siler |
| `git revert <commit>` |  |  |
| `git reflog` |  |  |

## Branch ve Merge

| Komut | Ne yapar |
|---|---|
| `git branch` |  |
| `git switch -c <dal>` |  |
| `git merge <dal>` |  |
| `git rebase <dal>` |  |

## Stash ve Tag

| Komut | Ne yapar |
|---|---|
| `git stash` |  |
| `git stash pop` |  |
| `git tag -a v1.0 -m "..."` |  |

## Uzak Depo

| Komut | Ne yapar |
|---|---|
| `git remote -v` |  |
| `git remote add origin <url>` |  |
| `git push -u origin main` |  |
| `git fetch` |  |
| `git pull` |  |

---

## ⚠️ Geri Dönüşü Olmayanlar

Bu komutları çalıştırmadan önce iki kez düşün — listeyi kursta öğrendikçe genişlet.

- `git reset --hard`
- `git push --force`
- `git clean -fd`
