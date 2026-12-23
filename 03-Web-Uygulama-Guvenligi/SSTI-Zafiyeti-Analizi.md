# Server-Side Template Injection (SSTI) Zafiyeti Analizi

## 1. Senaryo Özeti
Siber Vatan eğitim platformu üzerindeki fatura oluşturma (`Create New Invoice`) web uygulamasında, kullanıcı girdilerinin sunucu taraflı şablon motoru (Jinja2) tarafından filtrelenmeden işlenmesi sonucu **Server-Side Template Injection (SSTI)** zafiyeti tespit edilmiş ve uzaktan kod çalıştırma (RCE) gerçekleştirilmiştir.

## 2. Zafiyet Tespiti ve İstismar (Exploitation)
* **Hedef Uç Nokta:** `/create_invoice`
* **Zafiyetli Alanlar:** `Customer Name`, `Customer Address` ve `Items Description` form girdileri.
* **Kullanılan Payload:**
  ```python
  {{ cycler.__init__.__globals__.os.popen('cat /home/secret.txt').read() }}
  ```
* **Sonuç:** Sunucu tarafında Python `os` modülüne erişilerek sistem komutu çalıştırılmış ve `/home/secret.txt` dosyasının içeriği (flag) elde edilmiştir.
<img width="1833" height="1022" alt="Ekran görüntüsü 2026-12-23 185233" src="https://github.com/user-attachments/assets/11c97c7e-e638-46d6-a04d-fb5d252ecdb5" />
<img width="1852" height="1018" alt="Ekran görüntüsü 2026-12-23 185244" src="https://github.com/user-attachments/assets/ffcc36c2-a687-4e66-850d-51cd6b13d3d3" />
<img width="1843" height="1022" alt="Ekran görüntüsü 2026-12-23 190001" src="https://github.com/user-attachments/assets/b30f6c77-7974-424e-b278-9b6a3d218561" />
<img width="1841" height="1025" alt="Ekran görüntüsü 2026-12-23 190012" src="https://github.com/user-attachments/assets/d535bfa8-a4d6-4c02-a253-705126f9d64f" />



## 3. Zafiyet Kapatma (Remediation)
Bu zafiyeti önlemek için aşağıdaki güvenlik önlemleri uygulanmalıdır:
* **Girdi Doğrulama (Input Validation):** Kullanıcıdan alınan metinlerde şablon motoruna ait özel karakterlerin (`{{`, `}}`, `{%`, `%}`) kullanımını kısıtlayın veya temizleyin.
* **Güvenli Şablon Kullanımı:** Kullanıcı girdilerini doğrudan şablon dizesinin (template string) bir parçası olarak birleştirmek yerine, şablon motoruna parametre/değişken olarak aktarın.
* **Sandbox Ortamı:** Şablon motorunu kısıtlı izinlere sahip bir `SandboxedEnvironment` içerisinde çalıştırarak `__globals__` ve `os` gibi kritik Python nesnelerine erişimi engelleyin.


