---
tags: [git, geri-alma]
created: 2026-10-25
modul: "[[03_Geri Alma ve Geçmiş]]"
---

# git diff

- **git diff (difference)** : Çalışma dizinindeki, hazırlık alanındaki (staging area) veya farklı versiyonlar arasındaki kod değişikliklerini satır satır incelemek için kullanılır. Eklenen kodları artı (+/yeşil), silinen kodları eksi (-/kırmızı) ile gösterir.
    - git diff : Dosyalarda yaptığın ancak henüz hazırlık alanına almadığın (add yapılmamış) değişiklikleri gösterir.
    - git diff <commit_hash> : Şu anki çalışma dizinin (güncel kodların) ile belirtilen geçmiş commit arasındaki farkları gösterir.
    - git diff --staged : Hazırlık alanına alınmış (add yapılmış) ve commit edilmeyi bekleyen değişiklikleri gösterir.
    - git diff <branch_ismi_1> <branch_ismi_2> : İki farklı branch (dal) arasındaki kod farklılıklarını karşılaştırır.
    - git diff HEAD : Son commit'ten (HEAD) bu yana projede yapılan tüm değişiklikleri tek seferde gösterir. Hem git add ile hazırlık alanına alınmış hem de henüz alınmamış tüm kod farklılıklarını aynı anda incelemek için kullanılır.

## Bağlantılar

- [[git status]]
- [[git add]]
- [[Branch İşlemleri]]
