---
tags: [git, tag, claude-notu]
created: 2026-12-12
modul: "[[05_Stash, Tag ve .gitignore]]"
---

# git tag

## Ne İşe Yarar?

Geçmişteki belirli bir commit'e **kalıcı ve okunabilir bir isim** verir. Genelde sürüm yayınlamak için kullanılır: `v1.0.0`, `v2.1.3`.

Branch'ten farkı: branch yeni commit'lerle ilerler, tag hep aynı commit'i gösterir.

## Türleri

| Tür | Komut | Ne saklar |
|---|---|---|
| Lightweight (hafif) | `git tag v1.0` | Sadece commit'e işaret eden bir isim |
| Annotated (açıklamalı) | `git tag -a v1.0 -m "İlk sürüm"` | İsim + etiketleyen kişi + tarih + mesaj. **Sürümler için önerilen budur** |

## Komutlar

| Komut | Ne yapar |
|---|---|
| `git tag` | Tüm tag'leri listeler |
| `git tag -l "v1.*"` | Kalıba uyan tag'leri listeler |
| `git tag -a v1.0 -m "mesaj"` | Son commit'e annotated tag ekler |
| `git tag -a v0.9 <commit_hash> -m "mesaj"` | Eski bir commit'e tag ekler |
| `git show v1.0` | Tag'in bilgilerini ve işaret ettiği commit'i gösterir |
| `git push origin v1.0` | Tag'i GitHub'a gönderir |
| `git push origin --tags` | Tüm tag'leri gönderir |
| `git tag -d v1.0` | Yerel tag'i siler |
| `git push origin --delete v1.0` | Uzak depodaki tag'i siler |

## Sürüm Numaraları (Semantic Versioning)

`vMAJOR.MINOR.PATCH` → örnek `v2.4.1`

- **MAJOR:** Geriye dönük uyumsuz büyük değişiklik
- **MINOR:** Uyumlu yeni özellik
- **PATCH:** Hata düzeltmesi

## Denedim

<!-- Terminalde çalıştırdığın komutu ve çıktısını buraya yapıştır -->

## Dikkat / Tuzaklar

- Normal `git push` **tag'leri göndermez**; ayrıca `git push origin <tag>` ya da `--tags` gerekir.
- GitHub'daki "Releases" sayfası tag'lerin üzerine kurulur.

## Bağlantılar

- [[Commit SHA]]
- [[git push]]
- [[Branch Nedir]]
