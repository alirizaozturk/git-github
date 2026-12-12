---
tags: [git, temeller, claude-notu]
created: 2026-12-12
modul: "[[01_Temeller]]"
---

# Sürüm Kontrol Sistemi Nedir?

## Ne İşe Yarar?

Sürüm kontrol sistemi (Version Control System, VCS), dosyalarda yapılan her değişikliği **kim, ne zaman, neden** yaptı bilgisiyle birlikte kaydeden sistemdir. Bu sayede:

- Projenin istediğin eski haline dönebilirsin.
- İki sürüm arasındaki farkı satır satır görebilirsin.
- Aynı proje üzerinde birden fazla kişi, birbirinin işini ezmeden çalışabilir.

## Git Öncesi Dünya

Sürüm kontrolü olmadan proje geçmişi genelde şöyle tutulur:

```
proje/
proje_yedek/
proje_son/
proje_son_SON_v3/
proje_son_SON_v3_bu_kesin_son/
```

Bu yöntemin sorunları:

- Hangi klasörde neyin değiştiği bilinmez.
- İki kişi aynı dosyayı değiştirince biri diğerinin işini ezer.
- Her yedek projenin tam kopyası olduğu için disk dolar.
- Değişikliğin **neden** yapıldığı hiçbir yerde yazmaz.

## Türleri

| Tür | Nasıl çalışır | Örnek |
|---|---|---|
| Yerel | Geçmiş sadece kendi bilgisayarında tutulur | RCS |
| Merkezi (CVCS) | Geçmiş tek bir sunucuda durur, herkes ona bağlanır. Sunucu çökerse kimse commit atamaz | SVN, CVS |
| Dağıtık (DVCS) | Her geliştiricinin bilgisayarında projenin **tüm geçmişiyle** birlikte tam bir kopyası vardır. İnternet olmadan da commit atılabilir | **Git**, Mercurial |

Git dağıtık bir sistemdir: `git clone` ile indirdiğin her depo, sunucudakiyle aynı geçmişe sahip tam bir kopyadır.

## Bağlantılar

- [[Git vs GitHub]]
- [[Git Kurulumu]]
- [[Üç Alan Modeli]]
