# FTC BioBuzz Zor Çark

Stant oyunu: gelen kişi çarkı **bir kez** çevirir, gelen zor soruyu 45 saniyede cevaplar, doğru bilirse **ödül** kazanır.
Sorular 2026-2027 FTC BIOBUZZ Yarışma Kılavuzu'ndan (Türkçe TU10). Kategoriler: Oyun & Skor, Saha, Robot, Maç & Ceza, Ödüller (60 soru).

**Adres:** https://ftccarkbio.serli.net/ (GitHub Pages) — yönetici: https://ftccarkbio.serli.net/#admin

- **Bilgisayar:** sayfayı aç, ÇEVİR (veya Boşluk). Soru ekranda çıkar, cevap çıkmaz.
- **Telefon:** aynı sayfada **Yönetici** düğmesi (veya `#admin`) → şifre `biobuzz`. Cevap burada görünür; **Doğru · Ödül**, **Yanlış**, **Çarkı çevir**, **Sıradaki kişi** düğmeleri ve oynayan/ödül sayaçları buradadır.
- Doğru → ekranda "TEBRİKLER!" ve konfeti. Yanlış → "Maalesef!" ve doğru cevap.
- Canlı bağlantı yoksa: çark ekranındaki **soru kodunu** (ör. `OYN-07`) yönetici panelindeki kutuya yaz.
- Bilgisayarda kısayollar: Boşluk = çevir / yeni kişi, D = doğru, Y = yanlış.

Canlı bağlantı herkese açık ücretsiz MQTT sunucuları (EMQX, HiveMQ, Mosquitto) üzerinden kurulur; giriş gerekmez. Ağa yalnızca soru kodu gider, cevap gitmez. Kanal adı şifreden türetilir: şifreyi değiştirirseniz iki cihaz da yeni sayfayı açmalı.

Şifre, süre ve sorular `index.html` içindeki `PIN`, `SURE` ve `Q` alanlarından değiştirilir.
