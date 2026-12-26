# Festivo

[Türkçe](#türkçe) · [English](#english)

## Türkçe

Festivo, Windows masaüstünü yılbaşı ağaçları, LED ışıklar, kar ve havai fişeklerle süsler. Simgelerin, pencerelerin ve duvar kâğıdın değişmez.

### İndirme

1. [Sürümler](https://github.com/ersinyaptaterek/festivo-releases/releases) sayfasını aç. Sayfa boşsa ilk sürüm henüz yayımlanmamıştır.
2. Kurulum için `Festivo-Setup-x64.exe`, kurmadan kullanmak için `Festivo-Portable-x64.zip` dosyasını indir.

Yalnız **64 bit (x64)** Windows 10 sürüm 2004 (19041) ve üzeri ile Windows 11 içindir. Kurulum yönetici izni istemez.

### İmzasız sürüm ve SmartScreen

Festivo şimdilik kod imzası taşımıyor. Bu yüzden Windows "Windows kişisel bilgisayarınızı korudu" uyarısını gösterebilir. Festivo'yu yalnız bu sayfadan indir ve önce aşağıdaki denetimi yap. Özet aynıysa **Ek bilgi → Yine de çalıştır** ile devam edebilirsin; farklıysa dosyayı çalıştırma ve sil.

### SHA-256 denetimi

İndirdiğin klasörde PowerShell aç ve şunu yaz:

```powershell
Get-FileHash .\Festivo-Setup-x64.exe -Algorithm SHA256
```

Çıkan değeri sürüm sayfasındaki `SHA256SUMS.txt` ile karşılaştır. Büyük/küçük harf farkı önemsizdir. ZIP için dosya adını değiştir.

### Lisans özeti

Festivo'yu evde ve iş yerinde kullanabilirsin. Satamaz, kiralayamaz, izinsiz dağıtamaz, değiştiremez veya kaynak koduna dönüştüremezsin. Festivo açık kaynak değildir; tüm hakları FORSETİ BİLGİ TEKNOLOJİLERİ DANIŞMANLIK VE DIŞ TİC. LTD. ŞTİ.'ye aittir. Bu yalnız bir özettir; geçerli metin, kurulumda gösterilen lisans sözleşmesidir.

### Gizlilik ve destek

- Gizlilik politikası: https://github.com/ersinyaptaterek/festivo-releases/blob/main/GIZLILIK.md
- Destek: KEP forseti@hs03.kep.tr veya posta: Duatepe Mah. Bozkurt Cad. No: 9-11 İç Kapı No: 54 Şişli / İstanbul

## English

Festivo decorates your Windows desktop with Christmas trees, LED lights, snow and fireworks. Your icons, windows and wallpaper stay as they are.

### Download

1. Open the [Releases](https://github.com/ersinyaptaterek/festivo-releases/releases) page. If it is empty, the first version has not been released yet.
2. Download `Festivo-Setup-x64.exe` to install Festivo, or `Festivo-Portable-x64.zip` to use it without installing.

Festivo runs only on **64-bit (x64)** Windows 10 version 2004 (19041) or later and Windows 11. The installer does not ask for administrator rights.

### Unsigned release and SmartScreen

Festivo is not code-signed yet, so Windows may show the "Windows protected your PC" warning. Download Festivo only from this page and do the check below first. If the hash matches, you can continue with **More info → Run anyway**. If it does not, do not run the file; delete it.

### SHA-256 check

Open PowerShell in your download folder and run:

```powershell
Get-FileHash .\Festivo-Setup-x64.exe -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` on the release page. Upper and lower case do not matter. For the ZIP, change the file name.

### License summary

You may use Festivo at home and at work. You may not sell, rent, redistribute without permission, modify or reverse engineer it. Festivo is not open source; all rights belong to FORSETİ BİLGİ TEKNOLOJİLERİ DANIŞMANLIK VE DIŞ TİC. LTD. ŞTİ. This is only a summary; the license agreement shown during installation is the binding text.

### Privacy and support

- Privacy policy: https://github.com/ersinyaptaterek/festivo-releases/blob/main/PRIVACY.md
- Support: registered electronic mail (KEP) forseti@hs03.kep.tr or post: Duatepe Mah. Bozkurt Cad. No: 9-11 İç Kapı No: 54 Şişli / İstanbul, Türkiye
