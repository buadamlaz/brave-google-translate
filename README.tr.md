![Sağ tıkla ve tüm sayfayı çevir. Brave için Google ile tam sayfa çeviri.](screenshots/hero.png)

# Brave için Google Çeviri

[English](README.md) · **Türkçe** · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md)

**Brave'de herhangi bir sayfaya sağ tıkla ve tamamını Google Çeviri ile çevir.** Sayfa olduğu yerde kalır: adres, tasarım ve açık oturumun aynıdır. Yalnızca dili değişir.

**[İndir](https://github.com/buadamlaz/brave-google-translate/releases)** · [Kurulum](#install) · [Gizlilik](#privacy)

Bu, Google'ın resmi [Google Çeviri eklentisinin](https://chromewebstore.google.com/detail/google-translate/aapbdbdomjkkjkaonfhkkikfgjllcleb) düzenlenmiş hâlidir (2.0.18 sürümü temel alındı). Resmi eklenti tam sayfa çevirisini Chrome'un kendi çevirisine bırakır, Brave ise onun yerine Brave Çeviri'yi kullanır. Bu sürüm, Google ile tam sayfa çevirisini eklentinin içine ekler.


## Tüm sayfayı çevir

**1. Boş bir yere sağ tıkla ve *Sayfayı Google ile çevir*'i seç.**

![Sayfa çevirisi satırı vurgulanmış sağ tık menüsü](screenshots/right-click-menu.png)

**2. Sayfa yerinde çevrilir.** Kelimelerin sırası değişse bile bağlantılar çalışmaya devam eder.

| Önce | Sonra |
|---|---|
| ![Çeviriden önce İspanyolca sayfa](screenshots/page-original.png) | ![Aynı sayfanın İngilizceye çevrilmiş hâli](screenshots/page-translated.png) |

**3. Aşağı kaydırmaya devam et.** Sayfanın kalanı sen ulaştıkça çevrilir. Uzun sayfalarda okumaya başlamak için çevirinin bitmesini beklemezsin.

**4. Orijinalini mi istiyorsun?** Köşedeki *Orijinali göster*'e tıkla, metin eski hâline döner.

Şunlarda da çalışır:

- **Sonradan yüklenen içerik:** yeni yorumlar ve sonsuz akışlar gibi.
- **Oturum açtığın sayfalar:** Hiçbir şey aracı bir site üzerinden açılmaz.
- **Kod ve yazı alanları:** Bunlara dokunulmaz, taslakların ve kod örnekleri olduğu gibi kalır.

<sub>Sayfa görüntüleri gerçektir. Sağ tık menüsü anlatım için çizilmiştir. Görüntüler İngilizce arayüzle alınmıştır, tarayıcın Türkçeyse menü Türkçe görünür.</sub>

## Seçilen metni çevir

Metni seç, sağ tıkla ve *Seçilen metni çevir*'i seç. Her seçimde çıkan simge kaldırıldı. Balon artık 250 yerine 1.000 karaktere kadar metin alır. Daha uzun metinler Google Çeviri'de açılır.

| Seçilen metin | Araç çubuğu penceresi |
|---|---|
| ![Seçilen metnin yanındaki çeviri balonu](screenshots/selection.png) | ![Çeviri gösteren araç çubuğu penceresi](screenshots/popup.png) |

<a name="privacy"></a>
## Gizlilik değişiklikleri

Resmi eklentide analiz veya reklam takibi bulmadık, ama çeviri için gerekenden fazlasını paylaşıyordu. Şunları kaldırdık:

| Resmi eklenti | Bu sürüm |
|---|---|
| Balon ve seslendirme istekleri hangi sitede olduğunu gösterir | İstekler arka plandan, site adı olmadan gider |
| Araç çubuğu penceresindeki çeviriler bir Google çerezi (`NID`) gönderir | Çerez gönderilmez |
| Araç çubuğu simgesine tıklamak seçili metni hemen gönderir | Metin yalnızca kutuya yazılır, Enter'a basana kadar hiçbir şey gönderilmez |
| Pencerenin yazı tipi ve balonun kapatma simgesi Google'dan yüklenir | Artık indirilmez |

Bunu, eklentinin ağ isteklerini Brave'de kaydederek kontrol ettik. Gezinirken, yazı yazarken ve metin seçerken hiçbir şey gönderilmedi.

**Google'a hâlâ ulaşanlar:** çevirdiğin metin, IP adresin ve isteğin bir eklentiden geldiği bilgisi. Google Çeviri sekmesi açılırsa normal Google çerezleri geçerlidir. Şifre, banka sayfası veya özel mesaj çevirme.

<a name="install"></a>
## Kurulum

1. Zip'i [Releases](https://github.com/buadamlaz/brave-google-translate/releases) sayfasından indir ve kalıcı bir klasöre çıkar.
2. `brave://extensions` sayfasını aç ve **Geliştirici modu**'nu etkinleştir.
3. **Paketlenmemiş öğe yükle**'ye tıkla ve içinde `manifest.json` olan klasörü seç.
4. Resmi Google Çeviri eklentisi kuruluysa kapat.
5. Eklentinin seçeneklerini aç, dilini seç ve kaydet.
6. Zaten açık olan sekmeleri yenile.

Otomatik güncelleme yoktur. Güncellemek için dosyaları değiştir ve `brave://extensions` sayfasındaki yenile simgesine tıkla.

### İsteğe bağlı: Brave'in kendi "… diline çevir" satırını gizle (Windows)

Bu satır, ayarlarda Brave Çeviri kapalıyken bile menüde kalabilir. PowerShell'i **yönetici olarak** açıp şunu çalıştır:

```powershell
reg add "HKLM\SOFTWARE\Policies\BraveSoftware\Brave" /v TranslateEnabled /t REG_DWORD /d 0 /f
```

Sonra `brave://policy` sayfasını aç ve **İlkeleri yeniden yükle**'ye tıkla. Brave, "kuruluşunuz tarafından yönetiliyor" diyebilir, nedeni bu ilkedir. Geri almak için:

```powershell
reg delete "HKLM\SOFTWARE\Policies\BraveSoftware\Brave" /v TranslateEnabled /f
```

## Bilinen sınırlar

- Resimlerin içindeki yazılar, gömülü çerçeveler (iframe) ve `brave://` sayfaları çevrilmez.
- Her yeni sayfayı menüden yeniden çevirmek gerekir.
- Sayfa çevirisi, Google'ın garanti vermediği ücretsiz bir adres kullanır. `HTTP 429` görürsen biraz bekle ve *Tekrar dene*'ye tıkla.

## Kaynak kod ve lisans

Bizim yazdığımız kod [MIT Lisansı](LICENSE) ile açık kaynaktır: `sayfa_cevir.js` (sayfa çevirisi), `sayfa_arka.js` (menü ve arka plan istekleri) ve diğer dosyalardaki düzenlemelerimiz. Orijinal dosyalara eklediğimiz yeni bloklar `EK` ile işaretlidir.

**MIT Lisansı Google'ın dosyalarını kapsamaz.** Kalan kod, simgeler ve Google Translate adı Google LLC'ye aittir. Resmi pakette açık kaynak lisansı bulmadık.
