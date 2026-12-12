---
tags: [git, kavram]
created: 2026-10-25
modul: "[[09_Kavramlar]]"
aliases: [Fast Forward]
---

# Fast-Forward Merge

Diyelim ki main dalındasın ve yeni bir özellik geliştirmek için yeni-ozellik adında bir dal açtın. Sen bu yeni dalda çalışıp yeni commit'ler atarken, main dalında hiçbir yeni değişiklik yapılmadıysa (yani ana dal bıraktığın gibi duruyorsa), Git bu iki dalı birleştirirken fazladan bir "Merge Commit" (birleştirme kaydı) oluşturmaya gerek duymaz. Bunun yerine, main dalının işaretçisini alır ve doğrudan senin yeni dalının en son commit'ine doğru hızlıca ileri sarar. Sonuç olarak proje geçmişin dallanıp budaklanmadan, dümdüz bir çizgi (lineer) halinde kalır.

## Bağlantılar

- [[git merge]]
- [[git rebase]]
