---
tags: [git, dallanma]
created: 2026-10-25
modul: "[[04_Dallanma ve Birleştirme]]"
aliases: [Merge Conflict]
---

# Merge Conflict Çözümü

İki farklı dalda (branch) aynı dosyanın aynı satırında farklı değişiklikler yapıldığında birleştirme (merge) işleminin çakışarak durmasıdır.

- Çözmek için çakışan dosya editörde açılır; <<<<<<< HEAD, ======= ve >>>>>>> işaretleri ile istenmeyen kodlar silinip dosya kaydedilir.
- git add <dosya_ismi> ve ardından git commit yapılarak birleştirme işlemi manuel olarak tamamlanır.
- **git merge --abort** : Merge işlemi sırasında oluşan çakışmayı (conflict) iptal eder.
    - Projeyi merge işlemine başlamadan hemen önceki orijinal ve sorunsuz haline geri döndürmek için kullanılır.

## Bağlantılar

- [[git merge]]
- [[git pull]]
- [[git add]]
