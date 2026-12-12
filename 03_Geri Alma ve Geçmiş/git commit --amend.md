---
tags: [git, geri-alma, claude-notu]
created: 2026-12-12
modul: "[[03_Geri Alma ve Geçmiş]]"
---

# git commit --amend

## Ne İşe Yarar?

**Son** commit'i düzeltmek için kullanılır: mesajda yazım hatası yaptıysan ya da bir dosyayı eklemeyi unuttuysan, yeni bir "düzeltme" commit'i atmak yerine son commit'i günceller.

## Nasıl Çalışır?

Aslında son commit'i değiştirmez; **yeni bir commit oluşturup eskisinin yerine koyar**. Bu yüzden commit'in hash'i değişir, yani geçmiş yeniden yazılmış olur → [[Commit SHA]]

## Komutlar

| Komut | Ne yapar |
|---|---|
| `git commit --amend -m "yeni mesaj"` | Son commit'in mesajını değiştirir |
| `git add unutulan.txt` → `git commit --amend --no-edit` | Unutulan dosyayı son commit'e ekler, mesajı aynı bırakır |
| `git commit --amend` | Editörü açar; mesajı düzenleyebilirsin, staging'deki değişiklikler de commit'e eklenir |

## Denedim

<!-- Terminalde çalıştırdığın komutu ve çıktısını buraya yapıştır -->

## Dikkat / Tuzaklar

- **Push edilmiş bir commit'i amend etme.** Hash değiştiği için uzak depodaki geçmişle uyuşmaz; göndermek için `--force` gerekir ve aynı dalda çalışan başkalarının geçmişini bozar. Push'lanmış bir hatayı düzeltmenin güvenli yolu [[git revert]] ya da yeni bir commit'tir.
- Sadece **son** commit'i düzeltir. Daha eski commit'ler için `git rebase -i` gerekir → [[08_İleri Konular]]

## Bağlantılar

- [[git commit]]
- [[İyi Commit Mesajı]]
- [[Commit SHA]]
