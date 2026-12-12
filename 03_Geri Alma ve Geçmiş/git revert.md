---
tags: [git, geri-alma]
created: 2026-10-25
modul: "[[03_Geri Alma ve Geçmiş]]"
---

# git revert

- **git revert** : Projenin geçmişini değiştirmeden ve silmeden, hatalı bir commit'i iptal etmek için kullanılır. Hatalı işlemleri tarihten kazımak yerine, o değişiklikleri tersine çeviren yeni bir commit oluşturur. (Özellikle ortak çalışılan projelerde geçmişi bozmadığı için en güvenli geri alma yöntemidir.)
    - git revert <commit_hash> : Belirtilen hash koduna sahip commit'te yapılan tüm değişiklikleri geri alır ve bu geri alma işlemini yepyeni bir commit olarak proje geçmişine ekler.

## Bağlantılar

- [[git reset]]
- [[git log]]
