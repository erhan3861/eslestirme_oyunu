# Eş Anlamlı Kelimeler — Eşleştirme Oyunu

LearningApps'e bağımlı DEĞİL. Tüm içerik HTML içinde gömülü.
Sürükle-bırak ile eş kelimeleri eşleştir; doğru çift kaybolur, yanlışta kırmızı uyarı.

## Oynanış
- Bir kutucuğu sürükleyip eşine bırak.
- Doğru çift → ikisi de yeşil işaretlenip kaybolur.
- Yanlış → kırmızı titreme, kutular kalır.
- Üstte: süre, hamle sayısı, kalan çift.

## Soruları değiştirme
`index.html` içinde `<script id="pairs">` bloğundaki `ciftler` listesini düzenle.
Her satır bir çift: `["kelime", "eşi"]`. İstediğin kadar çift ekle/çıkar.
`baslik` alanı üstteki başlığı belirler.

## GitHub'a yükleme
Tek dosya. Depoya koy, Pages'i aç:
`https://kullanici.github.io/depo/index.html`
Başka sunucuya kopyalasan da doğrudan çalışır (dış bağımlılık yok).
