---
tags: [git, kavram, claude-notu]
created: 2026-12-12
modul: "[[09_Kavramlar]]"
aliases: [Commit Hash, Hash]
---

# Commit SHA (Hash)

## Nedir?

Her commit'in **benzersiz kimliğidir**: 40 karakterlik onaltılık (hex) bir dize.

```
9f8e7d6c5b4a39281706f5e4d3c2b1a098765432
```

Git bu değeri commit'in içeriğinden **SHA-1** algoritmasıyla hesaplar: dosyaların anlık görüntüsü, yazar, tarih, mesaj ve **bir önceki commit'in hash'i**.

## Neden Önemli?

- **Değiştirilemezlik:** İçerikteki tek bir harf değişirse hash tamamen değişir. Her commit bir öncekinin hash'ini içerdiği için, geçmişteki bir commit değiştirilirse ondan sonraki tüm hash'ler de değişir. `--amend`, `rebase` ve `reset`'in "geçmişi yeniden yazması" bu demektir.
- **Adresleme:** `git checkout`, `git reset`, `git revert`, `git diff` gibi komutlara hangi commit'i kastettiğini hash ile söylersin.

## Kısa Hash

Tamamını yazmaya gerek yoktur; depoda tek bir commit'e karşılık geldiği sürece ilk birkaç karakter (genelde 7) yeterlidir. `git log --oneline` zaten kısa hash'i gösterir:

```
9f8e7d6 Giriş formuna doğrulama ekle
```

`git revert 9f8e7d6` ile `git revert 9f8e7d6c5b4a...` aynı şeydir.

## Bağlantılar

- [[git log]] · [[HEAD]] · [[git commit --amend]] · [[git tag]]
