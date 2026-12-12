---
tags: [git, github, uzak-depo, claude-notu]
created: 2026-12-12
modul: "[[06_Uzak Depolar ve GitHub]]"
---

# SSH Anahtarı Kurulumu

## Ne İşe Yarar?

GitHub, HTTPS üzerinden push yaparken hesap şifresini kabul etmez; ya **Personal Access Token (PAT)** ister ya da **SSH anahtarı** ile kimlik doğrulama yapılır. SSH bir kez kurulduktan sonra her push'ta şifre/token sormaz.

## HTTPS vs SSH

| | HTTPS + Token | SSH |
|---|---|---|
| URL | `https://github.com/kullanici/depo.git` | `git@github.com:kullanici/depo.git` |
| Kimlik | Kullanıcı adı + Personal Access Token | Bilgisayardaki anahtar çifti |
| Kurulum | Kolay; token'ı saklamak gerekir | Bir kerelik kurulum |
| Port | 443 — her ağda çalışır | 22 — bazı kurum/okul ağlarında kapalı olabilir |

## Nasıl Çalışır?

İki anahtar üretilir:

- **Özel anahtar** (`~/.ssh/id_ed25519`) → bilgisayarında kalır, **asla paylaşılmaz**.
- **Açık anahtar** (`~/.ssh/id_ed25519.pub`) → GitHub'a yüklenir.

Bağlanırken GitHub, açık anahtarla senin özel anahtara sahip olduğunu doğrular.

## Kurulum Adımları

```bash
# 1. Anahtar oluştur (e-posta sadece etiket olarak kullanılır)
ssh-keygen -t ed25519 -C "github_mail_adresin"
#    Enter → varsayılan konum, sonra isteğe bağlı parola (passphrase)

# 2. Açık anahtarı ekrana yazdır ve kopyala
cat ~/.ssh/id_ed25519.pub

# 3. GitHub → Settings → SSH and GPG keys → New SSH key → yapıştır

# 4. Bağlantıyı test et
ssh -T git@github.com
#    "Hi <kullanıcı>! You've successfully authenticated..." görmelisin

# 5. Var olan bir depoyu SSH'a geçir
git remote set-url origin git@github.com:kullanici/depo.git
```

## Denedim

<!-- Terminalde çalıştırdığın komutu ve çıktısını buraya yapıştır -->

## Dikkat / Tuzaklar

- `.pub` uzantılı **olmayan** dosya özel anahtardır; asla bir yere yapıştırma, commit'leme.
- İlk `ssh -T` bağlantısında `Are you sure you want to continue connecting?` sorulur; `yes` yazılır.
- `Permission denied (publickey)` hatası → açık anahtar GitHub'a eklenmemiş ya da farklı bir anahtar kullanılıyor.

## Bağlantılar

- [[git remote]]
- [[git push]]
- [[git clone]]
