# Free Convert — Veri Dönüştürücü

Tarayıcıda çalışan **ücretsiz** tablo/veri dönüştürücü. Dosyanı yükle, hedef biçimi seç, indir.
Türkçe karakterler korunur ve **dosyalar hiçbir sunucuya gitmez** — her şey kendi tarayıcında işlenir.

🔗 **Canlı:** https://elifoksuzali.github.io/Free-Convert/

## Özellikler

- **Girdi biçimleri:** XLS, XLSX, XLSM, XLSB, ODS, CSV, TSV, TXT, JSON, HTML tablo
- **Çıktı biçimleri:** XLSX, XLS, CSV, TSV, JSON, HTML, ODS
- **Türkçe kodlama desteği:** kaynak kodlamayı seçebilirsin — Otomatik algıla, UTF-8, Windows-1254, ISO-8859-9, Windows-1252
- **Önizleme:** dönüştürmeden önce ilk satırları görüp Türkçe harflerin doğru olduğunu kontrol et
- **Excel/Türkçe uyumu:** CSV çıktısı UTF-8 BOM ile yazılır; ayırıcı olarak noktalı virgül (`;`) seçilebilir
- **Toplu işlem:** birden fazla dosyayı aynı anda yükleyip dönüştür
- **Gizlilik:** tamamen istemci taraflı (çevrimdışı çalışır); dosyalar cihazından çıkmaz

## Kullanım

1. Sayfayı aç: https://elifoksuzali.github.io/Free-Convert/
2. Dosyaları sürükle-bırak veya tıklayıp seç.
3. **Hedef biçim**i seç. Türkçe harfler önizlemede bozuk görünüyorsa **kaynak kodlamayı** değiştir (genelde `Windows-1254`).
4. **Dönüştür ve indir**e bas.

## Türkçe karakter notu

Harfler kaynak dosyada **gerçekten `?`** olarak duruyorsa (dosya, Türkçeyi desteklemeyen bir
kodlamayla dışa aktarılırken bozulmuşsa), hiçbir araç bunları geri getiremez — çünkü bilgi
dosyada artık yoktur. Bu durumda veriyi kaynağından **UTF-8** olarak yeniden dışa aktarmak gerekir
(örneğin Navicat'te eski `.xls` yerine `.xlsx` veya `CSV + UTF-8` seçerek).

## Teknik

Tek bir `index.html` dosyası. Dönüştürme işlemi [SheetJS](https://sheetjs.com/) ile yapılır
(CDN'den yüklenir). Sunucu, derleme adımı veya bağımlılık kurulumu yoktur.

## Lisans

Bkz. [LICENSE](LICENSE).
