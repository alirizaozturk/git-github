---
tags: [git, geri-alma]
created: 2026-10-25
modul: "[[03_Geri Alma ve Geçmiş]]"
---

# git reset

- **git reset** : Yapılan commit'leri iptal etmek ve projeyi geçmişteki bir commit'e (versiyona) geri sarmak için kullanılır. Üç farklı seviyesi vardır:
    - git reset --soft <commit_hash> : En yumuşak geri alma işlemidir. Commit geçmişini belirtilen versiyona geri sarar ama geri alınan commit'lerdeki değişiklikler staging area'da (add edilmiş halde) kalır; tekrar commit etmeye hazırdır.
    - git reset <commit_hash> : (Varsayılan, --mixed) Projenin commit geçmişini belirtilen hash koduna sahip eski bir versiyona geri sarar. Geri alınan commit'lerdeki kodları silmez, onları tekrar eklenmek (add) ve kaydedilmek (commit) üzere çalışma dizininde serbest bırakır.
    - git reset --hard <commit_hash> : En sert geri alma işlemidir. Geçmişteki belirtilen commit'e döner ve o tarihten sonra yazılmış tüm kodları ve değişiklikleri kalıcı olarak siler.

## Bağlantılar

- [[git revert]]
- [[git restore]]
- [[git log]]
