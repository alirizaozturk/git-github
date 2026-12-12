---
tags: [git, takvim, calisma-programi]
created: 2026-10-18
baglanti: "[[Git Kursu BTK Akademi]]"
---

# 🗓️ Git Kursu — Çalışma Takvimi

**Başlangıç:** 18 Ekim 2026

> ⚠️ Bu takvim bir **iskelet**. ML programın (`Makine Öğrenmesi/00_ilerleyiş Şablonu/Takvim.md`) zaten haftanın büyük kısmını tutuyor — Git'i onun üstüne ekleme, araya sıkıştır. Gerçek ders sayısını kurs sayfasından görünce süreleri düzelt.

## Önerilen tempo

Git kursu ML'e göre kısa ve komut ağırlıklı. Günde 45-60 dk, haftada 3-4 gün yeter.

| Hafta | Modül | Hedef |
|---|---|---|
| 1 | 01 + 02 | Kurulum, config, `add`/`commit`/`log` döngüsü oturdu |
| 2 | 03 | `reset`/`revert`/`restore` farkı net |
| 3 | 04 | Branch + merge + conflict çözümü elle yapıldı |
| 4 | 05 + 06 | GitHub'a ilk push, SSH kuruldu |
| 5 | 07 | İlk PR açıldı |
| 6 | 08 + toparlama | Rebase, Actions'a bakış + komut sözlüğü tamamlandı |

## Haftalık plan

### Hafta 1 — 20-26 Ekim

- [ ] **G1:** Sürüm kontrol nedir + Git/GitHub farkı + kurulum + `git config`
- [ ] **G2:** `git init`, üç alan modeli, `git status`, `git add`
- [ ] **G3:** `git commit`, commit mesajı kuralları, `git log`
- [ ] **G4 (pratik):** `deneme-repo` — 5 commit'lik tur → **Modül 02 tamam ✅**

### Hafta 2 — 27 Ekim - 2 Kasım

> 29 Ekim resmi tatil — o güne denk gelen oturumu kaydır.

- [ ] **G5:** `git diff` + `git restore`
- [ ] **G6:** `git reset` üç modu
- [ ] **G7:** `git revert` + `reflog` → [[Reset vs Revert]] notu açılır
- [ ] **G8 (pratik):** Bilerek bozup geri alma turu → **Modül 03 tamam ✅**

### Hafta 3 — 3-9 Kasım

- [ ] **G9:** Branch mantığı + `branch`/`switch`
- [ ] **G10:** `merge`, fast-forward vs 3-way
- [ ] **G11:** Merge conflict çözümü (elle conflict yaratarak)
- [ ] **G12 (pratik):** İki branch'li conflict turu → **Modül 04 tamam ✅**

### Hafta 4 — 10-16 Kasım

- [ ] **G13:** `.gitignore` + `rm --cached`
- [ ] **G14:** `stash` + `tag` → **Modül 05 tamam ✅**
- [ ] **G15:** GitHub deposu, `remote add`, `push`, `clone`
- [ ] **G16:** `fetch` vs `pull` + SSH anahtarı → **Modül 06 tamam ✅**

### Hafta 5 — 17-23 Kasım

- [ ] **G17:** Fork + Pull Request
- [ ] **G18:** Issue, review, collaborator
- [ ] **G19:** Branching stratejileri
- [ ] **G20 (pratik):** Kendi deponda branch → PR → merge → **Modül 07 tamam ✅**

### Hafta 6 — 24-30 Kasım

- [ ] **G21:** `rebase` + `rebase -i`
- [ ] **G22:** `cherry-pick`, hooks, submodule (kurs kapsıyorsa)
- [ ] **G23:** GitHub Pages / Actions girişi → **Modül 08 tamam ✅**
- [ ] **G24:** Toparlama — [[Git Komut Sözlüğü]] doldur, [[09_Kavramlar]] backlink'lerini kapat → **🏁 KURS TAMAM**

---

## 📌 Kurallar

- **Komut denenmeden ders kapanmaz.** Video izlemek Git öğretmiyor.
- Kaçırılan gün takvimi kaydırır, iptal etmez.
- ML programıyla çakışırsa **ML öncelikli** — Git kursu beklemeye dayanır.
