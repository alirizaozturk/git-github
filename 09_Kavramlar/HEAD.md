---
tags: [git, kavram, claude-notu]
created: 2026-12-12
modul: "[[09_Kavramlar]]"
aliases: [Detached HEAD]
---

# HEAD

## Nedir?

HEAD, Git'in "**şu an neredeyim?**" sorusunun cevabıdır. Normalde bulunduğun **branch'i** gösterir; branch de o dalın son commit'ini gösterir:

```
HEAD → main → C (son commit)
```

Yeni commit attığında branch bir ileri kayar, HEAD de onunla birlikte gelir. `git switch` ile dal değiştirdiğinde HEAD'in gösterdiği dal değişir.

## Göreli Referanslar

| Yazım | Anlamı |
|---|---|
| `HEAD` | Şu anki commit |
| `HEAD~1` (veya `HEAD~`) | Bir önceki commit |
| `HEAD~3` | Üç önceki commit |
| `HEAD^` | Bir önceki commit (merge commit'lerde ilk ebeveyn) |

Örnek: `git reset --soft HEAD~1` → son commit'i geri al, değişiklikler staging'de kalsın.

## Detached HEAD

`git checkout <commit_hash>` ile eski bir commit'e gidildiğinde HEAD bir branch'i değil **doğrudan bir commit'i** gösterir. Buna *detached HEAD* (kopuk HEAD) denir.

- Bu durumda kodu inceleyebilir, hatta commit atabilirsin; ama bu commit'ler hiçbir branch'e ait değildir. Başka bir dala geçince sahipsiz kalırlar; bir süre [[git reflog]] ile bulunabilirler, sonra Git onları temizler.
- Kalıcı yapmak istersen orada yeni bir branch aç: `git switch -c yeni-dal`
- Hiçbir şey yapmadan geri dönmek için: `git switch main`

## Bağlantılar

- [[Branch Nedir]] · [[git checkout]] · [[git reset]] · [[git reflog]] · [[Commit SHA]]
