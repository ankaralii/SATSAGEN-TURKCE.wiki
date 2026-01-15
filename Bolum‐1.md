# Bölüm 1: Kurulum ve Hazırlık

Bu bölümde, SATSAGEN yazılımını bilgisayarımıza kuracak, Adalm Pluto (veya Pluto+) donanımını hazırlayacak ve güvenli bir test ortamı için kritik yapılandırmaları gerçekleştireceğiz.

## 1.1 Ön Gereksinimler


* [cite_start]**İşletim Sistemi:** Windows 7, 8, 10 veya 11 (64-bit önerilir).
* **Donanım:** Analog Devices ADALM-PLUTO veya uyumlu bir SDR donanımı (HackRF, RTL-SDR vb. desteklense de tam performans için Pluto önerilir).
* **Bağlantı:** Veri aktarım kalitesi yüksek bir USB kablosu.
* **Yazılım:** SATSAGEN'in son sürümü. İndirmek için: [SATSAGEN İndirme Sayfası](https://www.albfer.com/en/satsagen-news/)

---

## 1.2 Sürücü (Driver) Kurulumu

SATSAGEN'in donanım ile haberleşebilmesi için `libiio` tabanlı sürücülerin sistemde yüklü olması şarttır. Windows, cihazı otomatik tanısa bile tam fonksiyonellik için orijinal sürücüleri kurmalısınız.

1.  [cite_start]**İndirme:** `PlutoSDR-M2k-USB-Drivers.exe` dosyasını Analog Devices resmi sitesinden veya SATSAGEN indirme sayfasındaki bağlantıdan edinin.
2.  **Kurulum:** İndirdiğiniz dosyayı çalıştırın ve kurulumu tamamlayın.
3.  **Doğrulama:**
    * Pluto'yu bilgisayara bağlayın.
    * **Aygıt Yöneticisi**'ni açın.
    * "PlutoSDR" veya "Analog Devices SDR" ibaresinin sorunsuz göründüğünden emin olun.

---

## 1.3 Firmware Kontrolü ve Güncellemesi

[cite_start]SATSAGEN'in stabil çalışabilmesi için Adalm Pluto donanımının Firmware (Aygıt Yazılımı) sürümünün **0.31 veya daha yüksek** olması gerekmektedir.

### Firmware Sürümü Nasıl Kontrol Edilir?
1.  Pluto'yu bilgisayara bağlayın.
2.  Bilgisayarım içerisinde beliren `PlutoSDR` kitle depolama sürücüsüne girin.
3.  `info.html` dosyasını açarak sürüm numarasını kontrol edin.

### Güncelleme İşlemi (Eğer sürüm 0.31'den düşükse):
1.  Analog Devices GitHub sayfasından en güncel `pluto.frm` dosyasını indirin.
2.  Bu dosyayı kopyalayıp, PlutoSDR sürücüsünün içine yapıştırın.
3.  Sürücüyü "Güvenle Kaldır" diyerek çıkarın (Fiziksel bağlantıyı kesmeyin).
4.  Pluto üzerindeki LED ("LED 1") hızlıca yanıp sönmeye başlayacaktır. Yaklaşık 3-4 dakika bekleyin. LED sabitlendiğinde işlem tamamdır.

---

## 1.4 SATSAGEN Kurulumu ve Frekans Genişletme

SATSAGEN genellikle kurulum gerektirmeyen bir yapıda gelir veya basit bir installer sunar.

### İlk Açılış ve Kritik Uyarı
Programı ilk kez çalıştırdığınızda SATSAGEN donanımınızı tarar ve çok önemli bir işlem gerçekleştirmek ister:

> [cite_start]**UYARI:** Uygulama, Pluto cihazını 70 MHz - 6000 MHz aralığında kullanabilmek için gerekli olan frekans ve bant genişliği genişletme işlemini (Frequency Extension) otomatik olarak yapacaktır.

**Bu işlem teknik olarak ne yapar?**
Yazılım, Pluto'nun firmware'ini manipüle ederek içerisindeki **AD9363** alıcı-verici çipini, üst model olan **AD9364** gibi davranmaya zorlar. [cite_start]Bu sayede cihazın fabrika çıkışlı kısıtlamaları (325 MHz - 3.8 GHz) kaldırılarak **70 MHz - 6 GHz** bandına erişim açılır.

* Bu uyarıya onay verin.
* Cihaz kendini yeniden başlatabilir, bağlantı kısa süreliğine kopabilir. Bu normaldir.

---

## 1.5 Güvenlik ve Donanım Koruma

SATSAGEN, Pluto'yu bir laboratuvar cihazına dönüştürür ancak donanımsal koruma sağlamaz. Özellikle **Tracking Generator** (SNA) modunu kullanırken şu kurallara uymanız cihazınızın sağlığı için hayatidir:

1.  **Attenuator (Zayıflatıcı) Kullanımı:**
    * TX (Verici) ve RX (Alıcı) portlarını asla doğrudan kablo ile birbirine bağlamayın. Loopback testi için önlemlerinizi alın.
    * Araya mutlaka **en az 30dB Attenuator** koyun. Pluto'nun TX gücü, RX katındaki hassas LNA (Low Noise Amplifier) devrelerini yakabilir.

2.  **DC Bloklama:**
    * Aktif antenler veya bazı test devreleri hatta DC voltaj basabilir. Pluto girişlerinde DC koruması olsa da, harici bir **DC Block** kullanmak iyi bir mühendislik pratiğidir.

3.  **Empedans Uyumu:**
    * Pluto tam 50 Ohm çıkış vermeyebilir. [cite_start]Hassas ölçümler için giriş ve çıkışlarda 3dB veya 6dB'lik küçük zayıflatıcılar (pad) kullanmak, yansımaları (VSWR) sönümleyerek ölçüm doğruluğunu artırır.

---
*Bir sonraki bölümde, SATSAGEN arayüzünü tanıyacak ve ilk spektrum analizini yapacağız.*