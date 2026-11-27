## Emre Kaan Şensoy

**Samsun Üniversitesi · Yazılım Mühendisliği, 4. sınıf** · Bilgisayarlı görü ve otonom sistemler

Sabit kanat İHA'lar için gerçek zamanlı hedef tespiti ve faydalı yük bırakma
algoritmaları üzerine bitirme projesi yürütüyorum. İlgi alanım, derin öğrenme
modellerini gerçek donanım üzerinde çalışan sistemlere dönüştürmek: görüntüden
karara, karardan harekete.

- Bitirme projesi: İHA görüntülerinde YOLOv8 ile hedef tespiti + balistik bırakma noktası çözücüsü
- Çalıştığım alanlar: bilgisayarlı görü, gömülü sistemler, Monte Carlo doğrulama
- Staj arayışındayım — bilgisayarlı görü, otonom sistemler veya robotik alanında

---

### Öne çıkan projeler

**İHA Hedef Tespiti ve Faydalı Yük Bırakma Sistemi** · `bitirme`
Sabit kanat İHA görüntülerinde branda hedeflerinin YOLOv8n ile gerçek zamanlı
tespiti ve tespit edilen hedefin merkezine serbest düşüşle yük bırakılması.
Sentetik veriyle ön eğitim (50 epok), gerçek veriyle ince ayar (100 epok).

| Metrik | Değer |
| --- | --- |
| Precision | 0.998 |
| Recall | 1.000 |
| mAP@50 | 0.995 |
| mAP@50-95 | 0.947 |

Bırakma çözücüsü sürükleme kuvveti, rüzgâr katmanları ve atmosfer modelini
hesaba katıyor; algoritmanın parametre belirsizliğine dayanıklılığı Monte Carlo
simülasyonlarıyla, fizik modeli ise bağımsız bir fizik motorunda doğrulanıyor.
`Python` `YOLOv8` `Ultralytics` `NumPy` `Monte Carlo`

**Sürücü Dikkat Takip Sistemi** · `DikkatTakip`
MediaPipe Face Mesh ile gerçek zamanlı yüz noktası takibi yaparak baş eğimi ve
göz kapanma oranını ölçen, eşik aşıldığında sesli alarm veren dikkat dağınıklığı
tespit sistemi. `Python` `OpenCV` `MediaPipe` `pygame`

**Weather MCP Server** · `Weather-MCP`
Model Context Protocol sunucusu: dil modellerinin koordinat bazlı anlık hava
durumu verisine erişmesini sağlayan FastMCP tabanlı araç. Open-Meteo API
entegrasyonu, Smithery ile dağıtım. `Python` `FastMCP` `MCP` `REST API`

**Joystick Kontrollü Step Motor Sürücüsü** · `joystick-motor`
İki eksenli analog joystick ile iki step motorun bağımsız hız ve yön kontrolü.
Ölü bölge filtresi ve darbe aralığı modülasyonuyla kademesiz hız ayarı.
`Arduino` `C++` `Step motor` `Gömülü sistemler`

**OmniVoice AI** · `OmniVoice-AI`
Çağrı merkezi yönetim platformu: çağrı kayıtları, transkript yönetimi, bilgi
bankası makaleleri ve analitik panosu. ActionCable ile gerçek zamanlı çağrı
merkezi kanalı, Docker ve GitHub Actions ile CI. `Ruby on Rails` `PostgreSQL` `Docker`

**LUNO — Proje Yönetim Platformu** · [`sengka/LUNO`](https://github.com/sengka/LUNO) · ekip projesi
8 kişilik ekipte FastAPI tabanlı backend geliştirdim: proje ve görev CRUD uçları,
proje üyesi yönetimi, görev atama, öncelik ve efor puanı desteği, Kanban panosu,
takvim ve Gantt şeması API'leri. Ayrıca görev gecikme riski seviyelerini
hesaplayan ve bir üyenin kapasitesi aşıldığında atamayı uyaran risk katmanını
yazdım. Scrum ile bir haftalık sprintler, PR tabanlı inceleme akışı.
`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `REST API`

**Domates Yaprak Hastalığı Sınıflandırma** · `TomatoYZ`
PlantVillage veri kümesi üzerinde domates yapraklarındaki bakteriyel leke, erken
yanıklık ve diğer hastalıkların görüntüden sınıflandırılması.
`Python` `Derin öğrenme` `Görüntü sınıflandırma`

---

### Kullandığım teknolojiler

**Diller** Python · C/C++ · Ruby · TypeScript · JavaScript · SQL

**Yapay zeka ve görü** PyTorch · Ultralytics YOLO · OpenCV · MediaPipe · NumPy

**Gömülü ve donanım** Arduino · Step motor sürücüleri · Autodesk Fusion · 3B baskı

**Web ve backend** Ruby on Rails · FastAPI · React · Next.js · PostgreSQL

**Araçlar** Git · Docker · GitHub Actions · Linux · Minitest / pytest

---

### İletişim

[LinkedIn](https://www.linkedin.com/in/emre-kaan-%C5%9Fensoy-031126295) · Samsun, Türkiye
