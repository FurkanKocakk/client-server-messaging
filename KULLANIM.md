# Kullanım Kılavuzu 🚀

Kurulumu tamamladıktan sonra uygulamayı aşağıdaki şekilde çalıştırabilirsiniz.

## 1. Sunucuyu (Server) Başlatmak
Öncelikle sunucunun çalışır durumda olması ve istemcileri (client) beklemesi gerekir.
Açacağınız ilk komut istemcisi/terminal ekranında şu komutu çalıştırın:
```bash
python server.py
```
Sunucu, varsayılan olarak `localhost:8888` adresinde dinlemeye başlar.

## 2. İstemcileri (Client) Başlatmak
Sunucu sorunsuz bir şekilde çalıştıktan sonra, diğer bir komut istemcisi/terminal sekmesinde client uygulamasını başlatın:
```bash
python client.py
```
Eğer uygulamayı test etmek isterseniz, birden fazla terminal açarak `python client.py` komutuyla farklı kullanıcı ekranları (client) oluşturabilirsiniz.

## 3. Uygulama İçi İşlemler

- **Kayıt Olma (Register):** Yeni kullanıcı adınız, şifreniz ve cihazınızdan seçeceğiniz bir profil fotoğrafı (PNG, JPG, vb.) ile kayıt olun. Tıkladığınızda, şifreniz arka planda LSB Steganografi ile bu fotoğrafın bitlerine gizlenir ve sunucuya sadece fotoğraf yollanır. Böylece yüksek güvenlik sağlanır.
- **Giriş Yapma (Login):** Daha önceden kayıt olduğunuz kullanıcı adı ve şifre ile giriş yapın.
- **Sohbet Etme Ekranı (Chat):** Başarılı bir şekilde giriş yaptığınızda kullanıcıların listesini görürsünüz.
  - Aktif (Online) kullanıcılara sağdaki menüden tıklayıp direkt mesaj gönderebilirsiniz. 
  - Çevrimdışı (Offline) olan kullanıcılara da mesaj bırakabilirsiniz. Server bu durumu yönetir.
  - Atılan bütün mesajlar sizinle sunucu, ve sunucu ile karşı taraf arasında **DES Algoritması** ile şifrelenmiş halde transfer edilir.
