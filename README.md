# Secure Chat App 🔥

A secure messaging application using Socket programming, DES Encryption, and LSB Steganography.

## Özellikler (Features)
- **Güvenli Mesajlaşma:** DES (Data Encryption Standard) algoritmasıyla tüm mesajlar uçtan uca şifrelenir.
- **Steganografi (Veri Gizleme):** Kullanıcı şifreleri LSB (Least Significant Bit) steganografi yöntemiyle seçilen bir profil fotoğrafının içine gizlenir.
- **Kullanıcı Kayıt & Giriş:** Fotoğraf ile kayıt olma ve kimlik doğrulama.
- **Socket Programlama:** Ayrı Server ve Client mimarisiyle birden fazla kullanıcı eşzamanlı sohbet edebilir.
- **Modern Arayüz:** CustomTkinter ile tasarlanmış kullanıcı dostu grafik arayüz (GUI).

## Dosya Yapısı
- `server.py`: Sunucu tarafını yönetir, bağlantıları kabul eder ve istemciler arası mesaj yönlendirir.
- `client.py`: İstemci uygulamasını ve GUI'yi barındırır.
- `crypto.py`: DES şifreleme ve çözme algoritmalarının bulunduğu dosya.
- `steganography.py`: Görüntü içine şifre saklama/görüntüden şifre okuma fonksiyonları.

Detaylı kullanım ve kurulum için aşağıdaki kılavuzları inceleyebilirsiniz:
- [Kurulum Kılavuzu (KURULUM.md)](KURULUM.md)
- [Kullanım Kılavuzu (KULLANIM.md)](KULLANIM.md)
