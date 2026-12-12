---
tags: [git, github, uzak-depo]
created: 2026-10-25
modul: "[[06_Uzak Depolar ve GitHub]]"
---

# git push

- **git push** : Kendi bilgisayarında (lokalde) kaydettiğin commit'leri, uzak sunuculardaki (remote) depoya göndermek (yüklemek) için kullanılır.
    - git push : Bulunduğun daldaki yeni commit'leri uzak sunucuya gönderir.
    - git push origin <branch_ismi> : Değişiklikleri uzak sunucudaki (genellikle varsayılan olarak origin adını alır) belirtilen dala gönderir.
    - git push -u origin <branch_ismi> : Yeni oluşturduğun bir dalı ilk defa uzak sunucuya gönderirken kullanılır. -u (upstream) parametresi, yerel dalını uzak sunucudaki dalla birbirine bağlar; böylece daha sonraki gönderimlerde sadece git push yazman yeterli olur.

## Bağlantılar

- [[git clone]]
- [[git pull]]
