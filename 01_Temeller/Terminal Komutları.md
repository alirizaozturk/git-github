---
tags: [git, temeller]
created: 2026-10-25
modul: "[[01_Temeller]]"
---

# Terminal Komutları

- **ls (list)** : İçerisinde bulunduğumuz klasörleri ve dosyaları gösterir.
- **pwd (print working directory)** : Bulunduğumuz klasör yolunu gösterir.
- **cd (change directory)** : Klasörler arasında gezinmemizi sağlar.
    - cd klasor_adi : Belirtilen klasöre girer.
    - cd .. : Bir üst klasöre döner.
    - cd ~ : Home dizinine döner.
- **mkdir (make directory)** : Klasör oluşturur.
    - mkdir klasor_adi && cd klasor_adi : Klasör oluşturup içine girer.
- **touch** : Dosya oluşturmak için kullanılır.
    - touch not.txt
    - touch not.md
- **rm (remove)** : Dosyaları silmek için kullanılır.
    - rm not.txt
    - rm -rf klasor_adi : Klasörleri de silebiliriz. (r: recursive, f: force)
- **clear** : Terminali temizler.
- **git** : Tek başına yazıldığında tüm git komutlarını terminale listeler.
- **git --version** : Hangi Git versiyonunu kullandığımızı gösterir.

## Bağlantılar

- [[git config]]
- [[git init]]
