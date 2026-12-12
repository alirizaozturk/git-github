---
tags: [git, kavram, claude-notu]
created: 2026-12-12
modul: "[[09_Kavramlar]]"
---

# Üç Alan Modeli

## Nedir?

Git'te bir değişiklik kalıcı olarak kaydedilene kadar üç alandan geçer. Git komutlarının çoğu bu alanlar arasında değişiklik taşır; bir komutun ne yaptığını anlamanın en kolay yolu **hangi alanı etkilediğini** bilmektir.

| Alan | Diğer adı | Ne tutar |
|---|---|---|
| **Working Directory** | Çalışma dizini | Diskteki dosyalar; editörde gördüğün hali |
| **Staging Area** | Hazırlık alanı, index | Bir sonraki commit'e girecek değişiklikler |
| **Repository** | Depo (`.git` klasörü) | Commit'lenmiş, kalıcı geçmiş |

## Akış

```mermaid
flowchart LR
    W["Working Directory"] -->|"git add"| S["Staging Area"]
    S -->|"git commit"| R[("Repository")]
    S -->|"git restore dosya"| W
    R -->|"git restore --staged dosya"| S
```

- `git restore <dosya>` → çalışma dizinindeki değişikliği atar (dosyayı staging'deki / son commit'teki haline döndürür).
- `git restore --staged <dosya>` → dosyayı staging'den çıkarır; değişiklik çalışma dizininde kalır.

## git status Çıktısında Alanlar

| `git status` başlığı | Hangi alan |
|---|---|
| `Changes to be committed` | Staging Area (add yapılmış) |
| `Changes not staged for commit` | Working Directory (değişmiş ama add yapılmamış) |
| `Untracked files` | Git'in hiç takip etmediği yeni dosyalar |

## Komutların Etkilediği Alanlar

| Komut | Neyi karşılaştırır / etkiler |
|---|---|
| `git diff` | Working Directory ↔ Staging |
| `git diff --staged` | Staging ↔ son commit |
| `git diff HEAD` | Working Directory ↔ son commit |
| `git reset --soft` | Sadece Repository (dal geri sarılır) |
| `git reset --mixed` | Repository + Staging |
| `git reset --hard` | Repository + Staging + Working Directory ⚠️ |

## Bağlantılar

- [[git add]] · [[git commit]] · [[git status]] · [[git diff]] · [[git restore]] · [[git reset]]
