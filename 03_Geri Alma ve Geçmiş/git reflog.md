---
tags: [git, geri-alma, claude-notu]
created: 2026-12-12
modul: "[[03_Geri Alma ve Geçmiş]]"
---

# git reflog

## Ne İşe Yarar?

"Her şeyi mahvettim" anlarının kurtarma hattı. `git reset --hard` ile kaybolan commit'leri, silinen bir branch'i ya da yanlış giden bir rebase'i geri getirmeyi sağlar.

## Nasıl Çalışır?

Git, [[HEAD]]'in gittiği her yeri (commit, checkout, reset, merge, rebase...) **sadece senin bilgisayarında** tutulan bir günlüğe yazar. `git log` sadece şu anki daldan ulaşılabilen commit'leri gösterir; `reset --hard` ile "silinen" bir commit artık `git log`'da görünmez ama aslında hâlâ `.git` içinde durur ve hash'i reflog'da yazar.

```
$ git reflog
1a2b3c4 HEAD@{0}: reset: moving to HEAD~2
9f8e7d6 HEAD@{1}: commit: Giriş formuna doğrulama ekle
4c5d6e7 HEAD@{2}: commit: Giriş sayfasını oluştur
1a2b3c4 HEAD@{3}: commit (initial): Projeyi başlat
```

Burada `reset --hard HEAD~2` ile son iki commit kaybedilmiş. Geri getirmek için:

```bash
git reset --hard 9f8e7d6      # veya: git reset --hard HEAD@{1}
```

## Komutlar

| Komut | Ne yapar |
|---|---|
| `git reflog` | HEAD'in hareket geçmişini listeler |
| `git reset --hard HEAD@{n}` | Projeyi reflog'daki n. adımdaki haline döndürür |
| `git branch <isim> <hash>` | Silinen bir branch'i, reflog'da bulunan son commit'inden yeniden oluşturur |

## Denedim

<!-- Terminalde çalıştırdığın komutu ve çıktısını buraya yapıştır -->

## Dikkat / Tuzaklar

- Reflog **yereldir**: GitHub'a push edilmez, `git clone` ile gelmez.
- Kayıtlar sonsuza kadar durmaz; varsayılan olarak ulaşılamayan commit'lerin kaydı ~30 gün, diğerleri ~90 gün sonra temizlenir.
- **Hiç commit edilmemiş** değişiklikleri kurtaramaz. `git restore` ya da `reset --hard` ile silinen commit'lenmemiş kodlar reflog'da yoktur.

## Bağlantılar

- [[git reset]]
- [[HEAD]]
- [[Reset vs Revert]]
- [[Branch Yönetimi]]
