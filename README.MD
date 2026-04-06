# 🚀 Agresif Yatırım: Gelişmiş Portföy ve Varlık Yönetim Platformu

![Maintanence](https://img.shields.io/badge/Maintained%3F-yes-green.svg)
![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet)
![Next.js](https://img.shields.io/badge/Next.js-black?logo=next.js)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis)

Agresif Yatırım, kullanıcıların tüm varlıklarını tek bir merkezden yönetmelerini, gerçek dünya komisyon oranlarıyla altın takibi yapmalarını ve **Akıllı Sepet** algoritmasıyla bütçelerini en verimli şekilde değerlendirmelerini sağlayan kapsamlı bir finansal planlama platformudur.

> **Not:** Bu depo, projenin mimari tasarımını, arayüzlerini ve sistem topolojisini sergilemek amacıyla bir **Vitrin (Showcase)** olarak oluşturulmuştur. Kaynak kodlar ticari mülkiyet hakları sebebiyle kapalı (private) tutulmaktadır.

---

## ✨ Öne Çıkan Özellikler

- 🥇 **Gerçekçi Altın Takibi:** Bilezik, Çeyrek, Gremse gibi ürünlerin canlı alış/satış fiyatlarını takip eder. Standart platformlardan farklı olarak kuyumcu komisyon oranlarını da hesaba katarak gerçek yatırım maliyetini yansıtır.
- 🧠 **Akıllı Sepet Optimizasyonu:** Belirlenen bütçeyi; *minimum nakit atıl kalması* ve *minimum komisyon ödenmesi* hedefleriyle optimize eden özgün bir algoritma sunar.
- 📈 **Esnek Varlık Yönetimi:** Altın, borsa hisseleri ve diğer kişisel varlıklarınızı tek ekrandan takip edin; portföyünüzün toplam büyüklüğünü anlık görün.
- 🔮 **Dinamik What-if Simülasyonları:** "Şu fiyata ulaşırsa ne kazanırım?" gibi senaryoları anında hesaplayın.
- 👥 **Takım Merkezi (Paylaşımlı Portföy):** Aile üyeleri veya iş ortaklarıyla takımlar kurun. Admin/Üye yetkilendirme altyapısıyla ortak birikimleri şeffafça yönetin.
- 🔐 **Google ile Güvenli Giriş:** OAuth 2.0 tabanlı SSO entegrasyonu.

---

## 🏗️ Mimari ve Teknoloji Yığını

Platform; sürdürülebilirlik, ölçeklenebilirlik ve yüksek performans gözetilerek güncel endüstri standartlarında inşa edilmiştir.

### 🏛️ Backend & Yazılım Mimarisi

- **Çatı:** C# & .NET 9
- **Mimari Desen:** Clean Architecture — Domain, Application, Infrastructure ve Presentation katmanları tam izolasyonuyla.
- **Orkestrasyon:** .NET Aspire ile mikroservis benzeri bağımlılık yönetimi, geliştirme ortamı ve telemetri.
- **Veritabanı & ORM:** PostgreSQL + Entity Framework Core
- **Asenkron İşlemler:** RabbitMQ ile servisler arası güvenilir mesajlaşma; Hangfire ile arka plan görevleri ve zamanlanmış işler.
- **Önbellekleme:** Redis ile sık sorgulanan piyasa verileri ve kullanıcı oturumlarının cache'lenmesi.

### 💻 Frontend

- **Çatı:** Next.js & React
- **Stil & Tasarım:** TailwindCSS ve modern animasyon kütüphaneleriyle responsive, akıcı kullanıcı deneyimi.

### 🧪 Kalite Güvencesi

Sistemin güvenilirliğini sağlamak için katmanlı test süreçleri uygulanmıştır:

| Test Projesi | Kapsam |
|---|---|
| `App.Domain.UnitTests` | Domain mantığı ve iş kuralları |
| `App.Application.UnitTests` | Use case ve servis katmanı |
| `App.IntegrationTests` | Servisler arası entegrasyon |
| `App.ArchitectureTests` | NetArchTest ile mimari kural koruması |

### 🚀 DevOps & Dağıtım

- **Konteynerizasyon:** Tüm servisler, veritabanları ve kuyruk sistemleri Docker & Docker Compose ile izole edilmiştir.
- **CI/CD:** GitHub Actions ile otomatik derleme, test ve dağıtım pipeline'ları.
- **Sunucu:** Ubuntu Server üzerinde production ortamı.

---

## 🗺️ Sistem Topolojisi (.NET Aspire)

Uygulama servisleri, veritabanları ve dış bağımlılıklar .NET Aspire ile aşağıdaki gibi orkestre edilmektedir:

![Sistem Topolojisi](./images/aspire-topology.png)

![Clean Architecture Katmanları](./images/AgresifYatirim-Diagram.png)

---

## 📸 Arayüz (UI) Görselleri

### Akıllı Sepet Algoritması
Belirlediğiniz bütçeye göre minimum komisyon / maksimum verim prensibiyle çalışan portföy oluşturucu.

![Akıllı Sepet](./images/akilli-sepet.png)
![İlk İzlenim](./images/ilk-izlenim.png)
![Portföy Simülasyonu](./images/portfoy.png)


### Portföy ve Simülasyon Yönetimi
Altın ve borsa varlıklarını bir arada görebildiğiniz, "Hedef Birim" simülasyonları yapabileceğiniz detaylı varlık ekranı.

![Portföy](./images/portfoy.png)

### Takım Yönetimi ve Çoklu Kullanıcı
Davet kodlarıyla üye kabulü ve gelişmiş yetkilendirme altyapısıyla paylaşımlı varlık takibi.

![Takım](./images/takim.png)
![Takım Davet](./images/takim-invite.png)

---

## 🌐 Canlı Demo

Projeyi canlı olarak incelemek için: **[agresifyatirim.getdevnet.com](https://agresifyatirim.getdevnet.com)**

> Demo ortamı kısa süreli olarak aktif tutulmaktadır.

---

## 📬 İletişim

Bu proje, modern finansal teknolojiler ve ölçeklenebilir yazılım mimarileri üzerine çalışmalarımın bir ürünüdür. Detaylar ve potansiyel işbirlikleri için iletişime geçebilirsiniz.

**Geliştirici:** Muhammet Akkan
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammetakkan/)