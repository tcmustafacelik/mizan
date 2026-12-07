# Mizan · Bu depo derleme çıktısıdır

Buradaki `index.html` ve `Gelir-Gider-Takip.html` elle düzenlenmez ve baştan sona okunmaz (~1,6 MB, küçültülmüş; okumak çok token yer).

- **Kaynak kod:** gizli `tcmustafacelik/mizan-data` deposunun **`kaynak`** dalı → `/home/claude/mizan-ts` olarak klonla
  (`git clone --depth 1 -b kaynak …`; veri dalı `main`'e dokunma). TypeScript: `src/app/NN-*.ts` (`ORDER.txt` sırası).
- Önce oradaki `CLAUDE.md` ve `yayin/HANDOFF.md` (çalışma kuralları, derleme/test/yayın akışı); kod sorusunda önce Graphify haritası.
- **Yayın:** `yayin/deploy.sh` siteyi derler, `version.json` ile birlikte bu depoya gönderir ve kaynağı `kaynak` dalına yedekler.
  "Derle" denince `mizan-derle` becerisi uygulanır.
- `bins/`, `ocr/`, `pdf/` veri ve kütüphane klasörleridir, dokunma.
- Bu depo herkese açık: kişisel veri ve kod haritası (`graphify-out/`) buraya konmaz.
