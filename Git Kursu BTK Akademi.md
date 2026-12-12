---
tags: [git, github, kurs, moc]
created: 2026-10-18
kaynak: BTK Akademi — Git ve GitHub Eğitimi
---

# 🌿 Git & GitHub — Kurs MOC

Bu not kursun **giriş kapısı**. Her modülün kendi klasörü var; buraya sadece bağlantılar ve genel durum yazılır, içerik yazılmaz.

İlerleme takibi: [[Ders Listesi]] · Günlük plan: [[00_Kurs Takibi/Takvim|Takvim]] · Hızlı bakış: [[Git Komut Sözlüğü]] · Yeni not açarken: [[Not Şablonu]]

---

## 📁 Modüller

| # | Modül | Kapsam |
|---|---|---|
| 01 | [[01_Temeller]] | Sürüm kontrol nedir, Git vs GitHub, kurulum, `git config` |
| 02 | [[02_Temel İş Akışı]] | `init`, `status`, `add`, `commit`, `log` — 3 alan modeli |
| 03 | [[03_Geri Alma ve Geçmiş]] | `restore`, `reset`, `revert`, `checkout`, `diff`, `reflog` |
| 04 | [[04_Dallanma ve Birleştirme]] | `branch`, `switch`, `merge`, conflict çözümü, `rebase` |
| 05 | [[05_Stash, Tag ve .gitignore]] | `stash`, `tag`, `.gitignore`, dosya takibini bırakma |
| 06 | [[06_Uzak Depolar ve GitHub]] | `remote`, `clone`, `push`, `pull`, `fetch`, SSH anahtarı |
| 07 | [[07_Takım Çalışması]] | Fork, Pull Request, Issue, review, branching stratejileri |
| 08 | [[08_İleri Konular]] | `rebase -i`, `cherry-pick`, hooks, submodule, Actions, Pages |
| 09 | [[09_Kavramlar]] | Atomik kavram notları (HEAD, SHA, fast-forward, detached HEAD) |
| 10 | [[10_Komut Sözlüğü]] | Tek sayfalık komut referansı |
| 11 | [[11_Pratik]] | Kendi depolarında yaptığın alıştırmalar ve hata kayıtları |

---

## 🧭 Nasıl Not Alıyorum

1. **Ders notu → ilgili modül klasörüne.** Dosya adı konu adı olsun, ders numarası değil (`Merge Conflict Çözümü.md`, `Ders 14.md` değil).
2. **Tekrar eden kavram → `09_Kavramlar`.** Bir kavram ikinci kez farklı derste karşına çıktıysa, orada atomik not aç ve her iki ders notundan `[[...]]` ile bağla.
3. **Her komutu bir kez denemeden not kapanmaz.** Terminal çıktısını not içine kod bloğu olarak yapıştır — ezberden yazılan komut not değildir.
4. **Hata aldığın her durum `11_Pratik/Hata Günlüğü`'ne.** Git'te en çok hatalardan öğrenilir.
5. Görseller otomatik `attachments/` klasörüne düşer (vault ayarı).

---

## 🎯 Kurs Sonu Hedefleri

- [ ] Kurs videolarının tamamı bitti
- [ ] Kendi GitHub profilinde en az 1 depo: branch'li, PR'lı, anlamlı commit mesajlı
- [ ] Merge conflict'i korkmadan çözebiliyorum
- [ ] `reset` / `revert` / `restore` farkını bir başkasına anlatabiliyorum
- [ ] SSH ile push yapabiliyorum (HTTPS + token'a mahkûm değilim)
- [ ] `09_Kavramlar` altındaki notlar birbirine backlinkli
