Hoş geldiniz. Bu çalışma, yazılım tabanlı radyoları (Software Defined Radio - SDR) bir ölçüm ekipmanı olarak kullanmamıza yarar sağlayan SATSAGEN uygulamasının Türkçe dökümantasyonudur. Bu rehber; kurulumdan başlayarak, spektrum analizi, filtre karakterizasyonu (SNA) ve GNSS (GPS) simülasyonuna kadar tüm süreçleri adım adım ele alır.

Bu Wiki Neleri Kapsar?
SATSAGEN yazılımı ile Adalm Pluto donanımını birleştirdiğinizde aşağıdaki cihazlara tek bir pakette sahip olursunuz:

◾Spektrum Analizörü (SA): 70 MHz - 6 GHz aralığındaki sinyalleri (FM, GSM, LTE, Wi-Fi) görselleştirme ve ölçme.

◾Skaler Ağ Analizörü (SNA): Tracking Generator kullanarak filtre, amplifikatör ve anten (VSWR) testleri.

◾Sinyal Jeneratörü (SG): CW, FM, AM ve özel modülasyonlu sinyal üretimi.

◾GNSS Simülatörü: GPS, Galileo ve BeiDou uydularını simüle ederek canlı RF sinyali üretme.

Güvenlik Uyarısı (Okumadan Geçmeyin!)
Adalm Pluto hassas bir laboratuvar ekipmanıdır. Lütfen bilgileri tekrar ve tekrar doğrulayarak kullanın. Cihazınızı yakmamak için aşağıdaki kurallara uyun:

Attenuator (Zayıflatıcı) Kullanın: TX (Verici) portunu doğrudan RX (Alıcı) portuna bağlarken araya mutlaka en az 30dB Zayıflatıcı koyun.

DC Bloklama: Aktif devreleri ölçerken RX portuna DC voltaj gelmediğinden emin olun veya DC Block kullanın.

Maksimum Giriş Gücü: RX portuna 0 dBm'den daha yüksek güç uygulamayın.