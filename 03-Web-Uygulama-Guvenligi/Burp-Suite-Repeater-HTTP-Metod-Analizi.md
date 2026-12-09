Web uygulamasında özel HTTP metodlarının (`PATCH`) sınırlandırılmaması nedeniyle gizli uç noktalara erişim sağlanmasını gösteren senaryo:
HTTP Verb Tampering - HTTP Metod Manipülasyonu (Sunucunun yalnızca izin verilen standart metodlar dışındaki istekleri de kabul etmesi)

1. Hedef web uygulamasına ait örnek bir isteği Proxy üzerinden yakala ve Repeater'a aktar:
`GET /index.php HTTP/1.1`
Burp Suite **Proxy -> HTTP history** sekmesinde hedef web uygulamasına ait herhangi bir istek seçildi ve sağ tıklanarak **Send to Repeater** seçeneği ile istek düzenleme modülüne gönderildi.

2. İstek metodunu ve hedef uç noktasını (endpoint) manuel olarak değiştir:
`PATCH /message.php HTTP/1.1`
* **Repeater** sekmesinde sol taraftaki **Request** panelinin en üst satırındaki HTTP metodu `PATCH`, hedef dizin ise `/message.php` olacak şekilde düzenlendi.
* İsteğin gövde (body) kısmında önceki isteğe ait gereksiz parametreler varsa temizlendi.

3. Düzenlenen isteği sunucuya gönder ve yanıtı (Response) analiz et:
* Sol üstteki **Send** butonuna basılarak istek sunucuya iletildi.
* Sağ taraftaki **Response** panelinde sunucunun isteği `200 OK` koduyla kabul ettiği ve yanıt gövdesinin en altında gizli doğrulama mesajını döndürdüğü tespit edildi.

<img width="1840" height="876" alt="Ekran görüntüsü 2026-12-09 192659" src="https://github.com/user-attachments/assets/97a89b3f-50e0-48b3-9aa7-754a29f6487d" />
<img width="1840" height="876" alt="Ekran görüntüsü 2026-12-09 192659" src="https://github.com/user-attachments/assets/4b1124da-9e94-4aef-8658-9dc5733e1702" />


Çözüm Önerisi (Zafiyet Nasıl Kapatılır?):
1- Web sunucusu (Apache, Nginx vb.) ve uygulama seviyesinde yalnızca gerekli olan HTTP metodlarına (`GET`, `POST` vb.) izin verilmeli, kullanılmayan `PATCH`, `PUT`, `DELETE` gibi metodlar engellenmelidir.
2- İzin verilmeyen bir HTTP metoduyla istek geldiğinde sunucunun standart olarak **`405 Method Not Allowed`** yanıt kodu döndürmesi sağlanmalıdır.
3- Güvenlik duvarı (WAF) kuralları yapılandırılırken tüm HTTP metodları için aynı yetkilendirme ve erişim kontrollerinin (Access Control) uygulandığından emin olunmalıdır.
