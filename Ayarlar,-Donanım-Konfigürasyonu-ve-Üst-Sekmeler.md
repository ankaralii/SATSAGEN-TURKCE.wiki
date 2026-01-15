# Bölüm 2: Arayüz, Menüler ve Donanım Konfigürasyonu

SATSAGEN, standart bir SDR yazılımından ziyade, modüler bir RF analiz laboratuvarı olarak tasarlanmıştır. Programı verimli kullanmak için menü hiyerarşisini ve donanım tanımlama adımlarını doğru anlamak gerekir.

Bu bölümde; arayüz ayarlarından donanım seçimine, analiz araçlarından gizli panellere kadar her detayı inceleyeceğiz.

---

## 2.1 Üst Menü: Settings (Arayüz ve Erişim)
SATSAGEN'in ana ekranındaki `Settings` menüsü, ilk bakışta donanım ayarı gibi görünse de aslında **Görünüm ve Kaynak Yönetimi** ile ilgilidir. Donanım ayarlarına giden kapı da buradadır.

<img width="1010" height="744" alt="image" src="https://github.com/user-attachments/assets/7b6dd9c9-a0bf-42fe-b4b5-797869822f45" />

* **Lock compatible YAxis:** Birden fazla grafik penceresi açıksa, Y eksenlerini (dBm) birbirine kilitler. Karşılaştırmalı analiz için faydalıdır.
* **SA grid:** Spektrum ekranındaki ızgara çizgilerinin sıklığını ve görünümünü ayarlar.
* **SA resource monitor:** Bilgisayarın CPU ve RAM kullanımını gösteren küçük bir bilgi penceresi açar.
* **Stand-alone Waterfall Window:** Şelale grafiğini ana pencereden ayırıp (Undock) ikinci bir monitöre taşımanızı sağlar.
* **Device session/stored settings:** Cihaz ayarlarını oturum bazlı veya kalıcı olarak yönetmenizi sağlayan alt menülerdir.
* **More Settings... (Ctrl+S):**
    * **EN KRİTİK SEÇENEK:** Asıl donanım konfigürasyon penceresini (Hardware Setup) açan butondur. Cihaz seçimi buradan yapılır.

---

## 2.2 Donanım Konfigürasyonu (More Settings Penceresi)
`Settings -> More Settings...` yolunu izlediğinizde açılan bu pencere, SDR donanımının fiziksel parametrelerinin yönetildiği yerdir.

<img width="702" height="609" alt="image" src="https://github.com/user-attachments/assets/ff946f5f-2382-483b-9df7-385662aea2b3" />

### 1. Devices (Cihazlar) Sekmesi
* **Rx/Tx Device Model:** Kullandığınız donanımı buradan seçersiniz (Örn: `PLUTO +`).
* **Scan:** Listede cihaz görünmüyorsa donanımı yeniden tarar.
* **Frequency Reference:** Adalm Pluto için varsayılan **40000000 Hz** (40 MHz)'dir. Harici saat kaynağı kullanıyorsanız burayı güncelleyin.
* **XO Correction:** Donanımınızda frekans kayması (Drift) varsa, Hz cinsinden düzeltme değerini buraya girersiniz.
* **Connection string:** USB yerine Ethernet üzerinden bağlanıyorsanız IP adresini (örn: `ip:192.168.2.1`) buraya yazarsınız.

### 2. Device Options (Cihaz ve Performans Seçenekleri)
Bu sekme, donanımın USB haberleşme performansını ve içsel kalibrasyon rutinlerini yönetir.

* **Kernel Buffers Count:**
    * `libiio` sürücüsünün işletim sistemi çekirdeğinde (kernel) ayıracağı tampon bellek sayısını belirler.
    * *Mühendislik İpucu:* Eğer yüksek örnekleme hızlarında (High Sample Rate) çalışırken seste kesilmeler veya spektrumda donmalar yaşıyorsanız bu sayıyı artırın. Bu, gecikmeyi (latency) çok az artırır ancak akışı stabil hale getirir.
* **SA Harmonic Mode:**
    * SATSAGEN'in "Harmonik Tarama" (Scan menüsündeki 3rd/5th Harmonic) özelliklerinin donanımsal olarak düzgün çalışması için gereken temel ayarı aktif eder. Eğer harmonik analiz yapacaksanız bu kutucuğun işaretli olması önerilir.
* **Auto TX Calibration:**
    * **Çok Önemli:** Adalm Pluto'nun içindeki RF çipinin (AD936x), verici (TX) katındaki DC Offset ve I/Q Dengesizliğini (Imbalance) otomatik olarak sürekli kalibre etmesini sağlar.
    * *Öneri:* Temiz bir sinyal çıkışı için bu seçeneği **mutlaka açık (işaretli)** tutun. Kapatırsanız TX sinyalinizde istenmeyen "hayalet sinyaller" (LO Leakage) görebilirsiniz.

### 3. Channels Assignment (Kanal Atama)
* **RX/TX Channel:** Pluto'nun ana RX ve TX portlarını belirlersiniz.

### 4. SNA/VNA Mode (Test Konfigürasyonu ve Bağlantı Şeması)
SATSAGEN'in "Tracking Generator" özelliğinin çalışma topolojisini belirleyen sekmedir. Buradaki ayar, cihazın içindeki sinyal yollarının nasıl yönlendirileceğini seçer.

<img width="708" height="605" alt="image" src="https://github.com/user-attachments/assets/ae81f765-fff3-43ac-b41c-43828fa60282" />

* **Mode:**
    * **Single-channel (Tek Kanal):** Standart SATSAGEN kullanımıdır. Ekranda kırmızı yazı ile de belirtildiği gibi ("normal SATSAGEN SNA operations"), klasik **Spektrum Analizörü + Tracking Generator** operasyonu için bu mod seçili olmalıdır.
* **Bağlantı Diyagramı (Visual Wiring Guide):**
    * Sekmedeki şema, test edeceğiniz cihazı (DUT - Device Under Test) donanıma nasıl bağlamanız gerektiğini görsel olarak anlatır:
        * **TX1 Çıkışı:** Test sinyalini üretir -> DUT'un girişine bağlanır.
        * **RX1 Girişi:** DUT'tan geçen sinyali okur -> Analizöre geri döner.
    * *Mühendislik Notu:* Eğer **Two devices** veya farklı modlar seçilirse, SATSAGEN birden fazla Pluto'yu senkronize ederek (biri sadece verici, diğeri sadece alıcı gibi) daha karmaşık Vektör Ağ Analizi (VNA) senaryolarına izin verir. Ancak tek cihazlı standart kullanım için ayar her zaman **Single-channel** kalmalıdır.

### 5. Level Correction (Seviye Doğrusallaştırma ve Kalibrasyon)
SDR donanımları, frekans bandı boyunca mükemmel bir "Düzlük" (Flatness) sağlamaz. Örneğin; cihaz 100 MHz'de doğru ölçüm yaparken, 2 GHz'de 3dB eksik gösterebilir. Ayrıca araya bağladığınız kablolar ve zayıflatıcılar da sinyal seviyesini değiştirir.

Bu sekme, bu hataları matematiksel olarak düzelterek ekranda **Gerçek ve Mutlak (Absolute)** değerleri görmenizi sağlar.

<img width="705" height="611" alt="image" src="https://github.com/user-attachments/assets/48df3e72-9425-457a-9b3b-60e78f05007f" />

#### A. Dosya Tabanlı Kalibrasyon (File INI Correction)
Profesyonel bir sinyal jeneratörü veya güç metre referans alınarak oluşturulan kalibrasyon tabloları (`.ini` dosyaları) buradan yüklenir.
* **File INI TX/RX Correction:** Kalibrasyon dosyasının yolu.
* **TX Level Correction (Kutucuk):** İşaretlendiğinde, SATSAGEN verici (TX) çıkış gücünü dosyadan okuduğu değere göre anlık olarak düzeltir.
* **RX Level Correction SA/TSA:**
    * `SA` (Spectrum Analyzer): Canlı spektrum ekranındaki düzeltmeyi açar.
    * `TSA` (Trace Spectrum Analysis): Kaydedilen veya taranan veri üzerindeki düzeltmeyi açar.
* **Harmonic Level Correction:** Harmonik analiz modlarında da (3. ve 5. harmonik) düzeltme katsayılarını uygular.
* **INI Edit Tool:** Kendi kalibrasyon dosyanızı manuel olarak oluşturmak veya düzenlemek için basit bir editör açar.

#### B. Manuel Ofset Ayarları (Level Offset)
Kalibrasyon dosyanız olmasa bile, sistemdeki sabit kazanç veya kayıpları buradan elle girebilirsiniz.
* **TX / RX Level Offset:**
    * **Value (dB):** Eklenecek veya çıkarılacak miktar.
    * **Loss (Kayıp):** Eğer sisteminizde kablo veya zayıflatıcı (Attenuator) varsa bunu seçin. Yazılım, okuduğu değere bu kaybı **ekleyerek** (Compensate) size kaynağın gerçek gücünü gösterir.
    * **Gain (Kazanç):** Eğer sistemin ucuna bir LNA (Amplifikatör) bağladıysanız bunu seçin. Yazılım, ölçülen değerden bu kazancı **çıkararak** anten ucundaki gerçek sinyali gösterir.
* **2nd Channel Offsets:** Adalm Pluto'nun ikinci kanalını (RX2/TX2) kullanıyorsanız, o porta özel düzeltmeleri buradan yapabilirsiniz.
* **SA/TSA Sub. RX Gain:**
    * Bu seçenek işaretlendiğinde, yazılım ekrandaki dBm değerini hesaplarken SDR'ın kendi iç "RX Gain" ayarını matematikten çıkarır. Böylece anten girişindeki mutlak gücü (Absolute Power at Port) görmeye çalışırsınız.

### 6. EXT In/Out (Harici Giriş/Çıkış ve Senkronizasyon)
Bu sekme, SATSAGEN'in dış dünyadaki diğer test cihazları, güç kaynakları veya otomasyon yazılımları ile konuşmasını sağlar.

<img width="700" height="606" alt="image" src="https://github.com/user-attachments/assets/eab2294c-7389-4d2b-a962-6a53f63df69b" />

#### A. Harici Tetikleme ve Senkronizasyon (Sync/Trigger)
* **COM Port:** Harici bir donanım (örneğin bir Gürültü Kaynağı anahtarı veya Arduino tabanlı bir tetikleyici) kullanacaksanız, bağlı olduğu seri portu buradan seçersiniz.
* **Sync Out:**
    * SATSAGEN her tarama (Sweep) başlattığında, seçilen COM portunun **RTS** pinini tetikler.
    * *Kullanım:* Bu sinyali bir Osiloskobun "Ext Trigger" girişine bağlayarak, RF taraması ile osiloskop ekranını senkronize edebilirsiniz.
* **Trigger In:**
    * SATSAGEN'in tarama yapmak için dışarıdan bir sinyal beklemesini sağlar.

#### B. Otomasyon ve Uzaktan Kontrol (CMD Server)
* **CMD Server (TCP Port):**
    * **Enable:** Bu kutucuğu işaretlediğinizde, SATSAGEN arka planda bir TCP Sunucusu (varsayılan port: **6570**) başlatır.
    * *Mühendislik Gücü:* Bu özellik sayesinde Python, MATLAB veya C# ile yazdığınız kendi scriptlerinizden SATSAGEN'e bağlanıp komut gönderebilir, frekansı değiştirebilir veya ölçüm verisini çekebilirsiniz.

#### C. Gürültü Figür Analizi (NF/G Analyzer)
* **Noise Source Power Interface:**
    * Bir LNA'nın gürültü figürünü ölçerken kullanılan "Noise Source" (Gürültü Kaynağı) cihazının (örneğin HP 346B) beslemesini (28V) açıp kapatmak için kullanılan arayüzdür.
    * SATSAGEN, ölçüm sırasında bu kaynağı otomatik olarak saniyede binlerce kez açıp kapatarak (Y-Factor Method) hassas ölçüm yapar.

### 7. Computations (Hesaplama ve İleri Analiz Modülleri)
Bu sekme, SDR'dan gelen ham veriyi işleyerek anlamlı mühendislik birimlerine (Volt/metre veya Noise Figure) dönüştüren matematiksel modelleri yapılandırır.

<img width="701" height="613" alt="image" src="https://github.com/user-attachments/assets/0c132647-10a6-446e-9645-feac840c5d9b" />

#### A. Irradiance (Işıma / Alan Şiddeti Ölçümü)
Ortamdaki elektromanyetik alan şiddetini ($V/m$ veya $W/m^2$) ölçmek için kullanılır.
* **Antenna / Cable / Correction Model:**
    * Spektrumdaki dBm değeri, havada ne kadar enerji olduğunu tek başına söyleyemez. Anteninizin kazancını (Antenna Factor) ve kablo kaybını frekansa bağlı olarak hesaba katmanız gerekir.
    * Buradan, kullandığınız anten ve kablo için önceden hazırladığınız `.csv` karakterizasyon dosyalarını seçersiniz.
* **Input Offset:** Sisteme sabit bir dB ofseti eklemek için kullanılır.
* **Totals log update rate:** Alan şiddeti loglarının kaç saniyede bir güncelleneceğini belirler.

#### B. Noise-Gain Analyzer (Gürültü Figürü ve Kazanç Analizi)
Bir LNA veya RF sistemin "Noise Figure" (NF) değerini ölçmek için kullanılan **Y-Factor** yönteminin konfigürasyonudur. Bu, SATSAGEN'in en ileri seviye özelliğidir.
* **File ENR INI:**
    * Ölçümde kullanılan "Gürültü Kaynağı"nın (Noise Source - örn: HP 346B) frekansa göre **ENR (Excess Noise Ratio)** değerlerini içeren kalibrasyon dosyasıdır. Doğru ölçüm için şarttır.
* **Samples (Manual/Auto):** Gürültü ölçümü istatistiksel bir süreçtir. Burada kaç örneğin ortalamasının alınacağını belirlersiniz (Yüksek sayı = Daha yavaş ama kararlı ölçüm).
* **NS ON/OFF time delay:** Gürültü kaynağının açılıp kapanma süresine (Settling time) göre sisteme bekleme süresi tanır.
* **Ambient temperature (T cold compensation):**
    * Gürültü ölçümü termodinamik bir süreçtir. Ortam sıcaklığını (Kelvin veya Celcius) doğru girmek, özellikle düşük gürültülü amplifikatörlerde (LNA) hatayı minimize eder.
* **Loss 1 / Loss 2 (De-embedding - Düzlem Kaydırma):**
    * **Loss 1:** Gürültü kaynağı ile DUT (Test edilen cihaz) arasındaki konnektör kaybı.
    * **Loss 2:** DUT ile SDR arasındaki kablo kaybı.
    * *Mühendislik Notu:* Bu şemadaki değerleri girmek, ölçüm düzlemini (Reference Plane) cihazın tam giriş/çıkış bacaklarına taşımanızı sağlar.

### 8. Appearance (Görünüm ve Performans Ayarları)
Bu sekme, hem çalışma alanınızın ergonomisini (renkler, fontlar) hem de spektrum grafiğinin çizim performansını optimize etmenizi sağlar.

<img width="701" height="608" alt="image" src="https://github.com/user-attachments/assets/767f8877-074e-4019-89a6-d1cc8dc5e76f" />

#### A. Renk Yönetimi (Trace Colors)
Ekranda aynı anda birden fazla sinyal izi (Trace) olduğunda karışıklığı önlemek için renk kodlaması hayati önem taşır.
* **SA Line / Min Hold / Max Hold:** Canlı sinyal, en düşük ve en yüksek tepe değerleri için renk atamaları.
* **Active / Old / Copy Scan Trace:** Kaydedilmiş veya dondurulmuş (Frozen) sinyalleri, canlı sinyalden ayırmak için farklı renkler seçebilirsiniz.
* **2nd / 3rd Traces:** Harmonik analiz modlarında (3. ve 5. harmonik) ekrana gelen ikincil grafiklerin renkleri.
* **White background color combination:** Varsayılan "Karanlık Mod" (Dark Mode) yerine, çıktısını almak için uygun olan "Beyaz Arka Plan" moduna geçer.

#### B. Izgara ve Eksen Ayarları (SA Grid)
* **Frequency grid divisions:**
    * `Auto`: Yazılım, frekans aralığına (Span) göre dikey çizgileri otomatik belirler.
    * `Ten divisions`: Ekranı her zaman standart 10 kareye böler (Mühendislik standardı).
* **X Axis scale precision:** Frekans eksenindeki sayıların virgülden sonra kaç hane (Hassasiyet) gösterileceğini ayarlar.

#### C. Waterfall Çözünürlüğü (Kritik Performans Ayarı)
Şelale grafiğinin ne kadar detaylı ve ne kadar "geçmişe dönük" olacağını belirler.
* **Time Samples:** Şelalenin dikey uzunluğu (Tarihçe). Bu değeri artırmak (örn: 1024), sinyalin daha uzun süreli geçmişini ekranda tutar ancak RAM kullanımını artırır.
* **Data Samples:** Yatay çözünürlük. Bu değer FFT boyutuna yakın olmalıdır. Düşük tutulursa grafik "piksel piksel" görünür, çok yüksek tutulursa işlemciyi yorar.
* *Not:* Ekranda gördüğünüz "Requires 24 MB of memory" uyarısı, seçtiğiniz ayarın ne kadar bellek tüketeceğini hesaplar.

#### D. Kontrol ve Jestler
* **Gesture enabled:** Grafik üzerinde fare hareketleriyle (sürükle-bırak) Zoom ve Pan yapmayı açar.
* **Toolbar type:** Alt araç çubuğunun pencereye gömülü mü (Inside) yoksa yüzer (Floating) mi olacağını seçersiniz.

### 9. Extra (Performans, Otomasyon ve Sistem Ayarları)
Bu sekme, SATSAGEN'in işlemci (CPU) kullanım stratejisini, veri formatlarını ve otomatik başlatma senaryolarını yapılandırır.

<img width="700" height="612" alt="image" src="https://github.com/user-attachments/assets/8c5441e5-c628-4656-8376-56b351b5e654" />

#### A. Zamanlama ve İşlemci Yönetimi (SA timing and process)
Yazılımın yüksek veri akışını nasıl işleyeceğini belirler.
* **Multithreading (Çoklu İş Parçacığı):**
    * **ÖNERİ:** Bu kutucuğu mutlaka işaretli tutun. SATSAGEN'in çok çekirdekli işlemcileri kullanarak USB'den gelen yoğun veri paketlerini (Samples) arayüz donmadan işlemesini sağlar.
* **Max instant bandwidth:** Cihazın işleyeceği maksimum bant genişliğini sınırlar. `Device MAX` konumunda bırakarak Pluto'nun tüm kapasitesini kullanabilirsiniz.
* **SA Max FFT Size:** Spektrum analizinde kullanılabilecek en yüksek FFT (Fast Fourier Transform) boyutunu belirler (Örn: 65536). Çok yüksek çözünürlük isteyenler bu limiti artırabilir.

#### B. Çeşitli Ayarlar (Miscellaneous)
* **Debug level:** Yazılım hata verirse, log dosyasına ne kadar detay yazılacağını seçersiniz (`Info`, `Warning`, `Error`).
* **ScreenShot on spacebar:** Boşluk tuşuna basarak hızlıca ekran görüntüsü almanızı sağlar.
* **Exported data decimal separator:**
    * **KRİTİK:** Verileri `.csv` olarak dışarı aktarıp MATLAB veya Excel'de işleyecekseniz, ondalık ayırıcıyı (`.` veya `,`) bölge ayarlarınıza uygun seçmelisiniz. Aksi takdirde sayıları metin olarak algılayabilirler.

#### C. Başlangıç Otomasyonu (Autostart)
SATSAGEN'i "Headless" (Ekransız) veya otomatik başlayan bir sistemde kullanacaksanız bu ayarlar hayat kurtarır.
* **Power ON:** Program açılır açılmaz cihazı başlatır (`Start` butonuna basmış gibi).
* **SA / SNA / Generator:** Programın hangi modda (Analizör, Test Cihazı veya Jeneratör) açılacağını belirler.
* *Kullanım Senaryosu:* Bir roket fırlatma sahasında, bilgisayar açıldığında SATSAGEN'in otomatik olarak "Spectrum Analyzer" modunda başlayıp kayda girmesini sağlayabilirsiniz.

#### D. Sürücü ve Firmware Yamaları (libiio / Custom firmware)
* **Fix iio_channel_attr...:** Nadir durumlarda, bazı `libiio` sürücü sürümlerindeki veri tipi uyuşmazlığını düzeltmek için kullanılan bir yamadır. Standart kullanımda kapalı kalabilir.

### 10. Logs/Export (Kayıt Tutma ve Otomatik Raporlama)
Bu sekme, uzun süreli ve gözetimsiz (Unattended) ölçümler için hayati önem taşır. Belirli sinyalleri yakaladığınızda sistemin otomatik olarak kanıt toplamasını sağlar.

<img width="703" height="608" alt="image" src="https://github.com/user-attachments/assets/0349d6f5-90ce-422d-8625-e764ae7bf07a" />

#### A. İşaretleyici Logları (Markers Logs)
Spektrumdaki tepe noktalarını (Markers) anlık olarak bir metin dosyasına yazar.
* **File log SA/TSA markers:**
    * Canlı (SA) veya kayıtlı (TSA) sinyaller üzerindeki işaretçi verilerinin kaydedileceği `.txt` veya `.csv` dosyasının yolu.
* **Active log SA markers:**
    * Bu kutucuk işaretlendiğinde, sistem saniyede yüzlerce satır veri yazmaya başlar (Frekans, Güç, Zaman Damgası).
    * *Kullanım Senaryosu:* Bir sinyalin gün içindeki güç değişimini veya kesintilerini analiz etmek için kullanılır.

#### B. Otomatik Dışa Aktarım (Auto Export SA data)
Sinyal yakalandığında veya belirli aralıklarla otomatik kayıt yapar.
* **Destination path:** Ekran görüntülerinin ve verilerin kaydedileceği klasör.
* **Timer (Zamanlayıcı):** Her X saniyede bir (Örn: 60 sn) otomatik kayıt alır.
* **Triggers & Min interval:**
    * `Triggers` seçilirse, sadece **Trigger** (Tetikleyici) eşiğini geçen bir sinyal olduğunda kayıt alır.
    * `Min interval`, diski doldurmamak için iki kayıt arasına minimum bekleme süresi koyar.
* **Screenshots (Ekran Görüntüleri):**
    * `Spectrum`, `Waterfall` veya `Persistent phosphor` ekranlarının anlık görüntüsünü resim dosyası olarak kaydeder.
    * *Mühendislik Gücü:* Gece boyu çalıştırıp sabah klasöre baktığınızda, sadece sinyal aktivitesi olan anların fotoğraflarını görürsünüz.

#### C. Disk Güvenliği (Settings)
* **Min disk free space:**
    * Uzun süreli loglama yaparken diskin tamamen dolup işletim sistemini kilitlemesini önler.
    * Varsayılan `%10` doluluk oranına ulaşıldığında SATSAGEN kaydı otomatik durdurur.

### 11. GPS (Konum Doğrulama ve Geotagging)
Bu sekme, SATSAGEN yazılımının coğrafi konum verisini nereden alacağını belirler.

<img width="706" height="607" alt="image" src="https://github.com/user-attachments/assets/b7d5f3c3-b389-4a38-b750-bf09e3fac84d" />

> **Mühendislik Uyarısı:** Burası Adalm Pluto ile "GPS Sinyali Basmak" (Simülasyon) için kullanılan yer **DEĞİLDİR**. O işlem için ana ekrandaki "GPS Panel" kullanılır.
> Bu sekme, saha ölçümlerinde spektrum verisine **konum etiketi (Geotag)** eklemek için bilgisayara bağlanan *gerçek* bir GPS alıcısını (Örn: USB U-Blox Dongle) yapılandırmak içindir.

#### A. GPS Donanım Ayarı (GPS Device)
* **Mode/Model:** Bilgisayara bağlı fiziksel GPS alıcısının protokolünü seçersiniz (Genellikle `NMEA` veya `U-Blox`).
* **COM Port:** GPS alıcısının bağlı olduğu sanal seri port numarası.
* **Use HW Flow Control:** Yüksek hızlı veri aktarımında veri kaybını önlemek için donanımsal akış denetimini açar (U-Blox çipler için önerilir).

#### B. Varsayılan Koordinatlar (Default Coordinates)
Eğer fiziksel bir GPS alıcınız yoksa ancak ölçümlerinizin belirli bir konumda yapılmış gibi görünmesini istiyorsanız, laboratuvarınızın koordinatlarını buraya manuel girebilirsiniz.
* **Latitude (Enlem) / Longitude (Boylam):** Küresel konum bilgileri.
* **AMSL (Above Mean Sea Level):** Deniz seviyesinden yükseklik.
---

## 2.3 Üst Menü Grubu (Stratejik Kontroller)

Ekranın en üstündeki diğer menüler, cihazın davranışını belirleyen ana komutları içerir.

### File (Dosya)
* **Open / Save TSA scan:** Ölçüm verilerini (Trace) kaydeder ve yükler.
* **Save Image:** Ekran görüntüsü alır.
* **Export:** Veriyi MATLAB/Excel formatında dışa aktarır.
* **Calibration Data:** Kalibrasyon dosyalarını yönetir.

## 2.2 Üst Menü: View (Görünüm ve Paneller)

Bu menü, SATSAGEN arayüzündeki pencerelerin görünürlüğünü yönetir.
> **Önemli Not:** Menüdeki bazı seçeneklerin (örneğin `GPS Panel` veya `Smith Chart`) **gri (pasif)** olduğunu görebilirsiniz. Bu bir hata değildir. SATSAGEN, o anki çalışma modunuza (Run Mode) uygun olmayan panelleri otomatik olarak kilitler. İlgili mod seçildiğinde bu seçenekler aktif hale gelecektir.

<img width="416" height="410" alt="image" src="https://github.com/user-attachments/assets/f1e4c8d5-d615-4e38-9fb5-ce3bf13b5b48" />

* **Right Panel:** Ekranın sağ tarafındaki ana kontrol panelini (Frekans, Gain vb.) gösterir/gizler. Ekran alanını grafiğe bırakmak için kapatılabilir.
* **Power Meter Panel:**
    * Cihaz `Run -> Power` moduna alındığında aktifleşir. Sadece sayısal güç değerlerini gösteren sade bir pencere açar.
* **EXT modulation panel:** Harici bir kaynaktan modülasyon verisi alınıyorsa kullanılır.
* **Open Terminal / Open GPIB Terminal:**
    * Cihaza doğrudan metin tabanlı komutlar (SCPI benzeri) göndermek veya eski tip laboratuvar otomasyon sistemlerine entegre etmek için komut satırı pencerelerini açar.
* **CW K Panel:** CW (Sürekli Dalga) manipülasyonu için özel panel (Mors veya basit anahtarlama testleri için).
* **GPS Panel:**
    * **GNSS Simülasyonu** için en kritik paneldir. Cihaz uygun moda alındığında buradan açılarak uydu senaryoları yüklenir.
* **Waterfall:**
    * Spektrumun altında akan zaman-frekans grafiğini (Şelale) açar. Sinyal takibi için mutlaka açık olması önerilir.
* **Digital Phosphor Display:**
    * Analog osiloskop ekranını taklit eder. Sinyal yoğunluğuna göre parlaklık değişir; gürültü içine gizlenmiş sinyalleri yakalamak için harikadır.
* **Status Display:** Pencerenin en altındaki bilgi çubuğunu (FPS, Sıcaklık vb.) gösterir/gizler.
* **Smith Chart:**
    * Sadece `Run -> SNA` (Ağ Analizörü) modunda aktifleşir. Empedans uyumunu ve anten performansını Smith Diyagramı üzerinde gösterir.
* **Cumulative folding display:**
    * `Run -> SA cumulative folding` modu seçildiğinde aktifleşir. Zayıf ve periyodik sinyalleri üst üste bindirerek gösterir.
* **Radio Modulation Metering (ve LED Bars):**
    * AM/FM demodülasyonu yaparken ses seviyesini ve modülasyon derinliğini gösteren barları açar.
* **Zoom/Unzoom to the selected SA marker:**
    * Grafikte bir Marker (İşaretleyici) koyduğunuzda, tek tuşla o noktaya odaklanmanızı (Span'i daraltmanızı) sağlar.
* **Open Trace Log:**
    * Yazılımın arka planda ürettiği hata ve durum mesajlarını (Log) gösteren pencereyi açar. Sorun giderme için ilk bakılacak yerdir.

## 2.3 Üst Menü: Run (Çalıştırma Modları ve Durum Yönetimi)

`Run` menüsü, SATSAGEN'in "Motorunu" ve o anki kimliğini belirler. Burası cihazın çalışma modunu değiştirdiğiniz ana şalterdir.

> **Mühendislik Notu (State Machine):** Görselde olduğu gibi, bazı modların **gri (pasif)** olduğunu ve birinin yanında **tik işareti** olduğunu görebilirsiniz. SATSAGEN, aynı anda hem "Spektrum Analizörü" hem de "Güç Ölçer" olamaz. Bir mod aktifken (örneğin `Power`), sistem diğer çakışan modları kilitler. Farklı bir moda geçmek için genellikle mevcut işlemi durdurmanız veya seçimi kaldırmanız gerekir.

*(Buraya image_971deb.png ekleyin)*

* **Power (Güç Ölçer):**
    * Cihazı basit bir **RF Güç Metre** moduna sokar.
    * *Kullanım:* Spektral dağılımla ilgilenmeyip, sadece "Kablodan kaç dBm geliyor?" sorusuna yanıt aradığınızda bu modu seçin. İşlemciyi en az yoran moddur.
* **Spectrum Analyzer:**
    * Yazılımın varsayılan modudur. Cihaz sadece **Alıcı (RX)** olarak çalışır, ortamı dinler ve frekans spektrumunu çizer.
* **SNA (Scalar Network Analyzer):**
    * **Tracking Generator Modu:** Cihazı Skaler Ağ Analizörü moduna geçirir. Filtre (Bode Plot) ve Anten (SWR) testleri için bu mod seçilmelidir.
* **Sweeper:**
    * Cihazı sadece **Sinyal Süpürücü (RF Sweeper)** olarak çalıştırır. Belirlenen aralığı tarayarak sinyal basar, analiz yapmaz.
* **Generator:**
    * Cihazı sabit frekanslı bir **Sinyal Jeneratörü (CW)** olarak başlatır.
* **SA cumulative folding:**
    * **İstifleme Modu:** Çok zayıf ve periyodik sinyalleri (örn: Pulsar veya derin uzay sinyalleri) üst üste bindirip toplayarak gürültüden arındırmak için kullanılan özel bir DSP modudur.
* **FM / AM Modulation Metering Calibration:**
    * Radyo sinyallerinin modülasyon derinliğini (Deviation/Depth) ölçen modülün kalibrasyon menüleridir. (Genellikle cihaz çalışırken aktif olurlar).

### Tools (Araçlar)
* **-40dB calibration parameters:** Düşük sinyal hassasiyeti ayarları.
* **RX/TX Device Balance:** I/Q dengesizliğini düzelterek hayalet sinyalleri (Image) yok eder.

### Scan (Tarama Tipi)
* **Fundamental:** Standart tarama modu.
* **Harmonic 3rd / 5th:** Harmonik analiz modu.
* **RX/TX Offset:** Transverter kullananlar için frekans öteleme.

### Computation (Hesaplama)
* **Irradiance:** Elektrik alan şiddeti hesabı.
* **NF/G Analyzer:** Gürültü Figürünü (Noise Figure) ölçen modül.

---

## 2.4 Sağ Kontrol Paneli

Cihazı yönettiğiniz üç ana bloktan oluşur.

<img width="408" height="702" alt="image" src="https://github.com/user-attachments/assets/e055d017-e3d1-4c42-9e8c-9c799d585400" />

* **Spectrum Analyzer:** Dinleme modunda Frekans, Span ve Gain ayarları.
* **Spectrum Analyzer w/Tracking (SNA):** Tracking Generator modunda Başlangıç/Bitiş frekansı ve TX Güç ayarları.
    * *İpucu:* `Calib. Req. 0dB` butonu ile kablo kayıplarını sıfırlarsınız (Normalize).
* **Generator:** Sinyal jeneratörü modunda frekans ve modülasyon ayarları.

---

## 2.5 Alt Analiz Paneli

Gelen ham RF verisinin nasıl işleneceğini belirleyen paneldir.

<img width="1011" height="232" alt="image" src="https://github.com/user-attachments/assets/f0ac86b8-c3eb-4f92-b527-209d481647a5" />

## 2.5 Alt Analiz Paneli (Sinyal İşleme ve Görüntüleme)

Spektrum grafiğinin hemen altında yer alan sekmeler, ham RF sinyalinin nasıl işleneceğini, filtreleneceğini ve görselleştirileceğini belirleyen DSP (Digital Signal Processing) merkezidir.

<img width="1502" height="228" alt="image" src="https://github.com/user-attachments/assets/4834531b-8afa-423d-97b2-8f09c80aa047" />


### 1. DPD (Digital Phosphor Display - Dijital Fosfor Ekran)

> **Mühendislik Uyarısı (Terim Karmaşası):** RF mühendisliğinde "DPD" kısaltması genellikle *Digital Pre-Distortion* (Amplifikatör Lineerleştirme) için kullanılır. Ancak SATSAGEN arayüzünde bu sekme, eski tip analog osiloskopların ekran teknolojisini taklit eden **Digital Phosphor Display** özelliğini kontrol eder.

Bu özellik, spektrum analizörüne bir "Hafıza" ve "Derinlik" kazandırır.

* **Digital Phosphor Display (Kutu):**
    * Bu kutucuk aktif edildiğinde, ekrandaki sinyaller hemen kaybolmaz; yavaşça sönümlenir.
    * **Ne işe yarar?** Sürekli değişen bir sinyal ortamında, gözden kaçabilecek çok hızlı anlık sinyalleri (Transients) veya gürültü içine gizlenmiş zayıf sinyalleri yakalamayı sağlar.
    * Sık tekrarlanan sinyaller "Kırmızı/Sıcak", nadir gelen sinyaller "Mavi/Soğuk" renklerle gösterilerek bir **Isı Haritası (Heatmap)** oluşturulur.
* **Amp Samples (Genlik Örnekleri):**
    * Fosfor etkisinin yoğunluğunu belirler. Bu değeri artırmak, sinyallerin ekranda "yanma" süresini ve parlaklığını artırır.
* **Max Data Samples:**
    * Fosfor ekranının yatay çözünürlüğünü belirler (Örn: 1024).

---

### 2. SA Filters/Trace Types (Filtreleme ve İz Tipleri)
SDR'dan gelen ham I/Q verisinin ekrana yansıtılmadan önce hangi dijital filtrelerden geçirileceğini belirler.

#### A. Video Filtre Ayarları (VFilter)
* **VFilter Type (Filtre Tipi):**
    * `Normal`: Ham veriyi doğrudan çizer. Gürültülüdür (kılçıklı yapı) ama anlık değişimleri en hızlı gösteren moddur.
    * `Average`: Ardışık taramaların matematiksel ortalamasını alır. Gürültü tabanını (Noise Floor) pürüzsüzleştirir, sabit sinyalleri ortaya çıkarır.
    * `PeakHold`: Her frekans noktası için ölçülen **en yüksek** değeri ekranda tutar. Kesintili (Burst) sinyalleri yakalamak için kullanılır.
    * `MinHold`: Her nokta için ölçülen **en düşük** değeri tutar.
* **VFilter/cycle (Döngü Sayısı):**
    * Soldaki yeşil düğme, `Average` modunda kaç taramanın ortalamasının alınacağını seçer.

#### B. Özel İşleme Anahtarları
* **LO F (Local Oscillator Filter):**
    * **ÖNERİ:** Açık tutun. Merkez frekanstaki DC Offset (LO Leakage) dikenini filtreler.
* **E F (Enhanced Filter):** Gelişmiş ayrıştırma filtresi (SNR iyileştirme).
* **MinHold / MaxHold:** Ana grafiğin arkasına referans çizgileri ekler.
* **PM (Power Mean):** Güç ortalaması alarak ölçümü kararlı hale getirir.
* **Fast-Cycle:** Grafiksel süslemeleri kısarak tarama hızını (Sweep Speed) artırır.

---

### 3. Triggers (Tetikleyiciler)
Bu sekme, taramanın (Sweep) ne zaman başlatılacağını belirler. Özellikle anlık (Burst) sinyalleri yakalamak için kullanılır.


#### A. Tetikleme Kaynakları
* **Video:** Spektrumdaki sinyal genliği, belirlenen eşiği (Level) geçtiğinde tarama yapar. Telsiz mandallamalarını yakalamak için idealdir.
* **Line:** Taramayı şebeke frekansına (50Hz) senkronize eder (Hum gürültüsü tespiti için).
* **Ext:** Harici GPIO pininden gelen darbeye göre tetiklenir.

#### B. Ayarlar
* **Level:** Tetikleme için gereken dBm eşiği.
* **Range:** Histerezis aralığı (Hatalı/titrek tetiklemeyi önlemek için).

---

### 4. Waterfall (Şelale / Spektrogram)
Zaman-Frekans-Güç ilişkisini gösteren "Isı Haritası"nın kontrol merkezidir.

* **ON / Stand-alone:** Şelaleyi açar veya ayrı pencereye taşır.
* **Min / Max (Renk Haritası):** **En Kritik Ayar.**
    * `Min`: Gürültü tabanına (örn: -110 dBm) ayarlanmalı.
    * `Max`: En güçlü sinyale (örn: -40 dBm) ayarlanmalı.
    * *Mühendislik Notu:* Bu ayar ekranın kontrastını belirler. Ekran çok beyazsa Min'i, çok siyahsa Max'ı ayarlayın.
* **Res Adapt:** Açık tutulmalıdır. Pencere boyutu değişince çözünürlüğü optimize eder.

---

### 5. MKR Monitor (Sesli Sinyal Takibi)
Sinyal gücünü sesli bir tona dönüştürür. "Eyes-free" (Ekrana bakmadan) çalışma imkanı sağlar.

* **Type:** `Magnitude` (Güç) veya `Frequency` (Frekans) takibi.
* **Min / Max Thresholds:** Sesin hangi dBm aralığında değişeceğini belirler.
* **Steady:**
    * İşaretli değilse: Kesikli "Bip" sesi (Geiger sayacı/Park sensörü gibi).
    * İşaretliyse: Sürekli değişen ton (Pitch).
* **Kullanım Senaryosu:** Anteni manuel yönlendirirken (örn: Roket/İHA ararken) ekrana bakmadan en yüksek sinyali bulmak için kullanılır.

---

### 6. Radio (Demodülasyon ve Dinleme)
SATSAGEN'i bir radyo alıcısına dönüştürür.

* **Mode:** `FM` (Telsiz), `WFM` (Radyo), `AM` (Hava bandı), `USB/LSB` (SSB).
* **IF BW (Bant Genişliği):** Dinleme penceresinin genişliği (Telsiz için ~12kHz, Müzik için ~150kHz).
* **Squelch:** Sinyal yokken hışırtıyı susturan gürültü kilidi.

---

### 7. Time Domain ve TSA RBW (Zaman Bölgesi)
Cihazı bir RF Osiloskobuna dönüştürür (Zero Span).


* **Type (Power vs. time):** Merkez frekanstaki sinyalin gücünün zamana göre değişimini gösterir. Darbe (Pulse) sürelerini ölçmek için kullanılır.
* **IF Decimation:** Zaman çözünürlüğünü ayarlar (Veri seyreltme oranı).

---

### 8. Grid (Görsel Referanslar)
Spektrum arka planındaki çizgileri yönetir.


* **V Lines / H Lines:** Dikey (Frekans) ve Yatay (dBm) çizgileri açar/kapatır.
* **Dots:** Çizgileri noktalı hale getirerek sinyal izinin (Trace) daha net görünmesini sağlar.

---

## 2.6 Alt Araç Çubuğu: İşaretleyiciler ve Sistem Kontrolleri

Ekranın en altındaki ana komuta merkezidir.

### 1. İşaretleyici (Marker) Yönetimi (Üst Satır)
* **PeakTH:** Otomatik tepe bulma eşiği (Gürültünün üzerindeki değer).
* **PeakA / PeakH:** Yeni tepe ekle / En yüksek tepeye git.
* **Tracker:** Hareketli sinyalleri (frekansı kayan) otomatik takip eder.
* **CF (Center Freq):** İşaretlenen frekansı merkeze alır.

### 2. Güç ve Görüntü Kontrolleri (Alt Satır)
* **Power (Yeşil Buton):** Cihazı başlatır/durdurur (Ana Şalter).
* **YZoom:** dBm eksenini dikeyde yakınlaştırır.
* **Hold:** Ekranı dondurur.

### 3. Genişletilmiş Kontrol Paneli (SA & SNA Knobs)
Sağdaki küçük oka (`>`) tıklandığında açılan, frekans ve bant genişliği ayar panelidir. Cihazı "Sürdüğünüz" yer burasıdır.

* **MHz (Merkez Frekans):** Cihazın dinlediği frekans.
* **Span:** Ekranda görünen frekans aralığı (Görüş açısı).
* **RBW (Resolution Bandwidth):** Frekans çözünürlüğü/keskinliği.
    * *Not:* Düşük RBW detayı artırır ama taramayı yavaşlatır.
* **RX Gain:** Alıcı kazancı (Amplifikasyon). Sinyali gürültüden kurtaracak kadar açılmalı, distorsiyona girmeden bırakılmalıdır.

## 2.7 Alt Çubuk (Sayfa 1)

Ekranın en altında yer alan bu şerit, menüler arasında kaybolmadan dosya işlemlerini, harmonik analiz modlarını ve ekran görüntülerini yönetmenizi sağlar.

> **İpucu:** Bu çubuğun sağında genellikle bir `Next >>>` butonu bulunur. Oraya basıldığında Sayfa 2 (Export, GPS Panel vb.) açılır. Şu an **Sayfa 1**'i inceliyoruz.


### 1. İşaretleyici Tabloları (Marker Editors)
* **Edit SA markers:**
    * Canlı spektrum (SA) üzerindeki işaretleyicilerin frekans ve etiketlerini manuel olarak düzenleyebileceğiniz bir liste açar.
* **Edit TSA markers:**
    * Kaydedilmiş dosya (TSA) üzerindeki işaretleyicileri düzenler.

### 2. Harmonik Analiz Modları (Harmonic Views)
Sistem mühendisleri için **EMC (Elektromanyetik Uyumluluk)** testlerinde kullanılır.
* **TSA/SWE 1st:**
    * **Temel Frekans:** Standart görünüm. Cihazın ölçtüğü gerçek frekansı gösterir.
* **TSA/SWE 3rd / 5th:**
    * **Harmonikler:** Yazılım, ölçülen temel frekansa göre 3. ve 5. harmoniklerin nerede olması gerektiğini hesaplayıp grafiği ona göre ölçekler.
    * *Kullanım:* Bir vericinin harmoniklerinin yasal sınırları aşıp aşmadığını kontrol ederken hızlı geçiş sağlar.

### 3. Frekans Öteleme ve Dönüştürücüler (Transverter Support)
Eğer Adalm Pluto'nun önüne harici bir **Up-Converter** veya **Down-Converter** (LNB gibi) bağladıysanız, ekranda doğru frekansı görmek için bu ayarları kullanırsınız.
* **TSA RXOffset / TXOffset:**
    * Görüntülenen frekansa sabit bir değer ekler veya çıkarır. (Örn: LNB LO frekansını düşmek için).
* **TSA Multipl.:**
    * Frekansı bir katsayı ile çarpar.

### 4. Dosya ve Sistem İşlemleri
* **Open / Save TSA scan:**
    * Ölçüm verisini (Trace) `.tsa` formatında kaydeder ve geri yükler. Bu format, sadece resmi değil, arkadaki ham veriyi de saklar.
* **Save JPG/BMP:**
    * Anlık ekran görüntüsünü resim dosyası olarak kaydeder.
* **Trace Log:**
    * Hata ayıklama ve sistem mesajlarının aktığı log penceresini açar. Cihaz hata verirse bakılacak ilk yerdir.
* **Settings:**
    * Ana **Settings** penceresine (Bölüm 2.1'de incelediğimiz yer) hızlı erişim sağlar.

## 2.8 Alt Çubuk (Sayfa 2)

Alt çubuğun sağındaki `Next >>>` butonuna basıldığında açılan bu ikinci sayfa, SATSAGEN'in ileri seviye panellerine (Simülasyon, Jeneratör, Terminal) hızlı erişim sağlar.


### 1. Veri Dışa Aktarım (Export Shortcuts)
Anlık ölçüm verilerini analiz için kaydetmenizi sağlar.
* **Export Spectrum:** Ekranda o an donmuş olan (veya akan) ana sinyali dışa aktarır.
* **Export MinHold / MaxHold:**
    * Arka planda biriken en düşük (gürültü tabanı) veya en yüksek (tepe sinyaller) verisini ayrı dosyalar olarak kaydeder.
    * *Mühendislik Kullanımı:* Bir bölgedeki RF kirliliğini raporlamak için `MaxHold` çıktısını alıp Excel'e atabilirsiniz.
* **Export TSA scan:** `.tsa` formatındaki tarama verisini dışa aktarır.

### 2. Panel Kısayolları (Modül Başlatıcılar)
Normalde menülerin derinliklerinde olan kritik panelleri buradan tek tıkla açabilirsiniz.
* **Open CW panel:**
    * **Sinyal Jeneratörü:** Adalm Pluto'yu bir verici (TX) olarak kullanmak için gereken paneli açar. Frekans, Güç ve Modülasyon buradan ayarlanır.
* **Open GPS Panel:**
    * **GNSS Simülatörü:** SATSAGEN'in en popüler özelliği olan GPS Simülasyon arayüzünü açar. Uydu yörünge dosyaları (Ephemeris) buradan yüklenir.
* **-40 cal. Panel:**
    * Düşük sinyal seviyeleri (-40dB ve altı) için hassas kalibrasyon penceresini açar.
* **Open terminal:**
    * Cihaza doğrudan komut gönderebileceğiniz "Command Line" penceresini açar.
* **EXTMOD Panel:**
    * Harici bir kaynaktan gelen veriyi modüle etmek için (I/Q modülasyonu) kullanılan arayüzdür.
--

**Bölüm 2 Tamamlandı!**
Artık SATSAGEN'in arayüzüne ve donanım yapılandırma adımlarına tamamen hakimsiniz.
* **Settings** menüsünden görünümü,
* **More Settings** penceresinden Pluto+ donanımınızı ayarlamayı öğrendiniz.

Bir sonraki bölümde, bu bilgileri kullanarak **Spektrum Analizi (Bölüm 3)** uygulamalarına geçeceğiz.