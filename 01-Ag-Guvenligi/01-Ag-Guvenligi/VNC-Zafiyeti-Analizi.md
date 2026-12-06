Uzak masaüstü erişimi (VNC) zafiyetini ve log analizini gösteren senaryo: <br>
Misconfiguration - Yanlış Yapılandırma (VNC servisinin dış ağa açık unutulması ve zayıf/parolasız erişim)

1) Hedefi tarayıp açık VNC portunu tespit et: <br>
`nmap -p 5900-5910 <Hedef_Ip>` <br>
Taramada `5901` portunun `open` (açık) olduğu tespit edildi. (VNC servisinde NFS'teki gibi 111 danışma portuna gidilmez, doğrudan servis portuna bağlanılır.)

2) VNC istemcisi (Remmina) ile uzak masaüstüne bağlan: <br>
Remmina üzerinden VNC protokolü seçilerek `<Hedef_Ip>:5901` adresine bağlanıldı.

3) Sistem bilgilerini ve çalışan servisi tespit et: <br>
* Çekirdek (Kernel) sürümü: `uname -r` (`5.10.0-28-amd64`) <br>
* Çalışan VNC yazılımı ve portu: `ss -tlpn` (`Xtigervnc`)

4) Geçmiş bağlantı kayıtlarını (log) incele: <br>
Kullanıcının VNC klasöründeki gizli yedek dosyaları listelendi: <br>
`ls -la /home/leo/.vnc/` <br>
Yedek kayıt dosyası okunarak geçmiş tarihli bağlantılar tespit edildi: <br>
`cat /home/leo/.vnc/connections.log.backup`

---

Çözüm Önerisi (Zafiyet Nasıl Kapatılır?): <br>
1- VNC servisi mutlaka güçlü ve karmaşık bir parola ile korunmalıdır. <br>
2- VNC portları (`5900`, `5901` vb.) internete doğrudan açık bırakılmamalı, güvenlik duvarı (Firewall) üzerinden engellenmelidir. <br>
3- Uzak masaüstü bağlantısı gerekiyorsa doğrudan VNC açmak yerine, şifreli bir SSH tüneli veya VPN üzerinden erişim sağlanmalıdır. <br>
4- Eski log yedek dosyaları (`.backup`) hassas IP ve bağlantı bilgileri içerebileceği için düzenli olarak temizlenmeli veya yetkisiz erişime kapatılmalıdır.

<img width="1165" height="812" alt="Ekran görüntüsü 2026-12-06 195222" src="https://github.com/user-attachments/assets/dbb91ef5-e172-49a9-a47a-89241fae8cbd" />
<img width="1525" height="597" alt="Ekran görüntüsü 2026-12-06 202011" src="https://github.com/user-attachments/assets/988f7a3e-a8bf-4d12-a306-82e5b0258c21" />
