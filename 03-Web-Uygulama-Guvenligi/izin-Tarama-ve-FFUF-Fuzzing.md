Web uygulamalarında doğrudan bağlantılarda yer almayan gizli dizinleri, yapılandırma dosyalarını ve parametre zafiyetlerini tespit etme senaryosu: **Directory Enumeration & Parameter Fuzzing (Dizin Keşfi ve Parametre Tarama)**.

1. **Manuel Keşif İşlemleri:** Arama motoru botlarına kapatılmış hassas dizinleri ve site haritasındaki güncellenme tarihlerini görmek için terminal üzerinden `robots.txt` ve `sitemap.xml` dosyaları incelendi.
   * `curl -s http://hedef-adres/robots.txt`
   * `curl -s http://hedef-adres/sitemap.xml`

2. **Kelime Listesi ile Dizin Taraması:** Sunucudaki gizli klasörleri bulmak için SecLists kütüphanesindeki `common.txt` listesi kullanılarak FFUF aracı çalıştırıldı.
   * `ffuf -u http://hedef-adres/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt`
   * Tarama sonucunda `[Status: 301]` durum koduyla yönlendirme yapan gizli dizinler tespit edildi.

3. **Dosya Uzantısı Taraması (.html):** Yalnızca klasörleri değil, belirli uzantılara sahip erişilebilir sayfaları yakalamak için komuta `-e` (extension) parametresi eklendi.
   * `ffuf -u http://hedef-adres/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt -e .html`
   * `[Status: 200]` yanıtı veren `.html` uzantılı dosya doğrulandı.

4. **Sayısal Parametre Fuzzing ve Yanıt Boyutu Filtreleme (`-fs`):** GET isteğindeki `key` parametresine 1 ile 10000 arasındaki sayılar gönderilerek doğru anahtar arandı.
   * `YOL="hedef-adres/index.php?key=FUZZ"`
   * `ffuf -u "http://$YOL" -w <(seq 1 10000) -fs 2469`
   * Hatalı denemelerin sürekli tekrar eden yanıt boyutu (`Size`) `-fs` parametresiyle filtrelenerek farklı boyutta yanıt döndüren tek doğru anahtar tespit edildi.


