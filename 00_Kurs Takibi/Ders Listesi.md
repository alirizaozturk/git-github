---
tags: [git, kurs, ilerleyis]
created: 2026-10-18
baglanti: "[[Git Kursu BTK Akademi]]"
---

# ✅ Ders Listesi — İlerleme Takibi

Kursun resmi ders başlıklarıyla birebir aynı olması şart değil; aşağıdaki liste **tipik Git & GitHub müfredatına** göre kuruldu. Videoları açtıkça başlıkları kendi kursunun ders adlarıyla düzelt, eksik konuyu ekle, olmayanı sil.

Kural: bir ders ancak **notu yazıldıysa ve komutları terminalde denendiyse** işaretlenir.

---

## 01 — Temeller

- [ ] Sürüm kontrol sistemi nedir, neden gerekli
- [ ] Git nedir / GitHub nedir — farkı → [[Git vs GitHub]]
- [ ] Git kurulumu (Windows / Linux / macOS)
- [ ] İlk yapılandırma: `git config --global user.name` / `user.email`
- [ ] Terminal ve temel dizin komutları

## 02 — Temel İş Akışı

- [ ] `git init` — depo başlatma
- [ ] Çalışma alanı / Staging Area / Repository üçlüsü → [[Üç Alan Modeli]]
- [ ] `git status`
- [ ] `git add` (dosya, `.`, `-A`)
- [ ] `git commit` ve commit mesajı yazma kuralları
- [ ] `git log` ve varyantları (`--oneline`, `--graph`)

## 03 — Geri Alma ve Geçmiş

- [ ] `git diff` — değişiklikleri görme
- [ ] `git restore` / `git checkout -- <dosya>`
- [ ] `git reset` (`--soft`, `--mixed`, `--hard`) → [[Reset vs Revert]]
- [ ] `git revert`
- [ ] `git reflog` — "her şeyi mahvettim" kurtarma hattı

## 04 — Dallanma ve Birleştirme

- [ ] Branch mantığı → [[Branch Nedir]]
- [ ] `git branch`, `git switch` / `git checkout -b`
- [ ] `git merge` — fast-forward vs 3-way → [[Fast-Forward Merge]]
- [ ] Merge conflict çözümü → [[Merge Conflict Çözümü]]
- [ ] Branch silme, yeniden adlandırma

## 05 — Stash, Tag ve .gitignore

- [ ] `.gitignore` yazımı ve kalıpları
- [ ] Takip edilen dosyayı takipten çıkarma (`git rm --cached`)
- [ ] `git stash` ailesi
- [ ] `git tag` — sürüm etiketleme

## 06 — Uzak Depolar ve GitHub

- [ ] GitHub hesabı ve depo oluşturma
- [ ] `git remote add origin`
- [ ] `git push` / `-u` ne yapar
- [ ] `git clone`
- [ ] `git fetch` vs `git pull` → [[Fetch vs Pull]]
- [ ] SSH anahtarı oluşturma ve GitHub'a ekleme
- [ ] README ve Markdown temelleri

## 07 — Takım Çalışması

- [ ] Fork mantığı
- [ ] Pull Request açma ve inceleme
- [ ] Issue, label, milestone
- [ ] Collaborator ekleme / erişim yetkileri
- [ ] Branching stratejileri (Git Flow, trunk-based)

## 08 — İleri Konular

- [ ] `git rebase` ve `rebase -i` → [[Merge vs Rebase]]
- [ ] `git cherry-pick`
- [ ] Git hooks
- [ ] Submodule
- [ ] GitHub Pages
- [ ] GitHub Actions'a giriş

---

## 📌 Notlar

- Kaçırılan gün sorun değil; **sıra** korunduğu sürece takvim kendini toparlar.
- Bir konuyu anlamadan sonrakine geçme — Git'te konular üst üste biner, 04 çökerse 07 hiç tutmaz.
