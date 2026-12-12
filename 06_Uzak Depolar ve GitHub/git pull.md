---
tags: [git, github, uzak-depo]
created: 2026-10-25
modul: "[[06_Uzak Depolar ve GitHub]]"
---

# git pull

- **git pull** : Uzak sunucudaki (remote) güncel değişiklikleri bilgisayarına indirir ve bulunduğun aktif dalla otomatik olarak birleştirir. Arka planda sırasıyla git fetch ve git merge komutlarını peş peşe çalıştırır.
    - git pull : Varsayılan uzak sunucudaki güncellemeleri çeker ve mevcut dalına entegre eder.
    - git pull origin <branch_ismi> : Uzak sunucudaki (origin) sadece belirtilen daldaki güncellemeleri çeker ve birleştirir.
    - **Dikkat:** Kodları otomatik birleştirmeye çalıştığı için, senin yerelde yaptığın değişikliklerle sunucudakiler aynı satırda çakışırsa "Merge Conflict" yaşanabilir.

## Bağlantılar

- [[git fetch]]
- [[git merge]]
- [[Merge Conflict Çözümü]]
- [[git push]]
