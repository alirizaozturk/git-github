---
tags: [git, kavram, claude-notu]
created: 2026-12-12
modul: "[[09_Kavramlar]]"
---

# Fetch vs Pull

| | `git fetch` | `git pull` |
|---|---|---|
| Uzaktaki yenilikleri indirir mi | ✅ | ✅ |
| Kendi koduna birleştirir mi | ❌ | ✅ (otomatik) |
| Çalışma dizinini değiştirir mi | Hayır | Evet |
| Conflict riski | Yok | Var |
| Eşittir | — | `git fetch` + `git merge` |

## Nasıl Çalışır?

`git fetch`, uzak depodaki yenilikleri `origin/main` gibi **uzak izleme dallarına** indirir; senin `main` dalına dokunmaz. Böylece önce ne geldiğine bakıp sonra karar verebilirsin:

```bash
git fetch
git log main..origin/main --oneline   # uzakta olup bende olmayan commit'ler
git diff main origin/main             # kod farkı
git merge origin/main                 # uygunsa birleştir
```

`git pull` bu adımları tek seferde ve sormadan yapar.

## Ne Zaman Hangisi?

- Ekibin ne yaptığını kendi koduna dokunmadan incelemek → `fetch`
- Yalnız çalıştığın ya da ne geleceğini bildiğin dal → `pull`
- Geçmişi düz tutmak için → `git pull --rebase` (merge yerine rebase yapar → [[Merge vs Rebase]])

## Bağlantılar

- [[git fetch]] · [[git pull]] · [[git merge]] · [[Merge Conflict Çözümü]]
