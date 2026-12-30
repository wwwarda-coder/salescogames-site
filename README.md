# SalesCo Games stüdyo sitesi

Bağımlılıksız statik site (HTML + CSS). Node gerekmez.
Sayfalar: `index.html` (ana sayfa), `iletisim.html`, `gizlilik.html` (Glasslume politikası, metin aynen).
Tasarım: Prizma teması (turkuaz-lavanta-mor gradyan, buzlu cam, kristal vurgular; Glasslume 1.1.6 görünümü). Gizlilik sayfaları aynı başlık bandını kullanır. Yayın adresi: https://www.salescogames.com

## 1. Bilgisayarında aç (PowerShell, Python ile)

```powershell
cd "$HOME\Desktop\SalesCo Games\Web-Sitesi"
python -m http.server 8080
```

Tarayıcıda http://localhost:8080 aç. Durdurmak için PowerShell'de Ctrl+C.
Python yoksa: `winget install Python.Python.3.12`, PowerShell'i kapatıp yeniden aç.
Node varsa alternatif: `npx --yes serve .`

Dosyaya çift tıklayıp `index.html` açmak da çalışır; yalnızca yazı tipi internetten gelir.

## 2. Ücretsiz yayın: GitHub Pages

1. https://github.com/new adresinde `salescogames-site` adlı yeni bir depo aç (Public; GitHub Pages ücretsiz planda yalnız herkese açık depoda çalışır).
2. Klasörden yükle:
```powershell
cd "$HOME\Desktop\SalesCo Games\Web-Sitesi"
git init -b main
git add .
git commit -m "SalesCo Games sitesi"
git remote add origin https://github.com/wwwarda-coder/salescogames-site.git
git push -u origin main
```
3. Depoda Settings > Pages > Source: "Deploy from a branch", branch `main`, klasör `/ (root)` > Save.
4. Alan adı yokken adres: https://wwwarda-coder.github.io/salescogames-site/ (hemen çalışır).

Netlify/Cloudflare Pages alternatifi: klasörü sürükle-bırak ile yükle, ücretsiz.

## 3. www.salescogames.com alan adı

Alan adı satın alma ve DNS adımları senin kararın; Claude almaz.
1. Alan adı satın al (salescogames.com yıllık yaklaşık 10-15 USD; .com.tr için Türkiye'de ek belge gerekir). Kayıt şirketleri: Cloudflare Registrar, Namecheap, Porkbun, GoDaddy, Turhost. WHOIS gizliliği açık olsun.
2. Kayıt şirketinde DNS kayıtları (GitHub Pages için):
   - `www`  CNAME  `wwwarda-coder.github.io`
   - Boş alan adı (apex) için 4 adet A kaydı: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. GitHub deposunda Settings > Pages > Custom domain: `www.salescogames.com` > Save. Depoda `CNAME` dosyası zaten var. DNS tutunca (dakikalar-saatler) "Enforce HTTPS" kutusunu işaretle.
4. salescogames.com (www'suz) apex A kayıtlarıyla www'ye yönlenir.

## 4. Play Console web sitesi doğrulaması

Play Console geliştirici hesabı ve mağaza sayfası "web sitesi" alanı bir adres ister; sayfa herkese açık ve gizlilik politikasını içermeli.
- Alan adı olmadan: GitHub Pages adresi (`https://wwwarda-coder.github.io/salescogames-site/`) bu alana yazılabilir. Gizlilik politikası adresi olarak `.../gizlilik.html` kullanılır.
- Alan adı sonrası: `https://www.salescogames.com` ve `https://www.salescogames.com/gizlilik.html`.
- Mülkiyet kanıtı istenirse (Search Console): `www.salescogames.com` için "URL öneki" yöntemi, HTML etiketi `<meta name="google-site-verification" ...>` verir; `index.html` içindeki `<head>` bölümüne ekle, yeniden yayınla, Doğrula'ya bas. Alan adı sahibiysen DNS TXT kaydı da çalışır.
- Gizlilik politikası şirketin ve iletişimin adını içerir (hazır: Salesco Danışmanlık Gıda Ltd. Şti., info@salescogames.com).

## 5. Masaüstüne koyma

Claude bu klasörü `Masaüstü\SalesCo Games\Web-Sitesi` altına yazar. El ile yapmak istersen klasörü kopyala.

## Notlar
- Tunapop düğmesi Google Play sayfasına gider. Glasslume yayınlanınca `index.html` içindeki "Yakında" yazılarını değiştir ve Tunapop'taki gibi bir mağaza düğmesi ekle.
- Tanıtım videoları `img/*-tanitim.mp4` (sessiz, kısa), kapak kareleri aynı adla `.webp`.
- itch.io bağlantısı `vitray-test` sayfasına gider (kısıtlı/şifreli olabilir); herkese açılana kadar kaldırmayı düşün.
- Gizlilik metni, Glasslume sürümü reklam eklenince (AdMob) güncellenmelidir.
