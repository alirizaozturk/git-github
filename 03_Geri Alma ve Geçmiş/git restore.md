---
tags: [git, geri-alma]
created: 2026-10-25
modul: "[[03_Geri Alma ve Geçmiş]]"
---

# git restore

- **git restore** : Çalışma dizininde veya hazırlık alanında (staging area) yapılan değişiklikleri geri almak / iptal etmek için kullanılır.
    - git restore <dosya_ismi> : Dosyada yapılan tüm değişiklikleri iptal ederek, dosyayı en son commit edildiği haline geri döndürür. (Dosyada yaptığın son değişiklikler kalıcı olarak silinir.)
    - git restore --staged <dosya_ismi> : Yanlışlıkla git add ile hazırlık alanına alınan bir dosyayı oradan çıkarır (unstage). Dosyadaki değişiklikler silinmez, sadece commit edilecekler listesinden çıkarılmış olur.

## Bağlantılar

- [[git checkout]]
- [[git add]]
- [[git reset]]
