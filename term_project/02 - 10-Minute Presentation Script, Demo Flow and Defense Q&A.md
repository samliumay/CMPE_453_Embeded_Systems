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

## Part 4 · 15-Question Multiple-Choice Self-Test Quiz

Aşağıdaki 15 soruyu kendi başına çöz, sonra katlı **Answer** kutusunu açıp doğru şıkkı ve yanlış çeldiricilerin neden yanlış olduğunu kontrol et!

### Q1
Why does the kit split execution between an `ESP32-WROOM-32D` and an `STM32F407VG` instead of running everything on one MCU?

- A) Because the STM32F407 has a built-in 2.4 GHz BLE 5.3 radio while the ESP32 lacks GPIO pins.
- B) To isolate BLE radio/connection state machines from blocking OLED/SD I/O and enforce physical privacy (B1) and authorization (B2) trust boundaries.
- C) Because NimBLE cannot run on a dual-core MCU without an external SPI flash controller on STM32.
- D) Because the SSD1306 OLED requires 5 V logic that only the STM32F407 can drive.

> [!success]- Answer
> **B.** Splitting the radio front end (ESP32) from the safety/UI host (STM32) keeps BLE state machines independent of blocking ~25 ms I2C OLED or SD writes and cleanly enforces Boundary B1 (SRAM MAC hash) and Boundary B2 (physical 2 s `PA0` hold).
> - A: Backwards — ESP32 has the 2.4 GHz BLE radio; STM32F407 has no integrated BLE radio.
> - C: NimBLE runs completely inside the ESP32 using its own flash.
> - D: The SSD1306 is powered from 3.3 V (ESP32 `3V3`), not 5 V.

### Q2
In Mode 1 (`PASSIVE_AUDIT`), how does Privacy Boundary **B1** protect nearby third-party BLE devices?

- A) It encrypts raw MAC addresses with AES-128 using a hardcoded key and logs them to the SD card.
- B) It sends active `SCAN_REQ` packets and asks each phone whether it consents to logging.
- C) It hashes each 48-bit MAC on-chip in ESP32 SRAM using `SHA-256(salt || addr)` truncated to 32 bits with a 60 s rotating RAM-only hardware-RNG salt; raw MACs never cross UART2.
- D) It disables BLE scanning completely until `PA0` is held for 2 seconds.

> [!success]- Answer
> **C.** Mode 1 is strictly passive (`0 SCAN_REQ`), hashes 48-bit MACs on-chip with a 16-byte hardware-RNG salt that rotates every 60 s in SRAM, and never sends raw MACs over UART2 to the STM32, OLED, or logs.
> - A: Hardcoded keys are reversible and raw MACs are never logged to SD.
> - B: Mode 1 uses `setActiveScan(false)` (zero `SCAN_REQ`), and BLE has no consent packet.
> - D: Mode 1 starts automatically at boot (orange LED `PD13`); 2 s `PA0` hold arms Mode 2.

### Q3
How is Mode 2 (`GATT_SECURITY_CHECK`) physically authorized (**Boundary B2**), and which target scope has Priority 1?

- A) Automatic background connection to every nearby device; NVS allowlist has Priority 1.
- B) Holding STM32 `PA0` for 2 seconds (red LED `PD14`); Priority 1 is the device highlighted by `>` in the 4-slot OLED table (cycled with ESP32 `BOOT`), falling back to the ≤ 8-entry NVS allowlist only if the table is empty.
- C) Short-pressing `PA0` (< 2 s); Priority 1 is the strongest RSSI beacon even if non-connectable.
- D) Sending a GATT write command from a smartphone app to the ESP32.

> [!success]- Answer
> **B.** Boundary B2 requires holding STM32 `PA0` for 2 s (red `PD14`). Priority 1 audits the OLED-highlighted target (`BOOT` scrolls `>`), and Priority 2 falls back to the NVS allowlist (`<= 8` MACs) only when the 4-slot table is empty.
> - A: Mode 2 never probes ambient devices automatically, and OLED selection beats NVS fallback.
> - C: A short press on `PA0` toggles `NEARBY`/`SUMMARY` (or disarms Mode 2).
> - D: The ESP32 is a non-advertising Central; it cannot be commanded over BLE.

### Q4
Why is the SSD1306 OLED wired to STM32 **`I2C3` (`PA8/PC9`)** and powered from **ESP32 `3V3`** instead of `I2C1` (`PB6/PB9`) and Discovery `3V`?

- A) `I2C1` does not support 400 kHz Fast Mode, and Discovery `3V` is actually 5 V.
- B) `I2C1` (`PB6/PB9`) is wired to the onboard CS43L22 audio DAC on DISC1, and ESP32's 1 A `AMS1117` avoids overloading DISC1's 150 mA `LD3985` while keeping pull-ups above the SSD1306 $0.8\,V_{DD}$ threshold.
- C) `PA8` and `PC9` are the only analog pins on STM32F407, and SSD1306 uses ADC signaling.
- D) ESP32 `3V3` provides 12 V required by the OLED charge pump.

> [!success]- Answer
> **B.** `PB6/PB9` (`I2C1`) connect permanently to the Discovery board's CS43L22 audio DAC, so `I2C3` (`PA8/PC9`, `FT`) avoids bus conflict. Powering the OLED from ESP32's 1 A `AMS1117` avoids loading DISC1's 150 mA `LD3985` and keeps pull-ups comfortably above SSD1306's $0.8\,V_{DD}$ logic threshold.
> - A: `I2C1` supports 400 kHz, and DISC1 `3V` is ~3.0 V, not 5 V.
> - C: `PA8/PC9` are used in `AF4` open-drain digital I2C mode, not analog ADC mode.
> - D: ESP32 `3V3` is 3.3 V; the SSD1306 has an internal charge pump enabled by command `0x8D, 0x14`.

### Q5
What happens on the STM32F407G-DISC1 if `-DHSE_VALUE=8000000U` is omitted from `platformio.ini`?

- A) The code refuses to compile with a linker error in `STM32F407XX_FLASH.ld`.
- B) ST HAL defaults to 25 MHz HSE despite the 8 MHz crystal, causing `USART2->BRR = 0x473` (`~36.9 kBd` garbled UART) and stretching the 2 s `PA0` hold to `~6.25 s`.
- C) The STM32 overclocks itself to 525 MHz and destroys the Flash memory.
- D) Only I2C3 stops working while UART2 stays at exactly 115200 Bd.

> [!success]- Answer
> **B.** Because $25\text{ MHz} / 8\text{ MHz} = 3.125$, HAL computes dividers $3.125\times$ too large: UART drops to $115200 / 3.125 \approx 36.9\text{ kBd}$ (`BRR=0x473`) and `SysTick` runs $3.125\times$ slow (2 s hold takes ~6.25 s). Adding `-DHSE_VALUE=8000000U` yields `BRR=0x16C` (`115 385 Bd`, `+0.16%`).
> - A: It compiles cleanly with zero errors — that's why it only surfaced during hardware bring-up!
> - C: The actual crystal is *slower* than assumed (8 MHz vs 25 MHz), so the system runs *slower*, not faster.
> - D: Both `USART2` and `SysTick` (all clock-derived timings) are affected.

### Q6
Which statement accurately describes the UART2 wire protocol between STM32 and ESP32?

- A) Raw binary structs at 9600 Bd with no checksum, consuming 85% of wire capacity.
- B) `$<body>*<CRC>\n` ASCII CSV frames at 115 200 Bd 8N1 protected by CRC-8/SMBUS (`poly=0x07`, `init=0x00`), peaking at 194.0 B/s (**1.68%** link load) in Mode 1.
- C) JSON over WebSockets at 1 MBd with SHA-256 HMAC per line.
- D) SPI Mode 3 packets framed by `PB12` chip select.

> [!success]- Answer
> **B.** Both MCUs exchange `$<body>*XX\n` frames at 115 200 Bd 8N1 using CRC-8/SMBUS (`0x07`, init `0x00`, `"123456789" -> 0xF4`). Mode 1 peaks at `194.0 B/s` out of `11 520 B/s` (`1.68%` load).
> - A: It uses ASCII CSV with CRC-8 at 115 200 Bd and uses < 2% bandwidth.
> - C: No JSON/WebSockets on the MCU UART link; JSON/HTTP is only in the Linux BlueZ web UI (`:8765`).
> - D: SPI2 (`PB12–PB15`) is for the planned micro-SD card, not the ESP32 link.

### Q7
Why is `USART2_IRQn` configured with NVIC priority **5** while `SysTick` has priority **15** on the STM32F407?

- A) Because on ARM Cortex-M, larger priority numbers preempt smaller ones, so SysTick preempts UART.
- B) Because on ARM Cortex-M, **smaller priority numbers have higher priority**, allowing `USART2` RX interrupts to preempt blocking 25 ms I2C OLED/SysTick waits and drain bytes into the 4 KiB ring buffer with zero drops.
- C) Because priority 5 disables interrupts during `app_loop()`.
- D) Because `USART2` only works if its priority matches its Alternate Function number (`AF7`).

> [!success]- Answer
> **B.** On ARM Cortex-M NVIC, lower numeric priority = higher urgency (`5` preempts `15`). Thus RX bytes are captured immediately into the 4 KiB SPSC ring buffer even during ~25 ms I2C OLED flushes, achieving `DRP:0`.
> - A: Reverses Cortex-M NVIC priority ordering.
> - C: Priority 5 enables preemptive servicing; it does not disable interrupts.
> - D: NVIC priority and GPIO Alternate Function (`AF7`) are completely unrelated.

### Q8
How did `app_main.c` permanently fix the silent UART2 RX lockup that occurred during concurrent STM32 TX and RX?

- A) By replacing interrupts with `HAL_Delay(100)` polling loops.
- B) By lowering the baud rate to 1200 Bd so TX and RX never overlap.
- C) By setting `s_uart_rx_rearm_needed = true` whenever `HAL_UART_Receive_IT()` in the ISR returns `HAL_BUSY` (while `HAL_UART_Transmit()` holds `huart->Lock`), and calling `ensure_uart_rx_armed()` every main-loop iteration.
- D) By resetting the entire STM32 MCU after every transmitted `$CMD,MODE` frame.

> [!success]- Answer
> **C.** Concurrent `HAL_UART_Transmit()` holds `huart->Lock`, causing ISR `HAL_UART_Receive_IT()` to fail with `HAL_BUSY`. Flagging `s_uart_rx_rearm_needed` and re-arming in `ensure_uart_rx_armed()` (plus checking `RxState == HAL_UART_STATE_READY`) eliminates permanent RX lockup.
> - A & B: Neither solves `huart->Lock` contention and polling loses bytes during I2C flushes.
> - D: Resetting the MCU would wipe state and reboot into Mode 1.

### Q9
In `ble_auditor.cpp`, why did NimBLE-Arduino 1.4.3 initially invert `OPN` and `BCN` tags and fail to connect to connectable targets (`rc=13`)?

- A) The ESP32 2.4 GHz antenna was disconnected.
- B) With `CONFIG_BT_NIMBLE_EXT_ADV=0`, upstream `isConnectable()` tests Extended-Advertising bitmasks against legacy HCI event types (`ADV_IND=0`, `NONCONN_IND=3`), inverting the result.
- C) The STM32 inverted the `connectable` bit during CRC-8 calculation.
- D) Linux BlueZ only sends non-connectable advertisements in `LAB-UNSAFE` mode.

> [!success]- Answer
> **B.** Upstream NimBLE-Arduino 1.4.3's `isConnectable()` misinterprets legacy HCI event types with Extended-Adv bitmasks when `EXT_ADV=0`. Reading `adv->getAdvType()` directly (`ADV_IND` or `DIR_IND`) in `adv_is_connectable_fixed()` fixed both the OLED tags and Mode 2 targeting.
> - A, C, D: All factually incorrect; the bug was strictly in upstream NimBLE's `isConnectable()` helper.

### Q10
Why did the Linux BlueZ built-in encrypted **BLE MIDI** service (`03b80e5a-...`, handle `0x0015`) cause a dangerous false-negative **`GRADE A - SAFE`** on `LAB-UNSAFE`?

- A) Because BLE MIDI automatically encrypts the Battery Service `0x180F` on Linux.
- B) Because NimBLE read handle `0x0015` first, hit SMP timeout (`rc=13`), and dropped the link (`rc=7`); subsequent reads of `0x180F`/`0xFFF0` returned empty buffers on the dead link and were mistaken for refused reads.
- C) Because `LAB-UNSAFE` uses `encrypt-authenticated-read` on `0x2A19`.
- D) Because the OLED display cannot print the letter `F`.

> [!success]- Answer
> **B.** Reading encrypted MIDI (`0x0015`) first dropped the connection (`rc=13 -> rc=7`), so subsequent `readValue()` calls on open `0x180F`/`0xFFF0` returned empty buffers — indistinguishable from an auth refusal unless filtered/reconnected/tracked via `ERR_DISCONNECT`.
> - A: BLE MIDI does not encrypt other GATT services.
> - C: `LAB-UNSAFE` uses plain `read`, not `encrypt-authenticated-read`.
> - D: The OLED prints `GRADE F - EXPOSED!` cleanly.

### Q11
In Mode 1 (`SUMMARY`), suppose the kit sees `total_devices = 10`, `connectable_devices = 5`, `service_uuids = 8`, and `avg_rssi = -55 dBm`. What is the Mode 1 room score and letter grade?

- A) Score `100` → Grade `A`
- B) Score `85` → Grade `A`
- C) Score `49` → Grade `D`
- D) Score `25` → Grade `F`

> [!success]- Answer
> **C.** Using Section V.C's formula:
> - Start at `100`.
> - Connectable penalty: $\lfloor 35 \times 5 / 10 \rfloor = \lfloor 17.5 \rfloor = 17$.
> - Service UUID penalty: $\min(35,\ 3 \times 8) = 24$.
> - Close-density penalty: `avg_rssi = -55 > -60 dBm` AND `conn = 5 >= 3` → `-10`.
> - Total: $100 - 17 - 24 - 10 = \mathbf{49}$ → **`D`** (`40–54`).
> - A, B, D: Incorrect arithmetic or missing one of the three penalty terms.

### Q12
Why must `scan->setMaxResults(0)` be called on ESP32 during continuous Mode 1 passive scanning?

- A) To disable BLE scanning completely after 0 seconds.
- B) Because `NimBLEScan::m_maxResults` defaults to `0xFF`, which caches every seen advertiser (including raw MAC addresses) in ESP32 heap RAM; `0` frees each record immediately after `onResult()`.
- C) Because NimBLE crashes if `maxResults` is greater than 4 (the OLED slot count).
- D) To force active `SCAN_REQ` packets on every channel.

> [!success]- Answer
> **B.** Setting `setMaxResults(0)` prevents NimBLE from retaining an internal vector of up to 255 `NimBLEAdvertisedDevice` objects (which would leak RAM and retain raw third-party MAC addresses across salt rotations).
> - A: `scan->start(0, ...)` controls scan duration (0 = continuous), not `setMaxResults(0)`.
> - C: `0xFF` (255) is valid in NimBLE; the issue is heap/MAC retention, not a hard limit of 4.
> - D: Active scanning is controlled by `setActiveScan(false)`, not `setMaxResults(0)`.

### Q13
Why did the STM32 immediately latch `LOW BATTERY!` during early USB bench testing before `PA1` was jumpered to `GND`?

- A) Because USB supplies only 3.0 V to the 5 V rail.
- B) Because floating `PA1` drifted to `~2.1 V` — above the `1.5 V` bench-bypass threshold (so the guard thought a battery was present) but below the `3.20 V` shutdown threshold.
- C) Because `ADC1` was configured for 8-bit resolution instead of 12-bit.
- D) Because `PA1` is wired internally to the red LED `PD14`.

> [!success]- Answer
> **B.** An unconnected (floating) CMOS analog pin picks up noise around `~2.1 V`. Since `2.1 V > 1.50 V` (`APP_VBAT_PRESENT_MV`), the battery guard activated; since `2.1 V < 3.20 V` (`APP_VBAT_SHUTDOWN_MV`), 3 consecutive samples latched `IDLE`. Jumpering `PA1 -> GND` (`0 V <= 1.50 V`) keeps the bench bypass active cleanly.
> - A, C, D: All incorrect; USB supplies 5 V, `ADC1` is 12-bit, and `PA1` is not tied to `PD14`.

### Q14
Which hardware/evaluation statement accurately matches **Table VIII** (Verified PoC vs. Planned Extensions) in `ble_audit_kit_1.3.pdf`?

- A) Both the SPI2 micro-SD logger and the 18650/MT3608 boost pack were soldered and discharge-tested for 5.2 hours on hardware.
- B) Dual-MCU UART2 + OLED (`DRP:0 CRC:0`), Mode 1 hash + 4-slot UI, and Mode 2 `LAB-UNSAFE` (Grade F, 77%) vs `LAB-SAFE` (Grade A) were verified live on external 5 V battery power; SPI2 micro-SD and the 18650+MT3608+PA1 pack remain firmware-ready, host-tested planned extensions.
- C) Neither STM32 nor ESP32 was ever powered from a battery; all tests ran only on PC mocks.
- D) `LAB-WEAK` was verified live on hardware while `LAB-SAFE` was only simulated.

> [!success]- Answer
> **B.** Table VIII explicitly draws this honest scope boundary: live 5 V battery hardware verification covers UART2+OLED, Mode 1 2-button UI, and Mode 2 `UNSAFE` vs `SAFE` (`0` warnings, `17/17` ASan/UBSan tests), while SPI2 micro-SD (`sd_logger.c`) and the custom `18650+MT3608+PA1` pack are firmware-ready, host-tested planned extensions.
> - A: 5.2 h is an analytic datasheet calculation (eq. 1), not a hardware discharge test.
> - C: Live battery-powered hardware demos were recorded and verified.
> - D: Reversed — `LAB-SAFE` and `LAB-UNSAFE` were verified live, while `LAB-WEAK` was exercised in the protocol/UI test suite.

### Q15
In `ssd1306_i2c3.c`, the OLED driver flushes `1 112 B` per frame at `400 kHz` I2C every `250 ms` (~25 ms per flush). Why does pressing `PA0` or receiving a Mode 2 verdict still update the OLED instantaneously without waiting up to 250 ms?

- A) Because `PA0` triggers DMA directly to the SSD1306 over SPI2.
- B) Because the firmware raises `s_oled_dirty = true` on button actions, mode changes, low-battery transitions, and Mode 2 GATT results, causing `app_loop()` to redraw immediately on that iteration.
- C) Because `I2C3` automatically switches to 10 MHz when `PA0` is pressed.
- D) Because the ESP32 writes directly to the OLED over UART2.

> [!success]- Answer
> **B.** `app_loop()` checks `if (s_oled_dirty || (now_ms - s_last_oled_ms) >= OLED_REFRESH_MS)`, so routine periodic updates cost only `~10%` CPU (`25 ms / 250 ms`), while user presses and Mode 2 results redraw immediately via `s_oled_dirty`.
> - A, C, D: OLED is driven strictly by STM32 over 400 kHz I2C3 (no SPI2 DMA, no 10 MHz I2C, and ESP32 has no direct OLED connection).
