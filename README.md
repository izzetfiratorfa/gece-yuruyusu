# Gece Yürüyüşü

İrfan Alış'ın anısına, Peyk'e saygıyla seçmeli bir gece yolculuğu.

Oyna: https://izzetfiratorfa.github.io/gece-yuruyusu/

Gece 02:14'te başlayıp iskelede sabahla biten, seçimlere göre dallanan kısa bir edebî yürüyüş. 31 sahne, 4 son. Sonunda seçimlerine göre bir Gece Raporu kartı (1080x1920 PNG) çıkar.

- Ortam sesi (yağmur, rüzgâr, su, şehir uğultusu) tarayıcıda Web Audio ile üretilir, ses dosyası yoktur.
- Her sahnenin önerdiği Peyk şarkısı yalnızca Spotify'ın resmî oynatıcısından çalar. Bu depoda şarkı dosyası ya da şarkı sözü yoktur.
- Hikâyedeki kişiler uydurmadır. İrfan Alış'ı ya da sesini taklit eden bir karakter yoktur.
- Reklamsız ve ücretsizdir. Analitik yoktur. İlerleme ve Gece Defteri yalnızca tarayıcıda (localStorage) tutulur.

## Odalar

- **Gece Defteri:** tamamlanan geceler, kişisel not, kartı yeniden üretme, silme, JSON dışa aktarma.
- **Şafağı Bekle:** sonlardan sonra isteğe bağlı kısa bir bekleyiş ve son bir cümle.
- **Gece Kütüphanesi:** kaynaklı 14 kayıt (kitap, şiir, film, albüm, söyleşi).
- **İrfan Alış — Bir Sesin İzinde:** her bilgisi kaynaklı küçük bir arşiv.
- **Bağlantıyla paylaşım:** gece, sunucu olmadan adresin içinde gönderilir; not ve son cümle girmez.

## İçerik

Hikâye ve odaların içeriği `data/` klasöründeki JSON dosyalarındadır. Mimari ve tasarım belgeleri `docs/` klasöründe:

- `docs/mimari.md`: dosyalar, saklanan veriler, gece kaydı biçimi
- `docs/kolektif-hafiza.md`: Başkasının Gecesi ve Duvarda Kalanlar için tasarım (uygulanmadı)
- `docs/yonetim-paneli.md`: yönetim paneli mimarisi (uygulanmadı)
- `docs/analitik.md`: analitik seçeneklerinin değerlendirmesi (eklenmedi)

Norajans26A
