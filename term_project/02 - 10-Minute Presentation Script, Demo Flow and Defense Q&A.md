---
course: CMPE 453 Embedded Systems
type: defense-prep-quiz
title: "10-Minute Presentation Script, Demo Flow, Tough Defense Q&A & 15-Question Quiz"
tags: [cmpe453, term-project, presentation, demo, defense, quiz]
questions: 27
related:
  - "[[00 - CMPE453 Term Project Overview and Hardware-Software Architecture]]"
  - "[[01 - Paper Walkthrough (ble_audit_kit_1.3)]]"
---

# 10-Minute Presentation Script, Demo Flow, Defense Q&A & Quiz

> [!summary] Sunum ve Savunma Hazırlık Paketi
> Bu not, CMPE 453 dönem projesi savunması için tek bakışta **10 dakikalık sunum zaman çizelgesini**, **YouTube/canlı demo kontrol listesini**, **zorlayıcı 12 jüri/hoca sorusunu** ve **15 soruluk çoktan seçmeli öz-değerlendirme testini** içerir.

![[cheatsheet_full_summary.png]]

---

## Part 1 · 10-Minute Presentation Timeline & Speaking Script

Toplam hedef: **9 dk 30 sn** anlatım + **30 sn** tampon (jüri soruları için rahat geçiş).

| Dakika | Bölüm | Ekranda / Masada Gösterilecekler | Ana Mesaj (Konuşma İskeleti) |
|---|---|---|---|
| **0:00–1:00** | **1. Problem & Hook** | Başlık + tek cümle özet | "Çoğumuzun telefonunda BLE sürekli açık; ucuz IoT cihazları ise GATT karakteristiklerini şifresiz ya da MITM korumasız *Just Works* ile bırakıyor. Telefon tarayıcıları ham hex dökerken biz CMPE 453 çevre birimleriyle taşınabilir, 5 V pille çalışan, **tamamen savunmacı** bir **Grade A–F BLE Güvenlik Denetim Kiti** yaptık." |
| **1:00–2:30** | **2. Dual-MCU Mimari & B1/B2** | Fig. 1 (`paper_v13_fig1_architecture.png`) | "Neden 2 MCU? **ESP32-WROOM-32D** 2.4 GHz NimBLE radyosunu taşırken **STM32F407G-DISC1** güvenlik konağıdır. İki somut güvenlik sınırı kurduk: **B1** (ham 48-bit MAC adresleri ESP32 SRAM'de 60 sn'de bir dönen tuzla SHA-256'ya çevrilir, UART'a asla çıkmaz — KVKK/GDPR uyumlu) ve **B2** (Mode 2 sadece `BOOT` seçimi + STM32 `PA0`'da fiziksel 2 sn basılı tutma ile çalışır; sıfır saldırı/MITM/spoofing kodu)." |
| **2:30–4:00** | **3. Donanım & CMPE 453 Ders Köprüsü** | Table I + Fig. 8.1 | "Kullandığımız her hat CMPE 453 derslerinden geliyor: **UART2** (`PA2/PA3`, 115200 Bd 8N1, level shifter'sız 3.0 V/3.3 V marjı), **I2C3** (`PA8/PC9`, 400 kHz — `I2C1`'deki yerleşik CS43L22 audio DAC'tan kaçındık; OLED'i DISC1'in 150 mA LDO'su yerine ESP32'nin 1 A `3V3` pininden besledik), **GPIO/ADC1** (`PA0`, `PD12–PD15`, `PA1` pil koruması) ve hazır **SPI2** (`PB12–15`, 10.5 MHz)." |
| **4:00–5:15** | **4. Protokol, ISR Ring Buffer & OLED** | Table III + Fig. 2 | "MCU'lar arası `$<body>*CRC8\n` (`poly=0x07`) protokolü Mode 1'de hattın yalnızca **%1.68**'ini kullanır. STM32 tarafında `USART2` kesmesi (öncelik **5**, SysTick **15**'i keser) gelen baytları **`__DMB()` bariyerli 4 KiB lock-free SPSC ring buffer**'a koyar. Böylece 25 ms süren I2C3 OLED tazelemesi sırasında bile sıfır kayıp (**`DRP:0 CRC:0`**) garantilenir." |
| **5:15–7:15** | **5. Canlı / Videolu 5 V Pil Demosu** | Demo videosu + `ble_lab_peripheral.py` Web UI | "USB kabloları sökülü, harici 5 V pille çalışıyoruz. Mode 1 `NEARBY` ekranında `DRP:0 CRC:0` ve 4 cihazlı sabit tablo. `BOOT` ile **`LAB-UNSAFE`** seçip `PA0`'a 2 sn basıyoruz → Kırmızı LED `PD14` yanıyor → OLED **`GRADE F - EXPOSED! (Open: Battery:77%)`** verirken web panosunda canlı kırmızı ihlal alarmı düşüyor. Hedefi **`LAB-SAFE`** (`LESC+MITM`) moduna alıp tekrar test ettiğimizde OLED **`GRADE A - SAFE (Unauth read blocked)`** ve pano yeşil (0 sızıntı) kalıyor." |
| **7:15–8:45** | **6. Gerçek Donanımda Çözülen 6 Bug** | Table V | "Ünite testleri geçse bile gerçek donanımda **6 kritik bug** yakaladık — özellikle üçü çok öğretici: (1) **25 MHz vs 8 MHz HSE** yüzünden UART'ın 36.9 kBd'ye, 2 s basışın 6 s'ye kayması (`-DHSE_VALUE=8000000U`), (2) upstream **NimBLE 1.4.3 `isConnectable()`** bitmask hatasının `OPN/BCN`'i ters çevirmesi, (3) Linux BlueZ'un dahili şifreli **BLE MIDI (`0x0015`)** servisinin bağlantıyı koparıp açık `LAB-UNSAFE`'e yanlışlıkla **`GRADE A`** vermesi!" |
| **8:45–9:30** | **7. Doğrulama, Dürüst Kapsam & Sonuç** | Table VI + Table VIII | "STM32 Flash **%1.9** (`20.2 KB`), ESP32 **%47.8** (`625.9 KB`), **0 derleme uyarısı**, **`17/17` ASan+UBSan** host testi PASS. Kapsam sınırımızı dürüstçe ayırdık: SPI2 SD ve 18650 boost paketi firmware'de hazır ve host-tested, fiziksel montaj gelecek çalışma. Teşekkürler, sorularınızı alabilirim." |

---

## Part 2 · Demo Video & Live Demo Checklist

Videoyu çekerken veya canlı gösterirken sırayla şu 8 maddeyi doğrula:

- [ ] **1. Taşınabilirlik kanıtı (USB yok):** Hem STM32 mini-USB hem ESP32 micro-USB kablosunun **sökülü** olduğunu, sistemin yalnızca harici **5 V pil paketi** ile çalıştığını kamerada net göster (`PA1 -> GND` bench bypass jumperlı).
- [ ] **2. Boot & Mode 1 (`NEARBY`):** Açılışta **Turuncu LED (`PD13`)** yanar, **Mavi LED (`PD15`)** her saniye geçerli UART çerçevesiyle 80 ms yanıp söner; OLED alt satırda **`DRP:0 CRC:0 SD:NO`** görünür.
- [ ] **3. `PA0` Kısa Basış (`SUMMARY`):** Kısa basışta ekran `SUMMARY` sayfasına (`ROOM:<A-F>`, `Conn Open`, `Svc UUIDs`, `Avg RSSI`, `UP:<s>`) geçer; ikinci kısa basışta `NEARBY` sayfasına döner.
- [ ] **4. Lab Hedefini Başlat (`LAB-UNSAFE`):**
  ```bash
  python3 code/tools/ble_lab_peripheral.py --mode unsafe
  ```
  Tarayıcıda `http://127.0.0.1:8765` açık olsun. OLED'de `LAB-UNSAFE` satırının yanında `OPN` etiketi belirdiğini göster.
- [ ] **5. `BOOT` + 2 sn `PA0` → `GRADE F`:** ESP32 `BOOT` (`GPIO0`) ile `>` imlecini `LAB-UNSAFE` satırına getir, STM32 `PA0`'a **2 sn** basılı tut → **Kırmızı LED (`PD14`)** yanar → OLED: **`GRADE F - EXPOSED!`** ve **`Open: Battery:77%`**, aynı anda web panosunda **kırmızı ihlal alarmı** (`Battery Level 77%` + `LOCK_STATUS:CLOSED`).
- [ ] **6. Disarm & `LAB-SAFE` Geçişi:** `PA0` kısa basış ile Mode 1'e dön (`PD13` turuncu). Terminalde hedefi yeniden başlat:
  ```bash
  python3 code/tools/ble_lab_peripheral.py --mode safe
  ```
- [ ] **7. `BOOT` + 2 sn `PA0` → `GRADE A`:** `LAB-SAFE` seçilip `PA0` 2 sn basılı tutulur → OLED: **`GRADE A - SAFE` / `Unauth read blocked`**, web panosu **yeşil (`0` sızıntı)**.
- [ ] **8. Kapanış Kontrolü:** Son ekranda tekrar **`DRP:0 CRC:0`** olduğunu vurgula; tüm kaynak kodun GitHub'da (`github.com/samliumay/ble-security-audit-kit`) açık olduğunu belirt.

---

## Part 3 · Tough Professor / Jury Defense Q&A (12 Questions)

> [!question]- Q1 (Mimari): "ESP32 zaten çift çekirdekli, I2C ve GPIO'su var. Neden STM32F407 eklediniz — her şeyi tek ESP32'de yapamaz mıydınız?"
> Teknik olarak tek ESP32'de bir prototip çalışabilirdi; ancak STM32F407'yi eklemenin **3 somut mühendislik gerekçesi** var:
> 1. **Fiziksel güvenlik ve gizlilik sınırları (B1/B2):** Ham MAC adresleri ESP32 SRAM sınırında (B1) tutulur; aktif GATT denetimi ise ayrı bir güvenlik konağı olan STM32'nin fiziksel 2 s `PA0` onayı (B2) olmadan başlayamaz.
> 2. **Gerçek zamanlı I/O izolasyonu:** 25 ms süren I2C OLED flush veya 10–100 ms sürebilen SD kart `f_sync` bloklamaları BLE bağlantı zamanlamasından tamamen ayrılır.
> 3. **CMPE 453 hedef platformu:** Dersin ana ARM işlemcisi `STM32F407G-DISC1` olduğu için NVIC kesme önceliği, lock-free SPSC ring buffer, RCC PLL saat ağacı, I2C3, SPI2 ve 12-bit ADC konularının tamamını doğrudan STM32 üzerinde doğruladık.

> [!question]- Q2 (Saat & UART): "8 MHz vs 25 MHz HSE hatasında UART hızının tam olarak ~36.9 kBd'ye düştüğünü nasıl hesapladınız?"
> STM32Cube HAL `HSE_VALUE` tanımlı değilse varsayılan `25 MHz` alır. Kartımızdaki kristal ise `8 MHz`'dir ($25 / 8 = 3.125$ kat fark). HAL, `APB1`'i gerçekte olduğundan $3.125\times$ yüksek sanıp `USART2->BRR = 0x473` yazar; gerçek saat $3.125\times$ yavaş olduğundan gerçek baud hızı $115200 / 3.125 = \mathbf{36\,864\text{ Bd}}$ ($\approx 36.9\text{ kBd}$) olur. Aynı oran `SysTick`'i de yavaşlattığı için 2 s `PA0` uzun basışı $2 \times 3.125 = 6.25\text{ s}$ sürüyordu. `-DHSE_VALUE=8000000U` eklenince `BRR = 0x16C` (`115 385 Bd`, `+0.16%`) ile her ikisi birden düzeldi.

> [!question]- Q3 (Kesmeler & Eşzamanlılık): "4 KiB ring buffer'da kesmeleri kapatmadan (`__disable_irq()` olmadan) veri yarışmasını (race condition) nasıl önlediniz?"
> Tek üretici – tek tüketici (**SPSC**) tasarım kullandık:
> - **Sadece ISR** `buf[head]` ve `head` yazar (asla `tail` yazmaz).
> - **Sadece `app_loop()`** `buf[tail]` okur ve `tail` yazar (asla `head` yazmaz).
> - `head` ve `tail` `volatile uint16_t` olup Cortex-M4 üzerinde 16-bit erişimler atomiktir; ayrıca derleyici/işlemci yeniden sıralamasını (reordering) önlemek için veri yazımı ile indeks güncellemesi arasında **`__DMB()` (Data Memory Barrier)** kullanılır. Bir slot boş bırakıldığı için (`(head + 1) & MASK == tail`) dolu/boş ayrımı kilit gerektirmez.

> [!question]- Q4 (HAL Bug): "`HAL_UART_Receive_IT()` ISR içinde neden `HAL_BUSY` döndü ve bu neden sessiz kilitlenmeye yol açtı?"
> ST HAL'da tek bir `UART_HandleTypeDef` yapısı hem TX hem RX için paylaşımlı bir `huart->Lock` bayrağı kullanır. Ana döngü `$CMD,MODE,...` yollamak için `HAL_UART_Transmit()` çağırıp kilidi tuttuğu an, `USART2` RX kesmesi gelirse ISR içindeki `HAL_UART_Receive_IT()` kilidi alamaz ve `HAL_BUSY` dönerek çıkar. HAL'ın tek-baytlık RX kesmesi bir daha kurulmadığı için MCU sonsuza kadar yeni UART baytı almaz. Çözüm: ISR `HAL_OK` alamazsa `s_uart_rx_rearm_needed = true` yapar ve `app_loop()` her turda `ensure_uart_rx_armed()` ile alımı güvenle yeniden başlatır.

> [!question]- Q5 (Donanım & I2C): "Neden OLED için `I2C1` kullanmadınız ve OLED'i neden STM32'nin 3V pininden beslemediniz?"
> İki datasheet kısıtı yüzünden: (1) `STM32F407G-DISC1` şemasında `I2C1` (`PB6/PB9`) pinleri yerleşik **CS43L22 audio DAC** yongasına kalıcı olarak bağlıdır; çakışmayı önlemek için boşta ve 5 V-tolerant (`FT`) olan **`I2C3` (`PA8/PC9`)** seçildi. (2) Discovery'nin `LD3985` LDO'su sadece `150 mA` kapasitelidir ve `BAT60J` diyot sonrası `~3.0 V` verir; OLED'i ESP32'nin `1 A` kapasiteli **`AMS1117` `3V3`** pininden beslemek hem Discovery regülatörünü korur hem de I2C pull-up seviyesini SSD1306'nın $0.8\,V_{DD}$ eşiğinin üstünde tutar.

> [!question]- Q6 (BLE Stack Bug): "NimBLE-Arduino 1.4.3'teki `isConnectable()` hatası tam olarak neydi?"
> ESP32 Arduino derlemesinde `CONFIG_BT_NIMBLE_EXT_ADV=0` (legacy advertising) aktiftir. Buna rağmen upstream NimBLE 1.4.3'ün `NimBLEAdvertisedDevice::isConnectable()` metodu legacy HCI olay tiplerini (`ADV_IND = 0`, `NONCONN_IND = 3`) Extended-Advertising bitmask'larıyla test ediyordu. Sonuçta bağlanabilir (`ADV_IND=0`) cihazlar `BCN` (non-connectable), bağlanılamaz (`NONCONN_IND=3`) beacon'lar ise `OPN` (connectable) görünüyordu. `adv->getAdvType()` değerini doğrudan `BLE_HCI_ADV_RPT_EVTYPE_ADV_IND` ve `DIR_IND` ile karşılaştıran `adv_is_connectable_fixed()` yazarak düzelttik.

> [!question]- Q7 (Güvenlik False-Negative): "BlueZ BLE MIDI servisinin `LAB-UNSAFE`'e yanlış `GRADE A` vermesi neden çok tehlikeli bir hata?"
> Güvenlik denetim aracında **false negative** (savunmasız bir sisteme "GÜVENLİ / GRADE A" demek) en tehlikeli hata türüdür. BlueZ, kullanıcı servislerinden (`0x180F`, `0xFFF0`) önce `0x0015` handle'ında şifreli bir BLE MIDI servisi sunduğu için, NimBLE ona çarpıp SMP timeout (`rc=13`) ile bağlantıyı kopardığında (`rc=7`) sonraki açık servisler de boş sonuç dönüyor ve korumalı sanılıyordu. 16-bit servis önceliği + OS metadata filtresi + `deleteBond()` + max 3× reconnect + `ERR_DISCONNECT` ayrımıyla bu false negative'i ortadan kaldırdık. Ayrıca dürüstçe belirttik: reddedilmiş bir okuma sonrası link koparsa kalan karakteristikler okunmadan `PASS_COMPLIANT` dönme uç durumu için host-tested fix yazılıdır ama flashlı build'de henüz yoktur.

> [!question]- Q8 (Gizlilik & Hukuk): "Kalabalık bir sınıfta Mode 1 çalıştırmak KVKK/GDPR açısından sorun yaratır mı?"
> Mode 1, radyo olarak tamamen pasiftir (`0 SCAN_REQ` — hiçbir cihaza sorgu paketi atmaz) ve veri minimizasyonu uygular: ham 48-bit MAC adresleri ESP32 SRAM'de 60 sn'de bir dönen donanım-RNG tuzu ile SHA-256 özetine çevrilip 32 bit'e kesilir, asla kalıcı belleğe veya UART/OLED'e yazılmaz. OLED'deki herkese açık reklam adları yalnızca uçucu RAM'de 15 sn TTL ile tutulur. Mode 2 ise ancak operatörün sahip olduğu/izinli olduğu hedefe 2 sn fiziksel `PA0` onayıyla bağlanır ve okunan veriyi anında siler.

> [!question]- Q9 (BLE Sınırlamaları): "Modern iPhone ve Android telefonlar MAC adreslerini rastgeleleştiriyor (RPA). Bu Mode 1 sayımlarınızı nasıl etkiler?"
> Çok doğru bir nokta — bunu makalede Section III.D'de açıkça belirttik. Modern telefonlar Resolvable Private Address (RPA) adreslerini yaklaşık **15 dakikada bir** döndürür. Mode 1'in 1 saniyelik anlık sayımını bu durum bozmaz, ancak 15 dakikalık bir geçiş anında aynı telefon kısa süre iki farklı anonim hash gibi görünebilir. Ayrıca 60 saniyelik tuz rotasyonu da zaten uzun vadeli cihaz takibini bilerek engellemek içindir.

> [!question]- Q10 (Just Works vs LESC+MITM): "Neden `LAB-WEAK` canlı demosunu yapmadınız ve Just Works'ün kodda nasıl yakalandığını açıklar mısınız?"
> Canlı 5 V pil demo videosunda iki zıt ucu (`LAB-UNSAFE` = `GRADE F` vs `LAB-SAFE` = `GRADE A`) uçtan uca kanıtladık; `LAB-WEAK` (`encrypt-read`, Just Works → `GRADE C`) ise `ble_lab_peripheral.py` içinde hazır olup STM32 protokol ve UI test suite'inde doğrulandı — bunu makalede Table VII'de şeffafça ayırdık. Kodda ESP32 `BLE_HS_IO_NO_INPUT_OUTPUT` olarak bağlanır: Just Works sunucusu şifreli ama kimlik doğrulamasız bağlanıp veriyi dönerse (`isEncrypted()==true && isAuthenticated()==false`), `ble_auditor.cpp` bunu `WARN_JUST_WORKS` (`GRADE C`, skor 60) olarak işaretler.

> [!question]- Q11 (Kapsam & Dürüstlük): "Makalede SPI2 micro-SD ve 18650 boost paketi geçiyor ama fiziksel olarak kablolanmamış. Neden?"
> CMPE 453 tesliminde taşınabilir harici 5 V pil paketiyle çalışan doğrulanmış PoC tüm temel demonstrasyon hedeflerini karşıladığı için SPI2 micro-SD lehim/kablolaması ve özel 18650/TP4056/MT3608 güç paketi fiziksel kapsamdan çıkarıldı (descoped). Ancak her iki modülün STM32 firmware kodu (`sd_logger.c`, `PA1` ADC pil koruma FSM'i) eksiksiz yazılıp **ASan+UBSan host testlerinden geçirildi** ve Table VIII'de neyin canlı donanımda doğrulandığı, neyin planlı uzantı olduğu kesin bir çizgiyle ayrıldı; donanımdan alınmamış hiçbir SD gecikme veya 18650 deşarj ölçümü iddia etmiyoruz.

> [!question]- Q12 (ADC & Güvenlik): "Bench testinde `PA1` neden yüzerken (floating) hemen `LOW BATTERY!` kilidine girdi ve pil korumasında neden histerezis + 3 ardışık örnek kullandınız?"
> CMOS analog giriş pini (`PA1`) boşta bırakıldığında çevre gürültüsüyle `~2.1 V` civarına sürüklenir; bu değer `1.50 V` bench bypass eşiğini aştığı ama `3.20 V` kapanma eşiğinin altında kaldığı için yazılım "bitmiş 18650 pil bağlı" sanıp 3 saniyede `IDLE` kilidine giriyordu. Bench'te `PA1 -> GND` jumperı ile çözüldü. Gerçek 18650 pilde ise BLE TX akım darbeleri anlık gerilim çökmesi (voltage sag) yaratabilir: **50 mV histerezis** (`3.40 V` uyar / `3.45 V` temizle) uyarının titreşmesini (chattering) önler; **3 ardışık 1 s örnek** (`< 3.20 V`) tek bir anlık RF akım pikinin sistemi yanlışlıkla kapatmasını engellerken, gerçek düşüşte Mode 2'yi **anında** silahsızlandırır.

---

## Part 4 · 15 Open-Ended & Fill-in-Blank Defense Self-Test Questions

*(Official CMPE 453 exam format: open-ended and fill-in-the-blank questions only — no multiple choice. Attempt each question first, then verify against the step-by-step answer directly underneath.)*

### Q1
Why does the kit split execution between an `ESP32-WROOM-32D` and an `STM32F407VG` instead of running everything on a single MCU? State the **two** primary engineering and security reasons.

> [!success]- Answer
> 1. **Timing & I/O isolation:** Keeps ESP32's 2.4 GHz BLE radio/NimBLE connection state machine completely isolated from blocking `~25 ms` I2C SSD1306 OLED flushes and planned micro-SD writes on STM32.
> 2. **Physical trust boundaries:** Enforces **B1** (raw MACs stay in ESP32 SRAM via salted hash, never crossing UART2) and **B2** (active Mode 2 GATT probing requires a physical 2 s `PA0` hold on STM32).

### Q2
In Mode 1 (`PASSIVE_AUDIT`), explain exactly how Privacy Boundary **B1** protects nearby third-party BLE devices (scan mode, hash formula, salt rotation period, and UART2 boundary).

> [!success]- Answer
> - Mode 1 runs strictly passively (`setActiveScan(false)`, **zero** `SCAN_REQ` packets).
> - Each 48-bit MAC is hashed in ESP32 SRAM via $\text{Trunc}_{32}(\text{SHA-256}(\text{salt}_{16} \parallel \text{addr}_6))$ using a 16-byte hardware-RNG salt rotated every **60 s** in RAM only.
> - Raw MAC addresses never cross UART2 to the STM32, OLED, or SD logs (only aggregate counts and public names / `#XXXX` tags).

### Q3
Fill in the blanks for Authorization Boundary **B2**: Mode 2 (`GATT_SECURITY_CHECK`) is armed by holding STM32 pin _____ for _____ seconds (turning on the _____ onboard LED); **Priority 1** audits _____, and **Priority 2** falls back to _____ only when the 4-slot OLED table is empty.

> [!success]- Answer
> - Pin: **`PA0`** | Hold duration: **`2` seconds** | LED: **red (`PD14`)**.
> - **Priority 1:** the device highlighted by `>` in the 4-slot OLED table (cycled via ESP32 `BOOT` / `GPIO0`).
> - **Priority 2:** the NVS allowlist (`<= 8` owned MACs configured over USB console), used only if the 4-slot table is empty.

### Q4
Why is the SSD1306 OLED wired to STM32 **`I2C3` (`PA8/PC9`)** and powered from **ESP32 `3V3`** instead of `I2C1` (`PB6/PB9`) and Discovery `3V`?

> [!success]- Answer
> - **Bus conflict avoidance:** `I2C1` (`PB6/PB9`) on the STM32F407G-DISC1 is permanently wired to the onboard **CS43L22 audio DAC**, so `I2C3` (`PA8/PC9`, 5 V-tolerant `FT`, `AF4`, open-drain) avoids contention.
> - **Power & logic margin:** ESP32's `AMS1117` supplies **1 A** at 3.3 V (avoiding overloading DISC1's **150 mA** `LD3985` LDO) and keeps I2C pull-ups comfortably above the SSD1306 $0.8\,V_{DD}$ logic-HIGH threshold.

### Q5
What concrete UART baud-rate and button-timing failures occur on STM32F407G-DISC1 if `-DHSE_VALUE=8000000U` is omitted from `platformio.ini`? Show the exact clock ratio and resulting `USART2->BRR` values.

> [!success]- Answer
> - ST HAL defaults to `HSE = 25 MHz` even though DISC1 has an `8 MHz` crystal, a factor of $25 / 8 = \mathbf{3.125\times}$ slow.
> - `USART2->BRR` becomes **`0x473`** (`~36.9 kBd` garbled frames instead of 115 200 Bd), and `SysTick` slows by $3.125\times$ so a 2 s `PA0` hold stretches to **`~6.25 s`**.
> - Adding `-DHSE_VALUE=8000000U` fixes `BRR = 0x16C` (`115 385 Bd`, `+0.16%` error).

### Q6
Specify the UART2 wire protocol between STM32 and ESP32: frame syntax, baud/framing, checksum algorithm (`poly`, `init`, `"123456789"` test vector), and peak Mode 1 link utilization.

> [!success]- Answer
> - Syntax & framing: `$<body>*<CRC>\n` ASCII CSV at **115 200 Bd, 8N1** (`11 520 B/s` capacity).
> - Checksum: **CRC-8/SMBUS** (`poly = 0x07`, `init = 0x00`, check `"123456789" -> 0xF4`).
> - Peak Mode 1 throughput: **`194.0 B/s` (`1.68%` link load)**; 8-target Mode 2 peaks at `110.6 B/s` (`0.96%`).

### Q7
Why is `USART2_IRQn` assigned NVIC priority **5** while `SysTick` has priority **15** on the STM32F407, and how does this interact with the `4 KiB` ring buffer during `~25 ms` OLED flushes?

> [!success]- Answer
> - On ARM Cortex-M NVIC, **smaller priority numbers mean higher urgency**, so `USART2_IRQn` (5) preempts `SysTick` (15) and blocking I2C OLED waits.
> - Incoming RX bytes drain immediately into the `4 KiB` lock-free SPSC ring buffer (`4095 / 11520 ≈ 356 ms` full wire-rate capacity, far above the `25 ms` I2C flush), yielding `DRP:0`.

### Q8
Explain the root cause of the silent `USART2` RX lockup during concurrent STM32 TX and RX, and the exact two-part firmware fix implemented in `app_main.c`.

> [!success]- Answer
> - **Root cause:** Main-loop `HAL_UART_Transmit()` acquires `huart->Lock`; if an RX interrupt fires simultaneously, `HAL_UART_Receive_IT()` inside the ISR returns `HAL_BUSY` and leaves RX unarmed permanently.
> - **Fix:** The ISR sets `s_uart_rx_rearm_needed = true` on `HAL_BUSY`, and `ensure_uart_rx_armed()` runs every main-loop iteration (also checking `RxState == HAL_UART_STATE_READY`) to re-arm RX immediately once TX releases the lock.

### Q9
In `ble_auditor.cpp`, explain why upstream NimBLE-Arduino 1.4.3 inverted `OPN`/`BCN` tags and caused `rc=13` connection failures, and how `adv_is_connectable_fixed()` solved it.

> [!success]- Answer
> - With `CONFIG_BT_NIMBLE_EXT_ADV=0`, NimBLE 1.4.3's `isConnectable()` applies Extended-Advertising bitmasks to legacy HCI event types (`ADV_IND = 0`, `NONCONN_IND = 3`), flipping connectable and non-connectable states.
> - `adv_is_connectable_fixed()` reads `adv->getAdvType()` directly and returns true only for legacy `ADV_IND` or `DIR_IND`.

### Q10
Explain the step-by-step failure chain by which Linux BlueZ's built-in encrypted **BLE MIDI** service (`03b80e5a-...`, handle `0x0015`) caused a dangerous false-negative **`GRADE A - SAFE`** on `LAB-UNSAFE`, and list the firmware countermeasures.

> [!success]- Answer
> - **Failure chain:** NimBLE probed encrypted BLE MIDI (`0x0015`) first $\to$ SMP timeout (`rc=13`) dropped the BLE link (`rc=7 / ENOTCONN`) $\to$ subsequent reads of open `0x180F` / `0xFFF0` returned empty buffers on the dead link and were misclassified as refused reads (`GRADE A - SAFE`).
> - **Countermeasures:** Sort 16-bit services first, filter `0x1800/0x1801/0x180A/MIDI`, call `deleteBond()`, allow up to `3×` reconnects, and emit explicit `ERR_DISCONNECT` instead of silent pass.

### Q11
In Mode 1 (`SUMMARY`), the kit observes `total_devices = 10`, `connectable_devices = 5`, `service_uuids = 8`, and `avg_rssi = -55 dBm`. Compute the exact Mode 1 numeric score and letter grade step by step.

> [!success]- Answer
> - Start score: `100`.
> - Connectable penalty: $\lfloor 35 \times 5 / 10 \rfloor = \lfloor 17.5 \rfloor = \mathbf{-17}$.
> - Service UUID penalty: $\min(35,\ 3 \times 8) = \mathbf{-24}$.
> - Close-density penalty: `avg_rssi = -55 > -60 dBm` AND `conn = 5 >= 3` $\implies \mathbf{-10}$.
> - Final score: $100 - 17 - 24 - 10 = \mathbf{49}$ $\implies$ **Grade `D`** (`40–54`).

### Q12
Why must `scan->setMaxResults(0)` be called on ESP32 during continuous Mode 1 passive scanning?

> [!success]- Answer
> - `NimBLEScan::m_maxResults` defaults to `0xFF` (255), which caches every seen `NimBLEAdvertisedDevice` (including raw 48-bit MAC addresses) inside an internal heap vector.
> - Setting `setMaxResults(0)` frees each record immediately after `onResult()`, preventing both heap exhaustion and raw MAC retention across 60 s salt rotations.

### Q13
During USB bench bring-up before `PA1` was jumpered to `GND`, why did STM32 immediately latch `LOW BATTERY!`, and what exact voltage thresholds govern the battery guard?

> [!success]- Answer
> - Floating CMOS analog input `PA1` drifted to `~2.1 V` — above the **`1.50 V`** bench-bypass threshold (`APP_VBAT_PRESENT_MV`, so the guard assumed a battery was attached) yet below the **`3.20 V`** shutdown threshold (`APP_VBAT_SHUTDOWN_MV`), latching `IDLE` after 3 consecutive 1 s samples.
> - Jumpering `PA1 -> GND` (`0 V <= 1.50 V`) cleanly engages bench bypass; on a real 18650 pack, `< 3.40 V` warns/disarms (`3.45 V` clears with 50 mV hysteresis) and `< 3.20 V` disarms Mode 2 immediately.

### Q14
Summarize the exact boundary in **Table VIII** of `ble_audit_kit_1.3.pdf` between (a) hardware-verified active PoC features and (b) firmware-ready, host-tested planned extensions.

> [!success]- Answer
> - **(a) Verified live on external 5 V battery PoC:** Dual-MCU `UART2` + `I2C3` OLED (`DRP:0 CRC:0`), Mode 1 on-chip SHA-256 hash + 2-button 4-slot UI, and Mode 2 live GATT audits against BlueZ `LAB-UNSAFE` (`GRADE F`, `Battery:77%`) and `LAB-SAFE` (`GRADE A`), with `0` warnings and `17/17` ASan/UBSan tests.
> - **(b) Firmware-ready, host-tested planned extensions (not physically wired/discharge-tested in PoC):** `SPI2` micro-SD FatFs logger (`sd_logger.c`) and custom `18650 + TP4056 + MT3608 + PA1 divider` battery pack (`5.2 h` analytic estimate).

### Q15
In `ssd1306_i2c3.c`, the OLED flushes `1 112 B` at `400 kHz` (`~25 ms`) every `250 ms` (`~10%` CPU). Explain how pressing `PA0` or receiving a Mode 2 verdict still updates the display immediately without waiting up to `250 ms`.

> [!success]- Answer
> - Button presses, mode transitions, low-battery events, and incoming Mode 2 GATT verdicts set `s_oled_dirty = true`.
> - `app_loop()` evaluates `if (s_oled_dirty || (now_ms - s_last_oled_ms) >= OLED_REFRESH_MS)`, triggering an immediate redraw on that loop iteration while keeping idle CPU overhead at `~10%`.
