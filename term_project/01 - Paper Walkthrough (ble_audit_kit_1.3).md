---
course: CMPE 453 Embedded Systems
type: paper-walkthrough
title: "Visual Paper Walkthrough: Design and Verification of a Portable BLE Security Awareness and Defensive Audit Kit (v1.3)"
tags: [cmpe453, term-project, paper-walkthrough, ble, security, stm32, esp32]
source_pdf: paper_1.3/ble_audit_kit_1.3.pdf
related:
  - "[[00 - CMPE453 Term Project Overview and Hardware-Software Architecture]]"
  - "[[02 - 10-Minute Presentation Script, Demo Flow and Defense Q&A]]"
---

# Visual Paper Walkthrough · `ble_audit_kit_1.3.pdf` (6 Pages)

> [!summary] Bu Not Nasıl Okunur?
> Bu not, CMPE 453 dönem projesinin 6 sayfalık IEEE iki-sütunlu teknik makalesini (**`ble_audit_kit_1.3.pdf`**) sayfa sayfa ve şekil/tablo kesitleriyle görsel olarak inceler. Makale metni tekrar yazılmaz; her sayfa fotoğrafının ve yakınlaştırılmış diyagram/tablonun altında **"Bu bölümde ne denmek isteniyor?"**, teknik gerekçeler, ders bağlantıları ve adım adım çözümlü kontrol soruları yer alır.
>
> - Sistem mimarisi ve kaynak kod detayları için: [[00 - CMPE453 Term Project Overview and Hardware-Software Architecture]]
> - 10 dakikalık sunum akışı ve jüri soruları için: [[02 - 10-Minute Presentation Script, Demo Flow and Defense Q&A]]

---

## Page 1 · Title, Abstract, Section I (Introduction) & Section II (Related Work)

![[paper_v13_p01.png]]

### Bu bölümde ne denmek isteniyor?
- **Problem (Section I):** İnsanlar telefon, saat ve dizüstü bilgisayarlarında BLE radyosunu sürekli açık bırakıyor; düşük maliyetli IoT cihazları ise ya GATT karakteristiklerini tamamen şifresiz (`read`) bırakıyor ya da MITM koruması olmayan **"Just Works"** eşleştirmesine düşüyor. Sınıfta "Bluetooth'u kapatın" diye soyut uyarı yapmak kullanıcı alışkanlığını değiştirmiyor; bunu canlı olarak gözle görülür kılan taşınabilir bir donanım aracı gerekiyor.
- **Mevcut araçlardan farkı:** Telefon uygulamaları (nRF Connect vb.) ham hexadecimal GATT tabloları döker ve yorumu kullanıcıya bırakır; laptop/SDR araçları (Kismet [12]) sadece pasif trafik yakalar. Bu kit ise CMPE 453 ders çevre birimlerinden (UART, I2C, SPI, ADC, kesmeler, STM32 Cortex-M) inşa edilmiş, **kendi kendine yeten, tekrarlanabilir, A–F notu veren savunmacı bir donanım enstrümanıdır**.
- **Makalenin 4 Somut Katkısı (Contributions):**
  1. Çip-içi gizlilik sınırı (**B1**) ve 2 butonlu fiziksel yetkilendirme sınırı (**B2**) olan çift-MCU savunmacı mimari (Sec. III).
  2. `115 200 Bd` CRC-8/SMBUS UART protokolü, `4 KiB` lock-free SPSC ring buffer ve canlı A–F OLED panosu ile doğrulanmış STM32 + ESP32 firmware'i (Sec. IV–V).
  3. Gerçek donanımda yakalanıp çözülen **6 gerçek donanım/BLE-stack hatasının** kök neden analizi (Sec. VI).
  4. `17/17` ASan+UBSan host testi + harici 5 V pil üzerinde Linux BlueZ hedefine (`ble_lab_peripheral.py`) karşı canlı uçtan uca donanım doğrulaması (Sec. VII).
- **Literatür Bağlamı (Section II):**
  - *Pasif izleme:* MAC randomizasyonu olsa bile reklam yükleri, statik servis UUID'leri ve adres dönüş zamanlaması cihaz parmak izi sızdırır [1–3, 9–11]. Mode 1 bu yüzeyi gösterirken üçüncü şahısları çip içinde tuzlu hash ile korur.
  - *Eşleştirme ve GATT zafiyetleri:* Legacy pairing kırılması [6], pairing downgrade saldırıları [7] ve yeniden bağlantı sahteciliği (**BLESA** [8]) nedeniyle Bluetooth Core Spec [4] ve **NIST SP 800-121 Rev. 2** [5] mutlaka **LESC + MITM** önerir.

> [!question]- Check (Page 1): (a) Bu kit telefonlardaki nRF Connect gibi genel BLE tarayıcılardan nasıl ayrılır? (b) Section II'de anılan BLESA [8] ve downgrade [7] saldırılarına karşı Bluetooth Core Spec ve NIST SP 800-121 hangi güvenlik duruşunu önerir?
> (a) Telefon tarayıcıları ham hex GATT tabloları döküp yorumu kullanıcıya bırakır; bizim kitimiz ise ek PC/telefon olmadan taşınabilir pil üzerinde pasif oda maruziyetini ve seçilen hedefin yetkisiz GATT okuma riskini doğrudan anlaşılır **A–F harf notuna** çevirir.
> (b) **LE Secure Connections (LESC) + MITM kimlik doğrulaması** (passkey / numeric comparison).

---

## Page 2 · Fig. 1, Section III (Architecture, Trust Boundaries B1/B2 & 2-Button UX)

![[paper_v13_p02.png]]

### Yakın Bakış: Figure 1 — Sistem Mimarisi ve Güven Sınırları

![[paper_v13_fig1_architecture.png]]

### Bu bölümde ne denmek isteniyor?
Page 2, projenin **güvenlik mühendisliği kalbidir**. Şekil 1'deki **yeşil (B1)** ve **kırmızı (B2)** kesikli kutular ile **turuncu (doğrulanmış 5 V pil PoC)** vs **kesikli turuncu (planlı genişletmeler)** ayrımı tüm tasarım kararlarını özetler:
- **Tehdit Modeli ve Bilinçli Kapsam Dışı Bırakılanlar (Section III.A):**
  - Kapsam içi 3 risk: (1) gereksiz açık bırakılan BLE radyoları, (2) şifresiz/yetkisiz okunabilen GATT karakteristikleri, (3) MITM korumasız Just Works şifrelemesi.
  - Kapsam dışı (sıfır kod!): peripheral klonlama, MAC spoofing, HID tuş enjeksiyonu, MITM proxy, trafik röleleme, GATT yazma fuzzing'i.
- **Güven Sınırı B1 — Gizlilik Sınırı (Section III.B.1):**
  - Mode 1'de ESP32 her 48-bit MAC adresini SRAM'de $\text{Trunc}_{32}(\text{SHA-256}(\text{salt}_{16} \parallel \text{addr}_6))$ ile özetler. Tuz 60 saniyede bir donanım RNG'si ile döner.
  - UART2 hattından STM32'ye, OLED'e veya loglara **asla** ham 48-bit MAC geçmez (yalnızca herkese açık max 11 karakterlik reklam adı veya isimsizler için `#XXXX` 16-bit tuzlu etiket geçer). Ham MAC yalnızca USB izin konsolu ve NVS allowlist yoluyla ESP32 RAM dışına çıkabilir.
- **Güven Sınırı B2 — Yetkilendirme Sınırı (Section III.B.2):**
  - Mode 2 asla kendiliğinden etraftaki cihazlara bağlanmaz. STM32 `PA0` butonuna **2 saniye** basılı tutma şartı vardır.
  - **Öncelik 1:** OLED 4-slot tablosunda `>` ile seçili cihaz (`BOOT` ile seçilir, 15 sn görünmezse başka slota atlar; cihazın kime ait olduğunu yazılım bilemeyeceği için operatör adını ekrandan kontrol etmek zorundadır).
  - **Öncelik 2 (Fallback):** Yalnızca tablo boşsa, USB konsoldan (`pick`/`allow`/`remove`; Mode 2 aktifken engelli) NVS'ye kaydedilmiş en fazla **8 owned MAC** taranır.
  - **Disarm gecikmesi:** ESP32 tarama dilimleri, hedefler ve karakteristik okumaları arasında UART2'yi yoklar; ancak bloke edici bir `connect()` disarm'ı **7 s**, takılan bir okuma/eşleştirme ise **30 s** geciktirebilir.
- **2 Butonlu UX (Section III.C):** `NEARBY` (turuncu `PD13`), `SUMMARY` (`PA0` kısa basış) ve `SEC-CHK` (`PA0` 2 s basılı tutma, kırmızı `PD14`). Satırların yerinde sabit kalması için boş slot → zayıf beacon → **+12 dB daha güçlü** evictions kuralı uygulanır.

> [!question]- Check (Page 2): (a) Figure 1'deki **B1** ve **B2** güven sınırlarını birer cümleyle açıklayın. (b) Mode 2 çalışırken operatör `PA0` ile iptal (disarm) gönderdiğinde ESP32 neden her zaman milisaniyeler içinde duramayabilir?
> (a) **B1 (Privacy Boundary):** 48-bit MAC adreslerinin ESP32 SRAM'de 60 s tuzlu SHA-256 ile anonimleştirilip UART/OLED/SD'ye asla sızmamasıdır. **B2 (Authorization Boundary):** Mode 2 GATT denetiminin sadece fiziksel 2 s `PA0` onayıyla ve operatörün seçtiği/izin verdiği hedefe çalışmasıdır.
> (b) ESP32 UART2'yi tarama dilimleri ve karakteristik okumaları arasında yoklar; ancak NimBLE'ın bloke edici `connect()` çağrısı en fazla **7 s**, takılan bir okuma/eşleştirme ise en fazla **30 s** boyunca disarm komutunun işlenmesini geciktirebilir.

---

## Page 3 · Table I, Table II, Section IV (Hardware & Power) & Section V.A (ESP32)

![[paper_v13_p03.png]]

### Yakın Bakış: Table I (Pin Map) ve Table II (Power Budget)

![[paper_v13_tab1_pinmap.png]]

![[paper_v13_tab2_power_budget.png]]

### Bu bölümde ne denmek isteniyor?
Page 3, projenin **elektriksel mühendislik ve kısıt (limitations)** gerçekçiliğini ortaya koyar:
- **Operasyonel Kısıtlar (Section III.D — Page 3 sol sütun):**
  1. **RPA (Resolvable Private Address) Rotasyonu:** Modern iOS/Android telefonlar MAC adreslerini ~15 dakikada bir döndürdüğünden, aynı telefon yeni bir rotasyon döneminde farklı bir anonim hash olarak sayılır.
  2. **Salt-Okunur (Read-Only) Tasarım:** Cihazlara zarar vermemek (non-destructive) için GATT `WRITE` testleri bilerek yapılmaz.
  3. **NimBLE `readValue()` Belirsizliği:** Hem sunucu yetkisiz okumayı reddettiğinde hem de okunabilir bir karakteristik 0 baytlık boş veri tuttuğunda `readValue()` boş tampon döner; bu yüzden test fixture'ları boş olmayan (non-empty) yükler kullanır.
- **Doğrulanmış Pinout ve Gerilim Alanları (Section IV.A & Table I):**
  - Discovery kartında `LD3985M33R + BAT60J` yüzünden $V_{DD} \approx 3.0\text{ V}$, ESP32'de `AMS1117` yüzünden $3.3\text{ V}$ vardır. `PA2` ($V_{OH} \ge 2.6\text{ V}$) > ESP32 ($V_{IH} \ge 2.475\text{ V}$) ve `PA3` 5 V-tolerant (`FT`) olduğundan seviye dönüştürücü gerekmez.
  - OLED `I2C3` (`PA8/PC9`) üzerinden sürülür (`I2C1` = `PB6/PB9` onboard CS43L22 audio DAC'tır) ve `VCC`'si ESP32 `3V3` (1 A) pininden beslenir (DISC1 `LD3985` 150 mA sınırını aşmamak için).
- **Güç Bütçesi ve 18650 Hesabı (Section IV.B & Table II):**
  - Aktif PoC (SD'siz): `170–383 mA` (nominal **`257 mA`**).
  - Tam genişletme (+SD + 18650/TP4056/MT3608): `177–414 mA` (nominal **`267 mA`**), Denklem (1) ile **`5.2 saat`** (aralık `3.2–8.3 saat`). Bu değerler datasheet tabanlı analitik hesaptır (`analysis/budget.py`); fiziksel 18650 deşarj testi gelecek çalışmaya bırakılmıştır.
  - `PA1` üzerindeki $10\text{ k}\Omega / 10\text{ k}\Omega$ bölücü SPST anahtar sonrasına bağlandığı için açıkken sadece `210 µA`, kapalıyken **`0 µA`** çeker.
- **ESP32 Firmware Modülerliği (Section V.A):** Core 0 (NimBLE scan) ve Core 1 (`loop()`) arasındaki paylaşımlı durum `portMUX_TYPE` spinlock'ları ile korunur; NVS yazmaları kritik bölge dışında yürütülür.

> [!question]- Check (Page 3): (a) Section III.D'de belirtilen 3 operasyonel kısıt nelerdir? (b) Table II'ye göre aktif PoC'nin nominal 5 V akımı kaç mA'dır ve en çok akım çeken iki bileşen hangileridir?
> (a) (1) Modern telefonların ~15 dk'lık **RPA MAC rotasyonu** tek telefonu yeni hash gibi gösterebilir; (2) zarar vermemek için **GATT yazma (write) testleri yapılmaz**; (3) NimBLE `readValue()` hem reddedilen okumada hem de 0-baytlık okunabilir karakteristikte boş tampon döner.
> (b) Nominal toplam **`257 mA`**'dır (SD yok). En çok akım çeken iki bileşen: **ESP32 BLE RX/GATT (`115 mA` nom.)** ve **168 MHz STM32F407 (`87 mA` nom.)**.

---

## Page 4 · Table III, Table IV, Fig. 2 & Section V.B–D (Protocol, Grading & STM32 Host)

![[paper_v13_p04.png]]

### Yakın Bakış: Table III (UART Protocol) ve Table IV (Verdicts)

![[paper_v13_tab3_uart_protocol.png]]

![[paper_v13_tab4_verdicts_rubric.png]]

- **Table III**, STM32 ve ESP32 arasındaki 5 ASCII CSV çerçeve tipini (`$CMD,MODE`, `$TEL,AUDIT/DEV/GATT/STAT`) ve CRC-8/SMBUS korumasını özetler; **Table IV** ise Mode 2 GATT denetiminin tüm karar kodlarını tek bir konsolide en kötü durum (worst-case) A–F harf notuna nasıl eşlediğini gösterir.

### Yakın Bakış: Figure 2 (STM32 Host FSM & Real-Time RX Pipeline)

![[paper_v13_fig2_stm32_fsm.png]]

### Bu bölümde ne denmek isteniyor?
Page 4, **yazılım protokolü, puanlama matematiği ve gerçek zamanlı STM32 alım hattını** tanımlar:
- **UART2 Protokolü ve Bant Genişliği (Section V.B & Table III):**
  - 5 çerçeve tipi (`$CMD,MODE`, `$TEL,AUDIT`, `$TEL,DEV`, `$TEL,GATT`, `$TEL,STAT`), CRC-8/SMBUS (`poly=0x07, init=0x00`).
  - `-DHSE_VALUE=8000000U` ile 42 MHz APB1 üzerinde `USART2->BRR = 0x16C` (`115 385 Bd`, `+0.16%` hata) — ESP32'nin 80 MHz APB bölücüsü (`0.00%` hata) ile tam uyumlu.
  - `11 520 B/s` kapasitede Mode 1 en fazla **`194.0 B/s` (%1.68 yük)**, 8 hedefli Mode 2 en fazla **`110.6 B/s` (%0.96 yük)** kullanır. Yani UART hattı asla darboğaz değildir!
- **A–F Derecelendirme Rubriği (Section V.C & Table IV):**
  - Mode 1: `100` puandan başlar; bağlanabilir oran için en fazla `-35`, yayınlanan servis UUID sayısı için en fazla `-35` ($\min(35, 3n_{\text{uuid}})$), yakın yoğunluk (ortalama RSSI $> -60\text{ dBm}$ ve $n_{\text{conn}} \ge 3$) için `-10` düşer.
  - Mode 2: Table IV'e göre tek bir konsolide en kötü durum (worst-case) notu atanır. Not: `PASS_AUTH_MITM` (96) ve `PASS_AUTH_REQ` (86) STM32 tarafından kabul edilmekle birlikte ESP32 şu an tüm korumalı geçişler için `PASS_COMPLIANT` (92) gönderir. Şifresiz Battery Level (`0x2A19`) okunursa `Battery:<pct>%` detayı OLED'de somut sızıntıyı gösterir (`Open: Battery:77%`).
- **STM32 Alım Yolu, OLED ve Hazır Uzantılar (Section V.D & Fig. 2):**
  - `USART2` RX ISR (öncelik **5**, `SysTick` öncelik **15**'i kesebilir) → `4 KiB` lock-free SPSC ring buffer (`__DMB()` bariyerli) → tam tel hızında **356 ms** (`21.1 s` Mode 1 trafiği) tamponlar.
  - `app_uart_error_isr()` ve `ensure_uart_rx_armed()` donanım hatalarından ve HAL kilit çekişmesinden otomatik kurtarır.
  - SSD1306 (`ssd1306_i2c3.c`) Page Addressing Mode (`0x20, 0x02`) ile `1112 B`'ı `400 kHz`'de **`~25.0 ms`** içinde (her `250 ms`'de bir = **%10 CPU**) basar; `s_oled_dirty` buton/sonuç anında gecikmesiz çizer.
  - `sd_logger.c` (`#ifdef USE_FATFS`, 2 CSV satırı/s @ `74–95 B/s`, 10 s `f_sync`, `10.5 MHz` SPI2) ve `PA1` 12-bit ADC pil koruması (`1.47 mV/LSB`, `<3.40 V` uyar+disarm, `<3.20 V` ani disarm + 3 ardışık örnekte `IDLE` kilidi) firmware'de hazır ve host-tested durumdadır.

> [!question]- Check (Page 4): (a) 4 KiB SPSC ring buffer tam 115200 Bd tel hızında kaç milisaniye veri tutabilir ve neden 25 ms'lik I2C OLED flush sırasında hiç bayt düşmez (`DRP:0`)? (b) Bir hedef cihazda hem korumalı bir karakteristik hem de şifresiz bir Battery Level (`0x2A19 = 77%`) varsa Mode 2 hangi notu verir?
> (a) $4095 / 11520 \approx \mathbf{356\text{ ms}}$ (Mode 1 hızında `21.1 s`). `USART2` RX ISR önceliği **5** olduğu için 25 ms süren I2C aktarımını kesip baytları kesintisiz ring buffer'a yazar; 25 ms, 356 ms tampon kapasitesinin çok altındadır.
> (b) Konsolide en kötü durum (worst-case) kuralı gereği **`WARN_CLEARTEXT` → Score 25 → `GRADE F - EXPOSED!` (`Open: Battery:77%`)** verir.

---

## Page 5 · Table V, Table VI, Section VI (6 Bench Bugs) & Section VII.A–B (Verification)

![[paper_v13_p05.png]]

### Yakın Bakış: Table V (6 Bench Bring-Up Bugs) & Table VI (Footprints & Tests)

![[paper_v13_tab5_bench_bugs.png]]

![[paper_v13_tab6_footprints.png]]

### Bu bölümde ne denmek isteniyor?
Page 5, bir gömülü sistem makalesini "kağıt üstü proje" olmaktan çıkarıp **gerçek mühendislik katkısı** yapan en güçlü bölümdür:
- **6 Gerçek Bench Hatası ve Kök Nedenleri (Section VI & Table V):**
  1. **STM32 25 MHz vs 8 MHz HSE:** ST HAL varsayılan 25 MHz kullandığı için `BRR=0x473` (`~36.9 kBd` bozuk UART) ve `2 s PA0 ≈ 6 s` oldu → `-DHSE_VALUE=8000000U` ile `BRR=0x16C` (`115 385 Bd`, `+0.16%`) çözüldü.
  2. **Upstream NimBLE 1.4.3 `isConnectable()` Bug'ı:** `EXT_ADV=0` iken legacy `ADV_IND (0)` ve `NONCONN_IND (3)` olaylarına Extended-Adv bitmask'ı uygulayıp `OPN/BCN` durumunu ters çeviriyordu! → `adv->getAdvType()` okuyan `adv_is_connectable_fixed()` yazıldı.
  3. **BlueZ Dahili Şifreli BLE MIDI (`0x0015`) False-Negative'i (EN TEHLİKELİ BUG!):** Linux BlueZ, kullanıcının kaydettiği `0x180F`/`0xFFF0` servislerinden **önce** şifreli bir BLE MIDI servisi (`03b80e5a-...`) yayınlar. NimBLE önce onu okuyunca SMP timeout (`rc=13`) yiyip bağlantıyı düşürüyordu (`rc=7 / ENOTCONN`). Ardından gelen `0x180F` ve `0xFFF0` okumaları kopuk hat yüzünden boş tampon dönüyor ve **açık `LAB-UNSAFE` cihazı yanlışlıkla `GRADE A - SAFE` alıyordu!** → Çözüm: 16-bit servisleri öne sırala, `0x1800/0x1801/0x180A/MIDI` filtrele, `deleteBond()`, max `3×` reconnect ve açık `ERR_DISCONNECT` ayrımı! *(Makale dürüstçe şunu da not eder: reddedilen bir okumadan sonra link koparsa kalan karakteristikler kontrol edilmeden `PASS_COMPLIANT` dönebilme uç durumu için host-tested fix yazılıdır ancak flashlanan build'de henüz yoktur.)*
  4. **ESP32 Scan Heap / MAC Birikmesi:** `m_maxResults` varsayılan `0xFF` her reklamcıyı RAM'de tutuyordu → `setMaxResults(0)`.
  5. **STM32 `USART2` ISR `HAL_BUSY` Kilitlenmesi:** Ana döngüde `HAL_UART_Transmit()` `huart->Lock` tutarken RX ISR'daki `HAL_UART_Receive_IT()` `HAL_BUSY` dönüp RX'i kalıcı kilitliyordu → `s_uart_rx_rearm_needed` + `ensure_uart_rx_armed()`.
  6. **STM32 `PA1` Yüzen (Floating) ADC Pini:** USB bench'te boşta kalan `PA1` `~2.1 V`'a sürüklenip `1.5 V` bench bypass eşiğini aşıyor ve anında `LOW BATTERY!` kilidine sokuyordu → Bench'te `PA1 -> GND` jumperı + ani `< 3.2 V` düşüşünde anında Mode 2 disarm.
- **Derleme Ayak İzi ve Host Sanitizer Paketi (Section VII.A & Table VI):**
  - STM32F407: **`20 200 B` Flash (%1.9)**, **`6 368 B` RAM (%4.9)**, **0 uyarı**.
  - ESP32-32D: **`625 897 B` Flash (%47.8)**, **`37 716 B` RAM (%11.5)**, **0 uyarı**.
  - Host C11 testleri (`-Wall -Wextra -Werror -fsanitize=address,undefined`): **`17/17 PASS`** (`12/12` `test_host_modules.c` + `5/5` `test_app_ui.c`).
- **Canlı Laboratuvar Değerlendirmesi (Section VII.B):** Harici 5 V pil üzerinde (hiç USB bağlı değilken!) `DRP:0 CRC:0` sürdürüldü; `LAB-UNSAFE` → `GRADE F - EXPOSED! (Open: Battery:77%)` + kırmızı web alarmı; `LAB-SAFE` → `GRADE A - SAFE (Unauth read blocked)` + yeşil web panosu (0 sızıntı).

> [!question]- Check (Page 5): Linux BlueZ'un dahili BLE MIDI servisi (`0x0015`) nasıl oldu da tamamen şifresiz olan `LAB-UNSAFE` hedefine yanlışlıkla **`GRADE A - SAFE`** (false negative) verilmesine yol açtı ve bunu önlemek için hangi 5 katmanlı düzeltme uygulandı?
> BlueZ, `0x0015` handle'ında şifreli bir BLE MIDI servisini kullanıcı servislerinden (`0x180F`, `0xFFF0`) önce sundu. NimBLE önce onu okuyunca SMP pairing zaman aşımına (`rc=13`) uğrayıp bağlantıyı kopardı (`rc=7 / ENOTCONN`). Kopuk bağlantıda `0x180F` ve `0xFFF0` okumaları da boş tampon döndü ve kod bunu "sunucu yetkisiz okumayı reddetti" sanıp `GRADE A` verdi.
> **5 katmanlı düzeltme:** (1) 16-bit SIG servislerini 128-bit servislerden öne sıralama, (2) OS metadata (`0x1800/0x1801/0x180A/MIDI`) filtreleme, (3) her bağlantıda `deleteBond()` ile bayat bağları silme, (4) kopmada en fazla `3×` yeniden bağlanma, (5) gerçek kopmaları `ERR_DISCONNECT` olarak ayırma.

> [!question]- Check (Page 5): `HAL_UART_Receive_IT()` çağrısının USART2 RX ISR içinde `HAL_BUSY` dönmesine sebep olan durum nedir ve bu kilitlenme nasıl kalıcı olarak giderildi?
> Ana döngü STM32→ESP32 yönünde `HAL_UART_Transmit()` yaparken ST HAL'ın paylaşımlı `huart->Lock` kilidini tutar. Tam o sırada gelen bir RX baytı ISR'ı tetiklediğinde ISR içindeki `HAL_UART_Receive_IT()` kilidi alamayıp `HAL_BUSY` döner ve bir sonraki bayt için RX kesmesi kurulmadığından alım kalıcı olarak susar. Çözüm olarak ISR başarısız olunca `volatile bool s_uart_rx_rearm_needed = true` işaretlenir ve ana döngü her turda `ensure_uart_rx_armed()` ile alımı yeniden başlatır.

---

## Page 6 · Table VII, Table VIII, Section VII.C (Legal & Scope), Section VIII (Conclusion) & References

![[paper_v13_p06.png]]

### Yakın Bakış: Table VII (Lab Postures) & Table VIII (PoC Status vs Planned Extensions)

![[paper_v13_tab7_lab_postures.png]]

![[paper_v13_tab8_verification_status.png]]

### Bu bölümde ne denmek isteniyor?
Page 6, **bilimsel dürüstlüğü, yasal çerçeveyi (KVKK/GDPR) ve doğrulama sınırlarını** netleştirerek makaleyi kapatır:
- **Table VII — 3 Lab Duruşunun Doğrulama Düzeyi:**
  - `LAB-UNSAFE` (`read`) → Canlı 5 V pil demosunda doğrulandı (`GRADE F`, `Battery:77%`, kırmızı alarm).
  - `LAB-SAFE` (`encrypt-authenticated-read`) → Canlı 5 V pil demosunda doğrulandı (`GRADE A`, 0 sızıntı, yeşil pano).
  - `LAB-WEAK` (`encrypt-read`, Just Works) → **Dürüstlük notu:** Canlı radyoda değil, yalnızca STM32 protokol & UI test suite'inde ve lab script'inde egzersiz edildi (makale bunu açıkça yazar, abartmaz!).
- **Yasal Çerçeve ve Güvenlik (Section VII.C):**
  - Mode 1 sıfır `SCAN_REQ` gönderir ve 48-bit MAC'leri B1 içinde 60 s RAM-only tuzlu SHA-256 arkasında tutar; bu yaklaşım **AB GDPR [26]** ve **Türkiye 6698 sayılı KVKK [27]** veri minimizasyonu ilkeleriyle uyumludur. OLED'deki reklam adları yalnızca uçucu (volatile) RAM'de tutulur.
  - Mode 2 sadece fiziksel 2 s `PA0` onayıyla seçili/izinli hedefe bağlanır ve okunan baytları anında siler.
- **Table VIII — Doğrulanan PoC vs Planlı Uzantılar:**
  - **Canlı Doğrulandı:** Çift-MCU UART2 + OLED (`DRP:0 CRC:0`, 5 V pil), Mode 1 hash + 4-slot 2-buton UI, Mode 2 UNSAFE (F) vs SAFE (A), 0-uyarı firmware + `17/17` ASan/UBSan testleri.
  - **Planlı Genişletmeler (Descoped from physical CMPE 453 deliverable):** `SPI2` FatFs micro-SD (`sd_logger.c` host-tested) ve `18650+MT3608+PA1` (`PA1` ADC FSM host-tested). Donanımdan alınmamış hiçbir SD gecikme veya 18650 deşarj ölçümü iddia edilmez.
- **Sonuç (Section VIII):** Tüm kod, host testleri ve BlueZ lab aracı `https://github.com/samliumay/ble-security-audit-kit` adresinde herkese açıktır; gelecek çalışma fiziksel SPI2 SD ve 18650 boost paketinin kablolanıp çok saatlik saha testlerinin yapılmasıdır.

> [!question]- Check (Page 6): (a) Table VII'ye göre üç lab duruşundan hangileri canlı 5 V pil demosunda, hangisi yalnızca host protokol/UI testinde doğrulanmıştır? (b) Makalenin GDPR ve KVKK (Kanun No. 6698) uyumu hangi teknik mekanizmalara dayanır?
> (a) **`LAB-UNSAFE`** (`GRADE F`, `Battery:77%`) ve **`LAB-SAFE`** (`GRADE A`, 0 sızıntı) canlı 5 V pil demosunda doğrulanmıştır. **`LAB-WEAK`** (`encrypt-read`, Just Works → `GRADE C`) ise yalnızca STM32 protokol/UI test suite'inde ve lab scriptinde doğrulanmıştır.
> (b) Mode 1 tamamen pasiftir (`0 SCAN_REQ`), 48-bit MAC adresleri ESP32 SRAM dışına asla çıkmaz ve 60 sn'de bir dönen donanım-RNG tuzu ile SHA-256 özetine çevrilir (veri minimizasyonu); reklam adları kalıcı depolanmaz, Mode 2 payload'ları anında silinir.

---

## Makale Hızlı Sayılar Özeti (Paper-at-a-Glance)

| Metrik | Kesin Değer (v1.3) |
|---|---|
| **STM32F407 Firmware** | `20 200 B` Flash (`1.9%`), `6 368 B` RAM (`4.9%`), `0` uyarı |
| **ESP32-WROOM-32D Firmware** | `625 897 B` Flash (`47.8%`), `37 716 B` RAM (`11.5%`), `0` uyarı |
| **Host Testleri** | `17/17 PASS` (`12` modül + `5` UI/app) under `ASan + UBSan` (`-Werror`) |
| **UART2 Hız & Hata** | `115 200 Bd 8N1`, `BRR = 0x16C` (`115 385 Bd`, `+0.16%`), **`DRP:0 CRC:0`** |
| **UART2 Bant Yükü** | Mode 1 max `194.0 B/s` (**%1.68**); Mode 2 max `110.6 B/s` (**%0.96**) |
| **Ring Buffer Kapasitesi** | `4 KiB` lock-free SPSC (`__DMB()`), `356 ms` tam hız / `21.1 s` Mode 1 |
| **OLED Tazeleme** | `128×64` (`21×8`), `I2C3 400 kHz`, `1112 B` → `~25.0 ms` / `250 ms` (`10%` CPU) |
| **Aktif PoC Akım (5 V)** | `170–383 mA` (nominal **`257 mA`**); +SD `267 mA` → 18650 `~5.2 h` analitik |
| **Çözülen Bench Bug Sayısı** | **6 gerçek donanım / BLE-stack / ISR bug'ı** (Table V) |
