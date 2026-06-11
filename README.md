\# Yabancılar İçin Yapay Zeka Destekli Mobil Türkçe Öğrenimi Uygulaması



Bu GitHub reposu, bitirme projesine ait frontend, backend, rapor ve sunum dosyalarını tek bir yerde toplamak amacıyla oluşturulmuştur.



\## Proje Özeti



Bu proje, yabancı kullanıcıların Türkçe öğrenmesini destekleyen yapay zeka destekli bir mobil öğrenme uygulamasıdır. Uygulamada kullanıcı kaydı, e-posta doğrulama, giriş, şifre sıfırlama, ders içerikleri, soru çözme, sesli özellikler ve yapay zeka destekli öğrenme akışları bulunmaktadır.



Proje iki ana parçadan oluşmaktadır:



\* `frontend/`: Flutter ile geliştirilen mobil uygulama

\* `backend/`: ASP.NET Core 8 Web API ile geliştirilen sunucu tarafı



Ayrıca proje raporları ve sunum dosyaları `docs/` klasörü altında yer almaktadır.



\## Klasör Yapısı



```text

.

├── backend/

│   └── ASP.NET Core Web API backend projesi

│

├── frontend/

│   └── Flutter mobil uygulama projesi

│

├── docs/

│   ├── raporlar/

│   │   └── Proje ara raporları ve final raporu

│   │

│   └── sunum/

│       └── Proje sunum dosyası

│

└── README.md

```



\## Frontend



Frontend projesi Flutter ve Dart ile geliştirilmiştir. Kullanıcı kayıt/giriş işlemleri Firebase Auth üzerinden yapılmaktadır.



Frontend tarafında bulunan temel özellikler:



\* Firebase Auth ile kullanıcı kaydı

\* E-posta doğrulama

\* Firebase ile şifre sıfırlama

\* Firebase ID token alma

\* Backend üzerinden JWT token alma

\* Flutter Secure Storage ile token saklama

\* Android emulator üzerinden backend bağlantısı

\* Ders, sınav ve AI destekli özellikler için backend API bağlantısı



Detaylı frontend dokümantasyonu için:



```text

frontend/README.md

```



\## Backend



Backend projesi ASP.NET Core 8 Web API ile geliştirilmiştir. Mobil uygulamadan gelen istekleri karşılar, kullanıcı kayıtlarını Azure SQL veritabanına işler ve Firebase Admin SDK ile kimlik doğrulama yapar.



Backend tarafında bulunan temel özellikler:



\* ASP.NET Core 8 Web API

\* Entity Framework Core

\* Azure SQL / SQL Server bağlantısı

\* Firebase Admin SDK ile Firebase ID token doğrulama

\* Backend JWT üretimi

\* Groq API entegrasyonu

\* MailKit ile e-posta işlemleri

\* Kullanıcı, seviye, sınav ve ilerleme kayıtları



Detaylı backend dokümantasyonu için:



```text

backend/README.md

```



veya:



```text

backend/BitirmeTezi/README.md

```



\## Proje Belgeleri



Proje ile ilgili rapor ve sunum dosyaları aşağıdaki klasörlerdedir:



```text

docs/raporlar/

docs/sunum/

```



Bu klasörlerde ara raporlar, final raporu ve proje sunumu yer almaktadır.



\## Çalıştırma



\### Backend



```powershell

cd backend\\BitirmeTezi

dotnet run

```



Backend varsayılan olarak şu adreslerde çalışır:



```text

http://0.0.0.0:5260

https://0.0.0.0:7260

```



\### Frontend



```powershell

cd frontend

flutter pub get

flutter devices

flutter run -d emulator-5554

```



Android emulator üzerinden backend bağlantısı için kullanılan varsayılan adres:



```text

http://10.0.2.2:5260/api

```



\## Güvenlik Notu



Bu repoya gerçek API key, SQL şifresi, JWT secret, Firebase Admin private key veya kişisel erişim tokenı eklenmemelidir.



Frontend tarafındaki `firebase\_options.dart` dosyasında bulunan Firebase client configuration değerleri backend secret değildir. Yine de Google Cloud Console üzerinden API key restriction yapılması önerilir.



Backend tarafında gerçek secret değerleri ortam değişkenleri veya güvenli secret yönetimi aracılığıyla sağlanmalıdır.



\## Teslim İçeriği



Bu repo aşağıdaki teslim dosyalarını içerir:



\* Frontend mobil uygulama kaynak kodları

\* Backend API kaynak kodları

\* Proje raporları

\* Proje sunumu

\* Frontend ve backend teknik README dokümantasyonları



