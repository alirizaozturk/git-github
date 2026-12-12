---
tags: [git, kavram, claude-notu]
created: 2026-12-12
modul: "[[09_Kavramlar]]"
---

# Branch Nedir?

## Nedir?

Branch (dal), ana koda dokunmadan **paralel bir çalışma hattı** açmaktır. Yeni bir özellik ya da deneme için dal açılır; iş bitince ana dala birleştirilir ([[git merge]]), işe yaramazsa dal silinir ve ana kod hiç etkilenmemiş olur.

## Nasıl Çalışır?

Git'te branch kodun bir kopyası **değildir**; sadece bir commit'i gösteren **hareketli bir işaretçidir** (içinde yalnızca bir commit hash'i tutar). Bu yüzden branch açmak anlıktır ve yer kaplamaz.

```
A---B---C   main
         \
          D---E   yeni-ozellik  ← HEAD
```

- Yeni commit attığında **bulunduğun dal** yeni commit'e kayar; diğer dallar yerinde kalır.
- Hangi dalda olduğunu [[HEAD]] belirler.

## Neden Kullanılır?

- `main` her zaman çalışan, sağlam kodu tutar.
- Her özellik / hata düzeltmesi kendi dalında geliştirilir; yarım iş ana kodu bozmaz.
- Takımda herkes kendi dalında çalışır, iş bitince Pull Request ile birleştirilir → [[07_Takım Çalışması]]

## Bağlantılar

- [[Branch İşlemleri]] · [[Branch Yönetimi]] · [[HEAD]] · [[git merge]] · [[Merge vs Rebase]]
