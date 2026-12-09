Web uygulamasının giriş ekranında hız sınırlaması (Rate Limiting) bulunmaması ve zayıf parola kullanımı nedeniyle `admin` hesabının ele geçirilmesini gösteren senaryo:
Broken Authentication - Hatalı Kimlik Doğrulama (Giriş denemelerinde sınırlandırma olmaması ve kolay tahmin edilebilir parola seçilmesi)

1. Hedef web uygulamasının giriş isteğini Proxy ile yakala:
`POST /login.php HTTP/1.1`
Burp Suite tarayıcısı üzerinden `admin` kullanıcı adı ve rastgele bir parola ile giriş denemesi yapılarak istek **Proxy -> HTTP history** sekmesinde tespit edildi.

2. Yakalanan isteği Intruder modülüne aktar ve hedef parametreyi işaretle:
`username=admin&password=§12345§`
İstek üzerine sağ tıklanarak **Send to Intruder** seçildi. Saldırı türü **Sniper** olarak belirlendi ve yalnızca parola alanı (`password`) payload konumu olarak işaretlendi.

3. Sözlük saldırısı (Wordlist) listesini yükle ve saldırıyı başlat:
`/usr/share/wordlists/SecLists/Passwords/Common-Credentials/darkweb2017_top-100.txt`
* **Payloads** sekmesindeki **Load...** butonu ile en sık kullanılan 100 paroladan oluşan liste yüklendi.
* **Start attack** butonuna basılarak 100 farklı parola sunucuya otomatik olarak gönderildi.

4. Yanıt kodlarını ve uzunluklarını analiz ederek doğru parolayı tespit et:
* Sonuç tablosunda `Status Code` (302 yönlendirmesi) ve `Length` (yanıt boyutu) sütunları incelendi.
* Diğer hatalı denemelerden farklı yanıt uzunluğuna sahip olan ve panele yönlendirme (`Location`) yapan tek satırdaki parola `admin` hesabının doğru parolası olarak doğrulandı.

<img width="1852" height="953" alt="Ekran görüntüsü 2026-12-09 191311" src="https://github.com/user-attachments/assets/09e59430-3219-40fa-a947-11d871f9890e" />
<img width="1842" height="963" alt="Ekran görüntüsü 2026-12-09 191908" src="https://github.com/user-attachments/assets/c4bf7608-bdcd-41f4-9fdb-bf4025f096aa" />
<img width="1845" height="970" alt="image" src="https://github.com/user-attachments/assets/c2b5694e-1f03-4d5e-a93c-5836a5a0612c" />




Çözüm Önerisi (Zafiyet Nasıl Kapatılır?):
1- Giriş ekranlarına **Hız Sınırlaması (Rate Limiting)** eklenerek aynı IP veya kullanıcı adına kısa sürede yapılan çoklu istekler engellenmelidir.
2- Ardışık hatalı giriş denemelerinden sonra **Hesap Kilitleme (Account Lockout)** veya **CAPTCHA** doğrulaması devreye alınmalıdır.
3- Tüm kullanıcılar ve özellikle `admin` gibi yetkili hesaplar için karmaşık, uzun ve tahmin edilmesi zor **güçlü parola politikaları** zorunlu kılınmalıdır.
4- Parola ele geçirilse bile yetkisiz erişimi önlemek amacıyla **Çok Faktörlü Doğrulama (2FA / MFA)** aktif edilmelidir.

