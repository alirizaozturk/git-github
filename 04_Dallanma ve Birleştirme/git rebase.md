---
tags: [git, dallanma]
created: 2026-10-25
modul: "[[04_Dallanma ve Birleştirme]]"
---

# git rebase

- **git rebase** : Bir dalı başka bir dalın en güncel hali üzerine taşımak ve proje geçmişini düz bir çizgi halinde tutmak için kullanılır. git merge işlemine bir alternatiftir ancak ondan farklı olarak proje geçmişini yeniden yazar.
    - git rebase <branch_ismi> : Bulunduğun daldaki kendi commit'lerini alır ve belirtilen dalın (örneğin main dalının) en uç noktasına tek tek yeniden ekler. Bu sayede karmaşık birleştirme düğümleri (Merge Commit) oluşmaz ve tertemiz bir tarihçe elde edilir.

## Bağlantılar

- [[git merge]]
- [[Fast-Forward Merge]]
