---
tags: [git, kavram, claude-notu]
created: 2026-12-12
modul: "[[09_Kavramlar]]"
---

# Merge vs Rebase

İkisi de bir daldaki değişiklikleri başka bir dala aktarır; farkları **geçmişin nasıl göründüğüdür**.

Başlangıç: main'den `ozellik` dalı açıldı, sonra iki dalda da commit atıldı.

```
      D---E   ozellik
     /
A---B---C     main
```

**Merge** (`main` üzerindeyken `git merge ozellik`):

```
      D---E
     /     \
A---B---C---M   main   (M = merge commit)
```

**Rebase** (`ozellik` üzerindeyken `git rebase main`):

```
A---B---C---D'---E'   ozellik
```

D ve E, C'nin üzerine **yeniden** yazılır (yeni hash'lerle D', E'). Ardından main'de `git merge ozellik` yapılırsa [[Fast-Forward Merge]] olur ve geçmiş dümdüz kalır.

| | Merge | Rebase |
|---|---|---|
| Geçmiş | Olduğu gibi korunur, dallanma görünür | Düz bir çizgi, sanki her şey sırayla yapılmış |
| Yeni commit | Merge commit oluşur (fast-forward değilse) | Oluşmaz, ama taşınan commit'lerin hash'i değişir |
| Geçmişi yeniden yazar mı | Hayır | **Evet** |
| Conflict | Bir kez, merge sırasında çözülür | Taşınan her commit için ayrı ayrı çıkabilir |
| Güvenlik | Paylaşılan dallarda güvenli | Sadece kendi (push'lanmamış) dalında güvenli |

## Altın Kural

**Başkalarının da kullandığı (push'lanmış) bir dalı rebase etme.** Hash'ler değiştiği için onların geçmişiyle seninki ayrışır.

## Ne Zaman Hangisi?

- Kendi özellik dalını main'deki güncel değişikliklerle güncellemek → `rebase`
- Bitmiş özellik dalını main'e almak → `merge`
- Emin değilsen → `merge` (geri dönüşü daha kolay)

## Bağlantılar

- [[git merge]] · [[git rebase]] · [[Fast-Forward Merge]] · [[Merge Conflict Çözümü]] · [[Commit SHA]]
