---
tags: [git, dallanma, claude-notu]
created: 2026-12-12
modul: "[[04_Dallanma ve Birleştirme]]"
---

# Branch Yönetimi — Oluşturma, Silme, Yeniden Adlandırma

[[Branch İşlemleri]] notundaki temel komutların devamı.

## Komutlar

| Komut | Ne yapar |
|---|---|
| `git switch -c <yeni_branch>` | Yeni branch oluşturur **ve** ona geçer (`git branch` + `git switch` tek komutta) |
| `git checkout -b <yeni_branch>` | Aynısının eski yazımı; eski kaynaklarda bu görülür |
| `git switch -` | Bir önceki branch'e geri döner |
| `git branch -v` | Branch'leri son commit'leriyle birlikte listeler |
| `git branch -a` | Uzak depodakiler dahil tüm branch'leri listeler |
| `git branch --merged` | Bulunduğun dala zaten birleştirilmiş branch'leri listeler (silinmeye hazır olanlar) |
| `git branch -d <branch>` | Branch'i siler. Birleştirilmemiş commit'leri varsa Git uyarır ve silmez |
| `git branch -D <branch>` | Birleştirilmemiş olsa bile **zorla** siler |
| `git branch -m <yeni_isim>` | Bulunduğun branch'in adını değiştirir |
| `git branch -m <eski> <yeni>` | Başka bir branch'in adını değiştirir |
| `git push origin --delete <branch>` | Uzak depodaki (GitHub) branch'i siler |

## Denedim

<!-- Terminalde çalıştırdığın komutu ve çıktısını buraya yapıştır -->

## Dikkat / Tuzaklar

- Üzerinde bulunduğun branch'i silemezsin; önce başka bir dala geç.
- `-D` ile silinen branch'in birleştirilmemiş commit'leri kaybolmuş gibi görünür ama [[git reflog]] ile bulunup geri getirilebilir.
- Yerelde silmek GitHub'daki branch'i silmez; ikisi ayrı işlemdir.

## Bağlantılar

- [[Branch İşlemleri]]
- [[Branch Nedir]]
- [[git merge]]
