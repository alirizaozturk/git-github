---
tags: [git, temeller, claude-notu]
created: 2026-12-12
modul: "[[01_Temeller]]"
---

# Git Kurulumu ve İlk Ayarlar

## Kurulum

| Sistem | Komut / Yöntem |
|---|---|
| Ubuntu / Debian | `sudo apt update && sudo apt install git` |
| Fedora | `sudo dnf install git` |
| macOS | `xcode-select --install` veya `brew install git` |
| Windows | https://git-scm.com adresinden **Git for Windows** kurulur (Git Bash ile birlikte gelir) |

Kurulumu kontrol etmek için: `git --version`

## İlk Ayarlar

Kurulumdan sonra bir kez yapılır. `--global` ile yapılan ayarlar bilgisayardaki tüm depolar için geçerlidir.

| Komut | Ne yapar |
|---|---|
| `git config --global user.name "Ad Soyad"` | Commit'lerde görünecek isim → [[git config]] |
| `git config --global user.email "mail"` | Commit'lerde görünecek e-posta |
| `git config --global init.defaultBranch main` | `git init` ile açılan depolarda ilk dalın adı `master` yerine `main` olur |
| `git config --global core.editor "code --wait"` | Mesajsız `git commit` yazınca açılacak editör (örnekte VS Code; `nano`, `vim` de olur) |
| `git config --list` | Tüm ayarları listeler |
| `git config --global --edit` | Global ayar dosyasını (`~/.gitconfig`) editörde açar |

## Ayarların Seviyeleri

| Seviye | Parametre | Dosya | Kapsam |
|---|---|---|---|
| Sistem | `--system` | `/etc/gitconfig` | Bilgisayardaki tüm kullanıcılar |
| Kullanıcı | `--global` | `~/.gitconfig` | Senin tüm depoların |
| Depo | `--local` (varsayılan) | `.git/config` | Sadece o depo |

Aynı ayar birden fazla seviyede varsa **en dar kapsamlı olan (depo) kazanır**. Örneğin bir depoda farklı e-posta kullanmak için o depoda `--global` olmadan `git config user.email ...` yazman yeterli.

## Denedim

<!-- Terminalde çalıştırdığın komutu ve çıktısını buraya yapıştır -->

## Bağlantılar

- [[git config]]
- [[Terminal Komutları]]
- [[Sürüm Kontrol Sistemi Nedir]]
