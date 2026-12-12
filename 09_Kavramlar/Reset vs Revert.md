---
tags: [git, kavram, claude-notu]
created: 2026-12-12
modul: "[[09_Kavramlar]]"
---

# Reset vs Revert

İkisi de "hatalı commit'i geri al" işini yapar ama yöntemleri tamamen farklıdır.

| | `git reset` | `git revert` |
|---|---|---|
| Ne yapar | Dalı geçmişteki bir commit'e **geri sarar** | Hatalı commit'i **tersine çeviren yeni bir commit** ekler |
| Geçmiş | **Değişir** (commit'ler dalın geçmişinden çıkar) | **Değişmez** (sadece yeni commit eklenir) |
| Kapsam | Belirtilen commit'ten sonraki **hepsini** geri alır | İstediğin **tek bir** commit'i geri alır, sonrakilere dokunmaz |
| Push edilmiş commit'te | ❌ Tehlikeli — `--force` push gerektirir, başkalarının geçmişini bozar | ✅ Güvenli — normal `git push` yeterli |
| Kullanım yeri | Henüz push'lanmamış yerel işler | Paylaşılan dallar (main), push'lanmış commit'ler |

## Görsel

Başlangıç: `A → B → C` (C hatalı)

- `git reset --hard B` → `A → B` (C dalın geçmişinden çıktı)
- `git revert C` → `A → B → C → C'` (C' = C'nin tersi; geçmiş korunur)

## restore ile Farkı

[[git restore]] commit'lerle değil **dosyalarla** çalışır: henüz commit'lenmemiş değişiklikleri geri alır.

| Komut | Hangi seviyede |
|---|---|
| `git restore` | Dosya (commit'lenmemiş değişiklik) |
| `git reset` | Dal geçmişi (commit'ler geri sarılır) |
| `git revert` | Yeni commit (geçmiş korunur) |

## Ne Zaman Hangisi?

- Push'lamadım, son birkaç commit'i yeniden düzenlemek istiyorum → `reset --soft` / `--mixed`
- Push'lamadım, son commit'ler tamamen çöp → `reset --hard` (dikkat!)
- Push'ladım ya da main'deyim → **her zaman `revert`**
- Henüz commit'lemediğim bir değişikliği iptal edeceğim → `restore`

## Bağlantılar

- [[git reset]] · [[git revert]] · [[git restore]] · [[git reflog]] · [[Üç Alan Modeli]]
