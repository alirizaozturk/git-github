---
tags: [git, github, markdown, claude-notu]
created: 2026-12-12
modul: "[[06_Uzak Depolar ve GitHub]]"
---

# README ve Markdown Temelleri

## Ne İşe Yarar?

Deponun kök klasöründeki `README.md`, GitHub'da depo açıldığında dosya listesinin altında otomatik gösterilir. Projenin vitrinidir: ne olduğu, nasıl kurulduğu, nasıl kullanıldığı burada yazar.

`.md` uzantısı **Markdown** demektir; Obsidian notları da bu dille yazılır.

## İyi Bir README'de Ne Olur?

1. Proje adı ve tek cümlelik açıklama
2. Ekran görüntüsü / demo (varsa)
3. Kurulum adımları
4. Kullanım örneği
5. Lisans / iletişim

## Markdown Söz Dizimi

| Yazılan | Sonuç |
|---|---|
| `# Başlık` / `## Alt başlık` | Başlıklar (6 seviyeye kadar) |
| `**kalın**` / `*italik*` / `~~çizili~~` | Metin biçimleri |
| `- madde` / `1. madde` | Liste |
| `- [ ] görev` / `- [x] görev` | Yapılacaklar listesi |
| `` `kod` `` | Satır içi kod |
| `[metin](https://adres)` | Link |
| `![açıklama](resim.png)` | Görsel |
| `> alıntı` | Alıntı bloğu |
| `---` | Yatay çizgi |

### Kod bloğu ve tablo

~~~~markdown
```bash
git status
```

| Komut | Ne yapar |
|---|---|
| git add | Staging'e ekler |
~~~~

## Denedim

<!-- Kendi deponda bir README.md yazıp push'ladığında buraya linkini ekle -->

## Dikkat

- Obsidian'daki `[[wikilink]]` ve `![[görsel]]` yazımı **GitHub'da çalışmaz**; GitHub sadece standart `[metin](link)` biçimini tanır.

## Bağlantılar

- [[git remote]]
- [[git push]]
