# EGM Hamburg Panel

Panelde Discord botu ve Discord ile giriş yoktur. Personel Roblox kullanıcı adı ve IC adıyla başvuru gönderir. Yönetici, kullanıcı adını Roblox'ta kontrol ettikten sonra başvuruyu onaylayıp rütbe atar. Onaylı personel aranma, ehliyet ve ceza puanı işlemlerinde kullanılabilir.

## Çalıştırma

Node.js 18 veya üzeri gerekir. En az 24 karakterlik, tahmin edilmesi zor bir yönetici parolası üret:

```sh
openssl rand -base64 32
```

Parolayı yalnızca sunucu ortamında `PANEL_ADMIN_PASSWORD` olarak ayarla; kaynak koda, tarayıcıya veya herkese açık sohbete koyma. Paneli şu değişkenlerle başlat:

```sh
PANEL_ADMIN_PASSWORD='üretilen-güçlü-parola' \
PANEL_ORIGIN='https://panel-adresin.example' \
PORT=8787 \
node server.js
```

`PANEL_ORIGIN` panelin tam origin'i olmalı: `https://` ve alan adı, yol veya sondaki `/` olmadan. `HOST` belirtilmezse sunucu yalnızca `127.0.0.1` üzerinde dinler; internetten yayın için HTTPS kullanan ters vekil yapılandır ve vekilin istekleri yerel sunucuya aktardığından emin ol.

Başvurular herkese açıktır ve onaylanana kadar yetki vermez. Yönetici girişi üstteki düğmeden yapılır. Parola 24 karakterden kısa ise yönetici girişi devre dışı kalır.

## İsteğe bağlı Discord kanal bildirimi

Arama kararlarını bir Discord kanalına göndermek istersen o kanalda bir webhook oluşturup `DISCORD_WEBHOOK_URL` değerini sunucu ortamına ekle. Bot, bot tokenı, OAuth uygulaması veya Discord rol eşlemesi gerekmez. Webhook adresi gizli anahtardır; yalnızca sunucuda tut ve sızdığından şüphelenirsen Discord'dan yenile. Webhook yapılandırılmazsa panel kayıtları korur ancak Discord'a gönderim başarısız olur.

```sh
DISCORD_WEBHOOK_URL='https://discord.com/api/webhooks/ID/TOKEN'
```

## Güvenlik ve veriler

- Üretimde HTTPS, sabit bir alan adı ve `NODE_ENV=production` kullan. Geçici önizleme adresini kalıcı veya güvenilir üretim adresi olarak değerlendirme.
- Yönetici parolasını paylaşma; mümkünse parola yöneticisinde sakla ve düzenli olarak değiştir.
- Roblox kullanıcı adı tek başına hesap sahipliğini kanıtlamaz. Her başvuruyu Roblox'ta doğrulamadan onaylama ve rütbe atama.
- Yönetici oturumu bir saat sonra sona erer. Giriş ve yazma uçları hız sınırlaması, same-origin denetimi ve güvenlik başlıklarıyla korunur.
- Kayıtlar `data.json` içinde tutulur; dosya uygulama tarafından kısıtlı izinle yazılır ve `.gitignore` içindedir. Erişimi kısıtlı yedek al.
- TCK seçenekleri rol yapma amaçlıdır; hukuki tavsiye veya gerçek karar yerine geçmez. Ceza puanı eşiği 75'tir.
