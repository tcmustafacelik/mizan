# Mizan

## Devir · hesaplar arası (Claude ve Duet, hangi hesapta olursa olsun)

Mustafa aynı projeyi birden çok hesapta sürdürür; birinde token bitince öbürüne geçer. Kural herkes için aynıdır:

1. **İşe başlamadan önce:** `python3 tools/devir.py basla`. Yarım iş varsa notu oku, `python3 tools/devir.py al` ile değişiklikleri getir ve oradan sürdür; yeni işe ancak o bitince geç. Sonra `DEVIR.md`'yi oku.
2. **Çalışırken:** her anlamlı adımdan sonra ve uzun işe girmeden önce `python3 tools/devir.py kaydet "yapıldı: … · kaldı: … · sıradaki adım: …"`. Token habersiz biter; kaydedilmeyen iş kaybolur.
3. **İş bitince:** `DEVIR.md` › İş günlüğünün en üstüne tek satır yaz, aynı commit'le gönder, sonra `python3 tools/devir.py bitti`.
4. **Çakışma:** kayıt 20 dakikadan yeniyse öbür hesap çalışıyor olabilir; Mustafa "orada bitti" demediyse başlamadan sor. Aynı projede iki hesap aynı anda çalışmaz.
5. Araç çalışmıyorsa aynı bilgi GitHub'da `yarim` dalının son commit'indedir. Nota şifre, anahtar, bakiye, kişisel bilgi yazılmaz.

Bu depo herkese açıktır (uygulama GitHub Pages'te). Kullanıcı verisi, şifre, anahtar buraya konmaz.
