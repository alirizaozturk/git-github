---
tags: [git, geri-alma]
created: 2026-10-25
modul: "[[03_Geri Alma ve Geçmiş]]"
---

# git checkout

- **git checkout** : Projenin geçmişteki belirli bir noktasına (commit'ine) dönmek için kullanılır.
    - git checkout <commit_hash> : Projeyi geçmişteki belirli bir commit'in durumuna döndürür. Eski kodları incelemek veya o noktadan yeni bir dal başlatmak için kullanılır.
    - git checkout -- <dosya_ismi> : Belirtilen dosyadaki henüz commit edilmemiş tüm değişiklikleri silerek dosyayı orijinal haline geri döndürür. (Bugünlerde bunun yerine git restore <dosya_ismi> kullanılıyor.)

## Bağlantılar

- [[git restore]]
- [[git reset]]
- [[Branch İşlemleri]]
