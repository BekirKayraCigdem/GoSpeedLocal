# GoSpeedLocal 🚀

GoSpeedLocal, yerel ağınızda (LAN) veya test ortamlarında yüksek hızlarda (1 Gbps, 10 Gbps ve üzeri) doğru sonuçlar veren, Go (Golang) diliyle geliştirilmiş yüksek performanslı ve hafif bir ağ hız testi uygulamasıdır. 

Windows ortamında hiçbir ek bağımlılığa (ekstra kütüphane, DLL vb.) ihtiyaç duymadan, tek bir taşınabilir `.exe` dosyası olarak çalışacak şekilde tasarlanmıştır.

---

## ✨ Özellikler

* **Yüksek Performans & Düşük Genel Gider (Overhead):** TCP protokolü üzerinden ham veri transferi yaparak ağınızın gerçek limitlerini ölçer.
* **Disk Darboğazı Engelleme (RAM-Only):** Test sırasında disk okuma/yazma hızlarına takılmamak için veriler tamamen bellek (RAM) üzerinde oluşturulur ve tüketilir.
* **Çoklu Akış (Multi-Stream):** Varsayılan olarak 4 paralel TCP akışı (goroutine) kullanarak yüksek bant genişliklerini kolayca doyum noktasına ulaştırır.
* **Çift Yönlü Test:** İndirme (Download) ve Yükleme (Upload) testlerini ardışık olarak çalıştırır.
* **Kullanıcı Dostu CLI Arayüzü:** Renkli ve anlık güncellenen ilerleme çubuğu (progress bar) ile anlık hız göstergesi sunar.
* **Esnek Çalışma Modları:** 
  * *İnteraktif Mod:* Çift tıklayarak veya parametresiz çalıştırıldığında port ve IP bilgilerini sorar.
  * *Parametrik Mod:* Komut satırı bayrakları (flags) ile doğrudan çalıştırılarak otomatize edilebilir.
* **Kapanmayan Konsol Penceresi:** Windows üzerinde çift tıklama ile açıldığında, test bitiminde sonuçları okuyabilmeniz için hemen kapanmaz ve bir tuşa basmanızı bekler.

---

## 🛠️ Kurulum ve Derleme (Build)

Uygulamanın çalışması için Go SDK'sının sisteminizde kurulu olması yeterlidir.

### 1. Depoyu Klonlayın veya İndirin
```bash
git clone https://github.com/kullaniciadi/GoSpeedLocal.git
cd GoSpeedLocal
```

### 2. Derleme (Windows)
Windows ortamında en optimize ve en küçük boyutlu çalıştırılabilir dosyaları üretmek için aşağıdaki PowerShell komutlarını kullanabilirsiniz:

```powershell
# Sunucuyu derle (server.exe)
go build -ldflags "-s -w" -o server.exe ./server/main.go

# İstemciyi derle (speedtest.exe)
go build -ldflags "-s -w" -o speedtest.exe ./client/main.go
```
*Not: `-ldflags "-s -w"` parametresi dosya boyutunu küçültmek amacıyla debug sembollerini temizler.*

---

## 🚀 Kullanım

Uygulama iki bileşenden oluşur: **Sunucu (Server)** ve **İstemci (Client)**.

### 1. Sunucu (Server) Tarafını Başlatma

Sunucu, istemciden gelen hız testi taleplerini dinler ve veri transferini yönetir.

* **İnteraktif Başlatma:**
  ```powershell
  ./server.exe
  # Konsol sizden port numarası isteyecektir. 
  # Varsayılan port olan 5001'i kullanmak için direkt Enter'a basabilirsiniz.
  ```
* **Parametre ile Başlatma:**
  ```powershell
  ./server.exe -port 8080
  ```

---

### 2. İstemci (Client) Tarafını Başlatma

İstemci, sunucuya bağlanarak download ve upload testlerini gerçekleştirir.

* **İnteraktif Başlatma (Çift Tıklama veya Parametresiz):**
  ```powershell
  ./speedtest.exe
  # Konsol sizden sunucu adresi isteyecektir (Örn: 192.168.1.50:5001).
  # Lokal test için varsayılan olan 127.0.0.1:5001 değerini Enter ile onaylayabilirsiniz.
  ```
* **Parametre ile Başlatma (Gelişmiş Seçenekler):**
  ```powershell
  ./speedtest.exe -server 127.0.0.1:5001 -duration 10 -parallel 4
  ```

#### Kullanılabilir Parametreler:
| Parametre | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `-server` | Test yapılacak hedef sunucunun IP adresi ve Portu | `127.0.0.1:5001` |
| `-duration` | İndirme ve yükleme testlerinin saniye cinsinden süresi | `10` |
| `-parallel` | Kullanılacak paralel TCP akış (stream) sayısı | `4` |

---

## 📊 Örnek Ekran Çıktısı

```text
==================================================
        LOCAL SPEEDTEST (AĞ HIZ TESTİ)
 Hedef Sunucu : 127.0.0.1:5001
 Test Süresi  : 10 saniye
 Paralel Akış : 4 stream
==================================================

[Download Testi Başlıyor...]
Download   [=========================] 100% | Anlık Hız: 6580.60 Mbps

[Upload Testi Başlıyor...]
Upload     [=========================] 100% | Anlık Hız: 5444.03 Mbps

==================================================
                 TEST SONUÇLARI
 ORTALAMA DOWNLOAD HIZI : 6580.60 Mbps
 ORTALAMA UPLOAD HIZI   : 5444.03 Mbps
==================================================

Programdan çıkmak için Enter tuşuna basın...
```

---

## 🔒 Lisans
Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır. Dilediğiniz gibi kullanabilir, geliştirebilir veya paylaşabilirsiniz.
