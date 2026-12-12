---
tags: [git, stash]
created: 2026-10-25
modul: "[[05_Stash, Tag ve .gitignore]]"
---

# git stash

- **git stash** : Henüz commit edilmemiş değişiklikleri geçici bir hafızaya (zulaya) alarak çalışma dizinini temizler. Başka bir branch'e acil geçiş yapmak gerektiğinde kodu kaybetmemek için çok kullanışlıdır.
    - git stash : Değişiklikleri geçici olarak kaydeder ve bulunduğun branch'i son commit edilen temiz haline geri döndürür.
    - git stash pop : Hafızadaki en son kaydedilen değişiklikleri çalışma alanına geri getirir ve bunu stash listesinden siler.
    - git stash list : Hafızaya alınmış tüm stash kayıtlarını listeler.
    - git stash apply : Hafızadaki değişiklikleri geri getirir ancak stash listesinden silmez (aynı değişiklikleri başka branch'lerde de uygulamak için). Çok detay!
    - git stash drop : Listeden en son stash kaydını (veya belirtilen kaydı) kalıcı olarak siler.
    - git stash clear : Tüm stash hafızasını tamamen temizler.

## Bağlantılar

- [[Branch İşlemleri]]
