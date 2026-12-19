# Siber-Guvenlik-Notlarim
# Siber Güvenlik Eğitim ve Lab Notlarım

Bu depo, siber güvenlik öğrenme sürecinde sanal ortamlarda çözdüğüm senaryoları, ağ analizlerini ve zafiyet kapatma (remediation) adımlarını belgelediğim kişisel teknik kütüphanemdir.

---

### İçindekiler

#### 01 - Ağ Güvenliği
* [NFS (Network File System) Yanlış Yapılandırma Analizi](./01-Ag-Guvenligi/NFS-Zafiyeti-Analizi.md) - *Açık paylaşımların tespiti, yerel sisteme bağlanması (mount) ve kapatma yöntemleri.*
* [VNC (Virtual Network Computing) Uzak Masaüstü Analizi](./01-Ag-Guvenligi/VNC-Zafiyeti-Analizi.md) - *Açık VNC portlarının tespiti, Remmina ile uzak masaüstü erişimi ve log analizi.*

#### 02 - Veritabanı Güvenliği
* [MySQL (Query Gate) Yetkisiz Erişim ve SQL Analizi](./02-Veritabani-Guvenligi/MySQL-Zafiyeti-Analizi.md) - *Açık 3306 portunun tespiti, parolasız root erişimi, tablo sorgulama ve kapatma yöntemleri.*

#### 03 - Web Uygulama Güvenliği
* [Burp Suite Intruder ile Sözlük Saldırısı (Brute Force)](./03-Web-Uygulama-Guvenligi/Burp-Suite-Brute-Force.md) - *Giriş formunda hız sınırlaması eksikliğinin tespiti, SecLists kullanımı ve zafiyet kapatma adımları.*
* [Burp Suite Repeater ile HTTP Metot Manipülasyonu](./03-Web-Uygulama-Guvenligi/Burp-Suite-Repeater-HTTP-Metod-Analizi.md) - *Özel HTTP metodlarının (PATCH) sunucu üzerindeki etkisinin analizi ve yetkisiz isteklerin engellenmesi.*
* **[Dizin Tarama ve Parametre Fuzzing (FFUF)](./03-Web-Uygulama-Guvenligi/Dizin-Tarama-ve-FFUF-Fuzzing.md)** - *Web sunucularında gizli dizin, dosya uzantısı (.html) ve sayısal parametre keşfi ile yanıt boyutu filtreleme (-fs) yöntemleri.*
* **[SQLMap ile Otomatik SQL Enjeksiyonu Analizi](./03-Web-Uygulama-Guvenligi/SQLMap-SQL-Enjeksiyonu-Lab-Notlari.md)** - *Web formlarında SQL enjeksiyonu tespiti, veritabanı/tablo keşfi, kullanıcı yetkisi kontrolü ve korunma yöntemleri.*

---

### Kullanılan Araçlar ve Teknolojiler
* **Nmap:** Ağ keşfi, açık port ve servis tespiti
* **Showmount:** NFS paylaşım dizinlerini listeleme
* **Remmina:** VNC uzak masaüstü istemcisi
* **MySQL Client:** Uzak veritabanı sunucularına bağlanma ve SQL sorguları ile veri analizi
* **Linux Terminal:** Dosya sistemi yönetimi ve log inceleme (`grep`, `ss`, `cat`)
* **Burp Suite:** Web uygulama trafiğini yakalama (Proxy), otomatik parola denemesi (Intruder) ve özel HTTP istekleri gönderme (Repeater).
* **FFUF & cURL:** Web dizinlerini ve parametrelerini kelime listeleriyle (SecLists) tarama ve manuel HTTP istekleri ile dosya inceleme.
* **SQLMap:** Web uygulamalarındaki SQL enjeksiyonu zafiyetlerini otomatik tespit etme, veritabanı yapısını ve kullanıcı yetkilerini analiz etme.
