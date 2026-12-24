---
course: CMPE 453 Embedded Systems
type: term-project
title: "CMPE 453 Term Project: Portable BLE Security Awareness & Defensive Audit Kit — Hardware-Software Architecture"
tags: [cmpe453, term-project, stm32, esp32, ble, uart, i2c, spi, adc, interrupts]
related:
  - "[[01 - Paper Walkthrough (ble_audit_kit_1.3)]]"
  - "[[02 - 10-Minute Presentation Script, Demo Flow and Defense Q&A]]"
---

# CMPE 453 Term Project · Hardware–Software Architecture & Step-by-Step Walkthrough

> [!summary] Proje Tek Cümlede (In Short)
> Harici **5 V pil** ile taşınabilir çalışan, **çift mikrodenetleyicili** (`ESP32-WROOM-32D` + `STM32F407VG Discovery`) **tamamen savunmacı** bir **BLE Güvenlik Farkındalık ve Uyumluluk Denetim Kiti**:
> - **Mode 1 (`PASSIVE_AUDIT`)**: Etraftaki BLE reklamlarını sıfır `SCAN_REQ` göndererek pasif dinler, 48-bit MAC adreslerini ESP32 SRAM içinde **60 sn'de bir dönen tuzla SHA-256** özetine çevirir (ham MAC asla UART'a veya OLED'e çıkmaz) ve 4 slotlu canlı cihaz listesi + A–F oda puanı gösterir.
> - **Mode 2 (`GATT_SECURITY_CHECK`)**: Sadece operatörün `BOOT` (`GPIO0`) ile seçip `PA0` butonuna **2 saniye** basılı tutarak onayladığı hedefe (veya liste boşsa NVS izin listesindeki en fazla 8 cihaza) eşleşmesiz (unauthenticated) salt-okunur GATT sorgusu yapar, okunan veriyi anında siler ve OLED ekranda **GRADE A–F** verir.
> - **Saldırı kodu yok:** MITM proxy, MAC spoofing, cihaz klonlama, HID tuş enjeksiyonu veya GATT yazma fuzzing'i kesinlikle içermez.
> - **Navigasyon:** Makale incelemesi → [[01 - Paper Walkthrough (ble_audit_kit_1.3)]] · 10 dk Sunum & Jüri Q&A → [[02 - 10-Minute Presentation Script, Demo Flow and Defense Q&A]].

---

## 1. Sistem Mimarisi ve Uçtan Uca Veri Akışı (Why Dual-MCU?)

![[cheatsheet_block_diagram.png]]

![[paper_v13_fig1_architecture.png]]

**Bu mimaride ne denmek isteniyor?**
Proje, klasik "her şeyi tek mikrodenetleyicide yap" yaklaşımı yerine işi **iki fiziksel işlemciye** böler:
1. **Radyo Ön Ucu (`ESP32-WROOM-32D`)**: 2.4 GHz BLE 4.2 radyosunu ve **NimBLE-Arduino 1.4.3** yığınını tek başına taşır. İki çekirdeklidir (Core 0: BLE tarama/radyo callback'leri; Core 1: Arduino `loop()`, UART2 protokolü, USB izin listesi konsolu).
2. **Güvenlik ve Arayüz Konağı (`STM32F407VGT6` — `STM32F407G-DISC1`)**: 168 MHz ARM Cortex-M4F çekirdeği üzerinde fiziksel güvenlik kapısını (`PA0` 2 sn basılı tutma), kesme tabanlı **4 KiB lock-free SPSC ring buffer** UART2 alıcısını, CRC-8 doğrulayıcıyı, A–F derecelendirme motorunu, `I2C3` SSD1306 OLED sürücüsünü, `PA1` ADC pil korumasını ve hazır (planned extension) `SPI2` micro-SD CSV kayıtçısını yönetir.

**Neden tek ESP32 yerine çift MCU kullanıldı?**
- **Zamanlama İzolasyonu (Timing Isolation):** `I2C3` OLED ekran yenilemesi (`~25 ms`) veya `SPI2` SD kart `f_sync()` gecikmeleri bloke edici (blocking) I/O işlemleridir. Bunları STM32'ye ayırmak, ESP32 üzerindeki 2.4 GHz BLE bağlantı durum makinesinin (connection interval & SMP timeout) hiçbir zaman UI/depolama yüzünden kilitlenmemesini sağlar.
- **Fiziksel Güvenlik Sınırı (Hardware Trust Boundaries):**
  - **Sınır B1 (Privacy Boundary — ESP32 SRAM):** Üçüncü şahısların ham 48-bit MAC adresleri ESP32 SRAM dışına **asla** çıkmaz. UART2 kablosundan yalnızca toplu sayılar ve 11 karakterlik genel isimler (veya `#XXXX` tuzlu etiketler) geçer.
  - **Sınır B2 (Authorization Boundary — Fiziksel 2 Buton):** ESP32 kendi başına Mode 2'ye geçemez; STM32 üzerindeki fiziksel `PA0` butonunun 2 saniye basılı tutulması ve `$CMD,MODE,2*XX\n` komutunun gelmesi şarttır.
- **CMPE 453 Müfredat Uyumu:** STM32F407G-DISC1 dersin ana ARM platformudur; bu mimari UART, I2C, SPI, ADC, kesmeler (NVIC), zamanlayıcılar (SysTick) ve ARM GPIO konularının tamamını gerçek bir sistemde birleştirir.

### Uçtan Uca Veri Akışı (Adım Adım)

| Bağlantı / Aşama | Arayüz & Parametre | Akan Veri / Sorumluluk |
|---|---|---|
| **BlueZ Lab Target $\leftrightarrow$ ESP32-WROOM-32D** | 2.4 GHz BLE (`GAP Adv` / `GATT Read`, `ble_lab_peripheral.py` + Web UI `:8765`) | Core 0 pasif NimBLE tarama (`0 SCAN_REQ`); Core 1 60 s tuzlu SHA-256 hash (**B1**) ve fiziksel onaylı Mode 2 GATT okuma |
| **ESP32 $\to$ STM32F407VG Host** | `UART2` (`GPIO17 -> PA3`, 115200 Bd 8N1, CRC-8/SMBUS) | `$TEL,AUDIT` / `DEV` / `GATT` / `STAT` çerçeveleri $\to$ `USART2` ISR (öncelik 5) $\to$ `4 KiB` lock-free ring buffer $\to$ A–F derecelendirici |
| **STM32F407VG $\to$ ESP32** | `UART2` (`PA2 -> GPIO16`, 115200 Bd 8N1, CRC-8/SMBUS) | Fiziksel 2 sn `PA0` onayı (**B2**) sonrası `$CMD,MODE,0|1|2*XX` komutları |
| **STM32F407VG $\to$ SSD1306 OLED** | `I2C3` (`PA8/PC9`, 400 kHz Fast Mode, `0x3C`) | `128×64` (`21×8` karakter) canlı `NEARBY` / `SUMMARY` / `SEC-CHK` ekranları (`~25 ms` flush) |
| **STM32F407VG $\dashrightarrow$ micro-SD (Planlı)** | `SPI2` (`PB12–15`, 10.5 MHz Mode 0, FatFs) | `sd_logger.c` (`ble_audit.csv`, host-tested; PoC'da kablolanmadı) |

> [!question]- Check 1.1: Çift-MCU (ESP32 + STM32F407) mimarisinin tek bir ESP32 kullanmaya kıyasla sağladığı iki temel mühendislik/güvenlik avantajı nedir?
> 1. **Zamanlama ve görev izolasyonu:** OLED (`~25 ms` I2C flush) ve olası SD kart yazma gecikmeleri STM32 tarafında kalır; ESP32'deki BLE radyo/bağlantı durum makinesi bloklanmaz.
> 2. **Fiziksel güvenlik sınırları (B1 & B2):** Ham MAC adresleri ESP32 SRAM sınırında (B1) kalıp UART'a sızmaz; aktif GATT denetimi (Mode 2) ise STM32'deki fiziksel 2 sn `PA0` onayı (B2) olmadan tetiklenemez.

---

## 2. Donanım Bağlantıları, Pin Bütçesi ve Güç Zinciri

![[paper_v13_tab1_pinmap.png]]

![[paper_v13_fig1_architecture.png]]

**Bu şemada ve tabloda ne denmek isteniyor?**
Table I ile Figure 1 (`ble_audit_kit_1.3.pdf`) birlikte okunduğunda **doğrulanmış aktif PoC kablolaması** (kesintisiz çizgiler) ile **firmware'i hazır planlı genişletmeler (SPI2 SD + 18650 boost paketi, kesikli çizgiler)** ve **B1/B2 salt-savunmacı güven sınırları** (sıfır MITM/röle/saldırı kodu) net biçimde ayrılır. Her bir pin seçiminin arkasında somut bir donanım kısıtı (datasheet kuralı) vardır:

### 2.1 Kesin Pin Haritası (`main.c` & `stm32f4xx_hal_msp.c`)

| Alt Sistem | STM32F407G-DISC1 Pini | Alternate Function / Mod | Karşı Uç (Peer) | Neden Bu Pin / Teknik Detay |
|---|---|---|---|---|
| **UART2 TX** (`STM→ESP`) | `PA2` (`FT`) | `GPIO_AF7_USART2`, `AF_PP`, Pull-Up | ESP32 `GPIO16` (`RX2`) | 115200 Bd 8N1 `$CMD,MODE,...` gönderir |
| **UART2 RX** (`ESP→STM`) | `PA3` (`FT`) | `GPIO_AF7_USART2`, `AF_PP`, Pull-Up | ESP32 `GPIO17` (`TX2`) | Telemetry alır; `USART2_IRQn` öncelik **5** |
| **OLED I2C3 SCL** | `PA8` (`FT`) | `GPIO_AF4_I2C3`, `AF_OD`, No-Pull | SSD1306 `SCL` | 400 kHz Fast Mode; **I2C1 (`PB6/PB9`) onboard CS43L22 audio DAC'a bağlı olduğu için I2C3 seçildi!** |
| **OLED I2C3 SDA** | `PC9` (`FT`) | `GPIO_AF4_I2C3`, `AF_OD`, No-Pull | SSD1306 `SDA` | Open-Drain; harici pull-up'lar OLED modülü üstünde |
| **OLED 3.3 V** | DISC1 `3V` **KULLANILMAZ** | Güç hattı | **ESP32 `3V3` pini** | ESP32 `AMS1117` **1 A** verir (DISC1 `LD3985` sadece **150 mA**!); ayrıca pull-up'ları SSD1306'nın $0.8\,V_{DD}$ eşiğinin üstünde tutar |
| **User Button** | `PA0` | `GPIO_MODE_INPUT`, `NOPULL` | Onboard B1 (active-HIGH, pull-down'lı) | Kısa basış (`<2 s`): sayfa değiştir / disarm; **2 sn basılı tutma**: Mode 2 arm/disarm |
| **ESP32 Cursor Btn** | — | `INPUT_PULLUP` (active-LOW) | ESP32 `GPIO0` (`BOOT`) | Mode 1'de `>` imlecini 4 slot arasında kaydırır (50 ms debounce) |
| **Durum LED'leri** | `PD12`, `PD13`, `PD14`, `PD15` | `GPIO_MODE_OUTPUT_PP` | Onboard LD4/LD3/LD5/LD6 | Yeşil=`IDLE`, Turuncu=`Mode 1`, Kırmızı=`Mode 2`, Mavi=`UART 80 ms pulse` / `4 Hz low-batt` |
| **Pil ADC Girişi** | `PA1` | `ADC1_IN1`, `GPIO_MODE_ANALOG` | Bench PoC: **`GND` jumper**; 18650: `10k/10k` bölücü | 12-bit, 84-cycle örnekleme; `<= 1.50 V` ise bench bypass |
| **micro-SD (Planned)** | `PB13/14/15` (`AF5`), `PB12` (`CS`) | `SPI2` Master Mode 0, `/4` = `10.5 MHz` | micro-SD `SCK/MISO/MOSI/CS` | Firmware (`sd_logger.c`) yazılı ve host-tested; PoC'da fiziksel kablolanmadı |

### 2.2 3.3 V / 3.0 V Lojik Seviye Analizi (Neden Level Shifter Yok?)
STM32F407G-DISC1'de 5 V girişi bir `LD3985M33R` LDO ve bir `BAT60J` Schottky diyottan geçtiği için kartın $V_{DD}$ gerilimi yaklaşık **$3.0\text{ V}$** olur; ESP32 ise `AMS1117` üzerinden **$3.3\text{ V}$** ile çalışır.
- **ESP32 → STM32 (`GPIO17 → PA3`):** ESP32 çıkışı $3.3\text{ V}$ verir. STM32 `PA3` pini datasheet'te **5 V-tolerant (`FT`)** olduğu için tamamen güvenlidir.
- **STM32 → ESP32 (`PA2 → GPIO16`):** STM32 datasheet'ine göre çıkış HIGH gerilimi en kötü durumda $V_{OH} \ge V_{DD} - 0.4\text{ V} = 3.0 - 0.4 = \mathbf{2.6\text{ V}}$'tur. ESP32'nin CMOS giriş eşiği $V_{IH} \ge 0.75\,V_{DD} = 0.75 \times 3.3 = \mathbf{2.475\text{ V}}$'tur. $2.6\text{ V} > 2.475\text{ V}$ sağlandığından seviye dönüştürücüye gerek kalmadan güvenilir haberleşme kurulur!

### 2.3 Güç Bütçesi ve Çalışma Süresi Analizi

![[paper_v13_tab2_power_budget.png]]

- **Doğrulanmış Aktif PoC (Harici 5 V Pil Paketi, SD yok):** Nominal **$257\text{ mA}$** (min $170\text{ mA}$, max $383\text{ mA}$). En büyük iki tüketici ESP32 BLE alıcı/istemci (`115 mA` nom.) ve 168 MHz STM32F407 (`87 mA` nom.)'dir.
- **Planlanan Tam Genişletme (+SPI2 SD + 18650/TP4056/MT3608):** Nominal **$267\text{ mA}$** ($177\text{–}414\text{ mA}$). $2450\text{ mAh}$ / $3.7\text{ V}$ 18650 hücre ($u = 0.9$ kullanılabilir kapasite, $\eta = 0.85$ boost verimi) için analitik çalışma süresi:
$$t = \frac{C \cdot V_{\text{nom}} \cdot u}{V_{\text{rail}} \cdot I_{\text{rail}} / \eta} = \frac{2.45\text{ Ah} \cdot 3.7\text{ V} \cdot 0.9}{5\text{ V} \cdot 0.267\text{ A} / 0.85} \approx \mathbf{5.2\text{ saat}} \quad (3.2\text{–}8.3\text{ saat aralığı})$$

> [!warning] Kritik Donanım Güvenlik Kuralı (Back-Feeding)
> Harici 5 V pil paketi `DISC1 5V` ve `ESP32 VIN` pinlerine bağlıyken **her iki USB kablosu da mutlaka çıkarılmalıdır**. Aksi halde ortak 5 V hattı üzerinden laptop USB portuna veya Discovery LDO'suna ters akım (back-feeding) basılabilir.

> [!question]- Check 2.1: SSD1306 OLED neden STM32'nin `I2C1` (`PB6/PB9`) portuna değil `I2C3` (`PA8/PC9`) portuna bağlandı ve gücü neden Discovery `3V` yerine ESP32 `3V3` pininden alındı?
> 1. **Bus çakışması:** `STM32F407G-DISC1` kartında `I2C1` (`PB6/PB9`) pinleri yerleşik **CS43L22 audio DAC** yongasına kalıcı olarak bağlıdır; `I2C3` (`PA8/PC9`) ise boşta ve 5 V-tolerant (`FT`) pinlerdir.
> 2. **Regülatör akım sınırı ve I2C eşiği:** Discovery kartının `LD3985` LDO'su en fazla `150 mA` verebilir (ve diyot sonrası `~3.0 V` üretir), oysa ESP32'nin `AMS1117` regülatörü `1 A` kapasiteli temiz `3.3 V` verir ve OLED I2C pull-up'larını SSD1306'nın $0.8\,V_{DD}$ mantıksal HIGH eşiğinin üstünde tutar.

> [!question]- Check 2.2: `PA2 (STM32) -> GPIO16 (ESP32)` hattında STM32 yaklaşık $3.0\text{ V}$ ile beslenirken ESP32 $3.3\text{ V}$ ile besleniyor. Neden ek bir level shifter gerekmiyor?
> STM32 datasheet'ine göre $V_{OH} \ge V_{DD} - 0.4 = 2.6\text{ V}$ garanti edilir; bu değer ESP32'nin minimum giriş HIGH eşiği olan $V_{IH} = 0.75 \times 3.3 = 2.475\text{ V}$'un üzerindedir. Ters yönde (`GPIO17 -> PA3`) ise `PA3` 5 V-tolerant (`FT`) olduğu için `3.3 V` sinyal güvenlidir.

---

## 3. ESP32-WROOM-32D NimBLE Firmware (Dual-Core, B1 & Mode 1/2)

ESP32 firmware'i `code/esp32_ble_node/` altında PlatformIO (`espressif32@^6.10.0`, Arduino core 2.x, **NimBLE-Arduino 1.4.3**) ile 4 modüle bölünmüştür: `ble_auditor.cpp`, `uart_protocol.cpp`, `allowlist_nvs.cpp`, `usb_console.cpp` + `main.cpp`.

### 3.1 Çift Çekirdek Senkronizasyonu (`Core 0` vs `Core 1`)
ESP32'de NimBLE tarama geri çağrıları (`AuditScanCallbacks::onResult()`) **Core 0**'da çalışırken, Arduino `loop()` (mod geçişleri, tuz döndürme, UART2 gönderimi, `BOOT` butonu, Mode 2 bağlantıları) **Core 1**'de çalışır.
- Tüm paylaşımlı veriler (`s_salt[16]`, `s_mode`, 1 saniyelik deduplikasyon sayaçları, 4 slotluk `s_slots[]` tablosu, seçim durumu `s_sel_*` ve allowlist eşleşmeleri) FreeRTOS spinlock'u (`static portMUX_TYPE s_ble_mux`) ile korunur (`portENTER_CRITICAL` / `portEXIT_CRITICAL`).
- NVS (Flash) yazma işlemleri uzun sürdüğü için **asla** kritik bölge (spinlock) içinde yapılmaz.

### 3.2 Mode 1 (`PASSIVE_AUDIT`) ve Gizlilik Sınırı B1
1. **Tam Pasif Tarama:** `scan->setActiveScan(false)` (sıfır `SCAN_REQ` paketi), `interval = 100 ms`, `window = 99 ms` (~%99 dinleme görev çevrimi), `setDuplicateFilter(false)`, **`setMaxResults(0)`** (tarama sonuçlarının heap'te birikip ham MAC saklamasını engeller!).
2. **Anında Çip-İçi Anonimleştirme (B1):** Her reklam paketindeki 6 baytlık ham MAC adresi `hash_ble_addr_anonymized()` fonksiyonunda 16 baytlık donanım-RNG tuzu ile birleştirilip `mbedtls_sha256` ile özetlenir ve ilk 32 bit'e kesilir:
   $$\text{tag}_{32} = \text{Trunc}_{32}\!\Big(\text{SHA-256}\big(\text{salt}_{16} \parallel \text{addr}_6\big)\Big)$$
   Tuz yalnızca SRAM'de yaşar ve her **60 saniyede bir** (`AUDIT_HASH_ROTATE_MS = 60000`) yenilenir.
3. **Sabit Yerinde (In-Place) 4-Slotlu OLED Tablosu:** Satırların göz önünde zıplamasını önlemek için `update_nearby_slots_locked()` şu kuralı uygular:
   - `-82 dBm` altındaki uzak cihazları yok sayar; her slotun **15 sn TTL** ömrü vardır.
   - Zaten tabloda olan cihaz kendi satırında güncellenir.
   - Yeni cihaz önce boş/süresi dolmuş slota, yoksa seçili olmayan en zayıf `BCN` (non-connectable) slota, o da yoksa mevcut seçili olmayan en zayıf slottan **en az +12 dB daha güçlü** ise onun yerine geçer.
   - İsimsiz cihazlar `#XXXX` (32-bit tuzlu etiketin alt 16 biti) şeklinde gösterilir; böylece OLED ekranında ham MAC görünmez.
4. **Upstream NimBLE 1.4.3 `isConnectable()` Düzeltmesi:** `CONFIG_BT_NIMBLE_EXT_ADV=0` iken NimBLE'ın kendi `isConnectable()` fonksiyonu legacy HCI olay tiplerini (`ADV_IND=0`, `NONCONN_IND=3`) yanlış bitmask ile test edip ters sonuç verir. `adv_is_connectable_fixed()` doğrudan `adv->getAdvType()` kontrol ederek `OPN`/`BCN` etiketlerini doğru üretir.

### 3.3 Mode 2 (`GATT_SECURITY_CHECK`) — Kontrollü Salt-Okunur Denetim
Radyo, `setSecurityAuth(false, false, false)` ve `BLE_HS_IO_NO_INPUT_OUTPUT` (no-MITM, no-bond, non-advertising Central) olarak başlatılır:
1. **Hedef Seçimi (B2):** Öncelik 1: OLED'de `>` ile işaretli slot. Öncelik 2 (sadece tablo boşsa): USB konsolundan (`pick`, `allow <#|mac>`, `remove <#>`) NVS'ye kaydedilmiş en fazla 8 izinli cihaz (Mode 2 silahlıyken konsoldan ekleme bloklanır).
2. **Bağlantı ve Servis Hazırlığı:** Eski bond kalıntıları `NimBLEDevice::deleteBond(addr)` ile temizlenir, `6 s` zaman aşımıyla bağlanılır. Keşfedilen servisler arasında OS metadata servisleri (`0x1800` GAP, `0x1801` GATT, `0x180A` DevInfo ve BlueZ'un dahili şifreli **BLE MIDI `03b80e5a-ede8-4b33-a751-6ce34ec4c700`** servisi) filtrelenir ve **16-bit SIG servisleri (`0x180F`, `0xFFF0` vb.) 128-bit özel servislerin önüne sıralanır**.
3. **Salt-Okunur Karakteristik Yoklaması:** `canRead()` olan her karakteristik için tek bir `chr->readValue()` denenir. Okunan veri boş değilse:
   - Bağlantı şifresizse (`!is_enc`) → **`WARN_CLEARTEXT`** (`GRADE F`, örn. `Battery:77%` veya `CustomGATT(18B)`); ham payload anında bellekten atılır.
   - Şifreli ama kimlik doğrulamasızsa (`is_enc && !is_auth`, yani Just Works) → **`WARN_JUST_WORKS`** (`GRADE C`).
   - Şifreli ve kimlik doğrulamalıysa (`is_enc && is_auth`) veya sunucu okumayı reddettiyse (boş cevap + bağlantı hâlâ açık veya SMP hata kodu != 0) → **`auth_protected_chars++`** (`PASS_COMPLIANT` → `GRADE A`).
   - Korumalı bir karakteristik bağlantıyı düşürürse **en fazla 3 kez** yeniden bağlanılır (`kGattMaxReconnects = 3`). Gerçek RF kopması ise `ERR_DISCONNECT` olarak ayrıştırılır.

> [!question]- Check 3.1: ESP32'de `s_ble_mux` (`portMUX_TYPE`) spinlock'u neden zorunludur ve `scan->setMaxResults(0)` ayarı yapılmazsa ne olur?
> - **Spinlock nedeni:** NimBLE tarama callback'leri **Core 0**'da, Arduino `loop()` ise **Core 1**'de eşzamanlı çalışır. Tuz (`s_salt`), 1 saniyelik sayaçlar ve 4 slotlu tablo kilit olmadan okunup yazılırsa veri yarışması (data race) ve bozuk telemetri oluşur.
> - **`setMaxResults(0)` nedeni:** NimBLE'da varsayılan `m_maxResults = 0xFF` her görülen reklam cihazını (ham MAC adresiyle birlikte!) RAM'de önbellekler. `0` yapmak her kaydı `onResult()` bitiminde anında serbest bırakarak hem RAM birikmesini hem de B1 gizlilik ihlalini engeller.

---

## 4. UART2 Tel Protokolü (Wire Protocol), CRC-8 ve Baud Rate Hesabı

![[paper_v13_tab3_uart_protocol.png]]

**Bu tabloda ne denmek isteniyor?**
İki MCU arasındaki tüm haberleşme, insanlar tarafından okunabilir (debug dostu) fakat makine tarafında **CRC-8/SMBUS** ile korunan NMEA benzeri ASCII satırlarıyla yapılır:
```text
$<body>*<2-hex-CRC>\n
```
Örnek gerçek çerçeveler:
- STM32 → ESP32: `$CMD,MODE,2*XX\n` (en fazla 15 B)
- ESP32 → STM32: `$TEL,AUDIT,14,5,9,-64*XX\n` (1/s, en fazla 33 B)
- ESP32 → STM32: `$TEL,DEV,0,4,1,-48,1,LAB-UNSAFE*XX\n` ($\le 4$/s, en fazla 37 B)
- ESP32 → STM32: `$TEL,GATT,WARN_CLEARTEXT,001C,00,T1:Battery:77%*XX\n` (Mode 2 hedef başına 1, en fazla 61 B)
- ESP32 → STM32: `$TEL,STAT,1,124*XX\n` (her 2 s, en fazla 26 B)

### 4.1 CRC-8/SMBUS ve Katı Ayrıştırıcı (Strict Parser)
- **Polinom:** $x^8 + x^2 + x + 1$ (`0x07`), başlangıç değeri `0x00`, yansıtma (reflection) yok, son XOR yok. Standart test vektörü: `proto_crc8("123456789", 9) == 0xF4`.
- **Senkronizasyon ve Hata Reddi:** `$` karakteri gövde içinde yasaktır (`sanitize_token()` `,`, `*`, `$` ve ASCII dışı karakterleri `_` ile değiştirir); bu sayede kopuk bir paketten sonra yeni `$` geldiğinde alıcı anında yeniden senkronize olur. Eksik/kesik `*XX`, sayısal alanlarda boşluk, `ERANGE` taşması, yanlış alan sayısı veya hatalı CRC anında reddedilip `crc_errors++` sayacına yazılır.

### 4.2 STM32F407 Saat Ağacı ve `USART2->BRR` Hesabı (`L05` + `L11` Köprüsü!)
`main.c` içindeki `SystemClock_Config()` fonksiyonu:
- Harici kristal: `HSE = 8 MHz` (`-DHSE_VALUE=8000000U` — bunu unutmak en kritik bench hatasıydı!)
- PLL: `M = 8` ($f_{\text{VCO\_in}} = 1\text{ MHz}$), `N = 336` ($f_{\text{VCO}} = 336\text{ MHz}$), `P = 2` → **`SYSCLK = 168 MHz`** (`FLASH_LATENCY_5`).
- Bus bölücüleri: `AHB = /1 (168 MHz)`, **`APB1 = /4 (42 MHz)`** (`USART2`, `I2C3`, `SPI2` burada!), `APB2 = /2 (84 MHz)` (`ADC1` burada!).
- 16× oversampling ile `USART2` baud bölücüsü:
  $$\text{USARTDIV} = \frac{f_{\text{APB1}}}{16 \times 115200} = \frac{42\,000\,000}{1\,843\,200} = 22.78646 \approx 22 + \frac{12}{16} \implies \texttt{BRR} = \texttt{0x016C}$$
  Gerçek baud hızı: $\frac{42\,000\,000}{16 \times 22.75} = \mathbf{115\,384.6\text{ Bd}}$ (**+0.16% hata**, UART'ın $\pm 2\text{–}3\%$ toleransının çok içinde!).
- **Hat Yükü (Link Budget):** 115200 Bd 8N1 (bit başına 10 bit/bayt) = **$11\,520\text{ B/s}$** kapasite. Mode 1 tepe trafiği (`1 AUDIT + 4 DEV + 0.5 STAT`) = **$194.0\text{ B/s}$** (**%1.68 yük**); 8 hedefli Mode 2 en fazla **$110.6\text{ B/s}$** (**%0.96 yük**).

> [!question]- Check 4.1: `platformio.ini` dosyasında `-DHSE_VALUE=8000000U` bayrağı unutulduğunda ST HAL varsayılan olarak 25 MHz HSE varsayıyor. Bu durum 115200 Bd UART hızını ve 2 saniyelik `PA0` basılı tutma süresini nasıl bozar?
> Gerçek kristal $8\text{ MHz}$ iken HAL $25\text{ MHz}$ olduğunu sanıp tüm bölücüleri $25/8 = \mathbf{3.125\times}$ büyük hesaplar:
> - `USART2->BRR` değeri `0x16C` yerine `0x473` olur; gerçek baud hızı $115200 / 3.125 \approx \mathbf{36.9\text{ kBd}}$'ye düşer ve ESP32 ile tüm paketler bozuk (garbled) gelir.
> - `SysTick` de $3.125\times$ yavaş sayar; dolayısıyla yazılımın 2000 ms sandığı `PA0` uzun basışı gerçek dünyada $2 \times 3.125 \approx \mathbf{6.25\text{ saniye}}$ sürer!

---

## 5. STM32F407VG Host Firmware (ISR Ring Buffer, FSM, OLED, ADC Guard)

![[paper_v13_fig2_stm32_fsm.png]]

**Bu durum makinesinde (Fig. 2) ne denmek isteniyor?**
STM32F407 host yazılımı (`Core/Src/`) **kesme güdümlü alım + bloklamayan (non-blocking) süper döngü (`app_loop()`)** mimarisiyle çalışır.

### 5.1 Lock-Free SPSC Ring Buffer ve Kesme Önceliği (`L08` Köprüsü!)
- `stm32f4xx_hal_msp.c` içinde `USART2_IRQn` kesmesine **preempt önceliği 5** verilir; `SysTick` önceliği ise **15**'tir. ARM Cortex-M NVIC'de **küçük sayı = daha yüksek öncelik** demektir! Böylece ana döngü 25 ms süren `HAL_I2C_Master_Transmit()` (OLED flush) içinde beklerken bile gelen her UART baytı anında `USART2_IRQHandler → HAL_UART_RxCpltCallback → app_uart_rx_byte_isr()` ile yakalanır.
- **4 KiB Lock-Free SPSC Ring Buffer (`uart_ringbuf.c`):**
  - Tek üretici (**ISR**): yalnızca `buf[head]`, `head` ve `dropped` yazar.
  - Tek tüketici (**`app_loop()`**): yalnızca `buf[tail]` okur ve `tail` yazar.
  - Kesme kapatmaya (`__disable_irq()`) gerek kalmaz! Cortex-M4 bellek sıralaması için indeks yayınından önce/sonra **`__DMB()` (Data Memory Barrier)** kullanılır.
  - `4096 B` kapasite tam tel hızında (`11520 B/s`) **356 ms** kesintisiz patlamayı (veya **21.1 saniyelik** Mode 1 trafiğini) tek bayt düşürmeden (`DRP:0`) emer.
- **`HAL_BUSY` RX Kilitlenme Koruması:** Ana döngü `$CMD,MODE,...` gönderirken `HAL_UART_Transmit()` içsel `huart->Lock` kilidini tutar. Tam o anda bir RX kesmesi gelirse, ISR içindeki `HAL_UART_Receive_IT()` çağrısı `HAL_BUSY` döner ve bir daha hiç kesme tetiklenmez (sessiz kilitlenme!). Çözüm: ISR başarısız olunca `volatile bool s_uart_rx_rearm_needed = true` bayrağını kaldırır; ana döngü her tur başında `ensure_uart_rx_armed()` ile alımı otomatik yeniden kurar.

### 5.2 SSD1306 I2C3 Ekran Sürücüsü (`L06.2` Köprüsü!)
- 7-bit I2C adresi `0x3C` (`HAL_I2C` 8-bit sola kaydırılmış `0x78`).
- **Page Addressing Mode (`0x20, 0x02`)** kullanılır: 128×64 piksel = 8 sayfa × 128 sütun = `1024 B` framebuffer. Her flush'ta 8 sayfa için adres komutları + `0x40` veri kontrol baytı ile toplam **$1112\text{ B}$** aktarılır.
- 400 kHz I2C saat hızında (`~9 bit/bayt` + overhead) bir tam ekran tazeleme **$\approx 25.0\text{ ms}$** sürer. Her `250 ms`'de bir yenilenir (~%10 CPU); ancak `PA0` basıldığında veya Mode 2 sonucu geldiğinde `s_oled_dirty = true` ile anında çizilir.
- 5×7 piksel (+1 px boşluk = 6 px) özel ASCII font ile ekrana tam **21 sütun × 8 satır** metin sığar (`>LAB-UNSAFE  -48 OPN` = 1 + 11 + 1 + 4 + 1 + 3 = tam 21 karakter!).

### 5.3 PA1 12-Bit ADC Pil Koruması (`L07` Köprüsü!)
- `ADC1_IN1` (`PA1`), `PCLK2 / 4 = 21 MHz` ADC saati, 12-bit (`0..4095`), `84 cycles` örnekleme, $10\text{ k}\Omega / 10\text{ k}\Omega$ bölücü ($\times 2$):
  $$V_{\text{bat}}\text{ (mV)} = \frac{\text{raw} \times 2 \times 3000 + 2047}{4095} \quad \left(\approx 1.47\text{ mV/LSB}\right)$$
- **Eşikler ve Histerezis:**
  - `<= 1.50 V`: USB/harici 5 V bench bypass (`PA1 -> GND` jumperlı iken koruma sessiz kalır).
  - `< 3.40 V`: Uyarı (`WARN: LOW BATTERY!`), mavi LED 4 Hz yanıp söner, Mode 2 otomatik silahsızlandırılır (`50 mV` histerezis → `>= 3.45 V` olunca kalkar).
  - `< 3.20 V`: Anında Mode 2 disarm; **3 ardışık 1 sn örnekte** `< 3.20 V` görülürse `IDLE` moduna **kilitlenir (latched)** ve `sd_logger_close()` ile SD dosya sistemi güvenle kapatılır.

> [!question]- Check 5.1: `USART2_IRQn` önceliği neden `5` (SysTick = `15`) seçilmiştir ve `uart_ringbuf.c` içindeki `__DMB()` komutunun görevi nedir?
> - **Öncelik 5 < 15:** Cortex-M NVIC'de küçük sayı daha yüksek önceliktir. Böylece ana döngü `SysTick` kullanan 25 ms'lik I2C OLED aktarımındayken bile `USART2` RX kesmesi onu kesip gelen baytı ring buffer'a alabilir (overrun `ORE` engellenir).
> - **`__DMB()` (Data Memory Barrier):** Üreticinin `rb->buf[head] = byte` yazımının `rb->head = next_head` indeks güncellemesinden **önce** bellekte görünür olmasını garanti eder; böylece kesme kapatmadan lock-free SPSC güvenliği sağlanır.

---

## 6. Python BlueZ BLE Lab Aracı (`ble_lab_peripheral.py`) ve BLE Güvenlik Zafiyetleri

![[paper_v13_tab4_verdicts_rubric.png]]

![[paper_v13_tab7_lab_postures.png]]

**Bu tablolarda ve Python aracında ne denmek isteniyor?**
Üçüncü şahıs cihazlara dokunmadan tekrarlanabilir ve etik bir canlı test yapabilmek için `code/tools/ble_lab_peripheral.py` geliştirilmiştir. Linux üzerindeki **BlueZ D-Bus API** (`org.bluez.GattManager1` ve `LEAdvertisingManager1`) ile `hci0` Bluetooth bağdaştırıcısında gerçek bir BLE Peripheral (Smart Lock `0xFFF0/0xFFF1` + Battery Service `0x180F/0x2A19 = 77%`) simüle eder ve aynı anda `http://127.0.0.1:8765` adresinde çok iş parçacıklı canlı bir web panosu sunar.

### 6.1 Kitte Ele Alınan 4 Temel BLE Güvenlik Zafiyeti

| BLE Zafiyeti / Kavramı | Teknik Mekanizma | Kitimiz Nasıl Görünür Kılıyor / Nasıl Korunulur? |
|---|---|---|
| **1. Pasif Reklam Sızıntısı & Parmak İzi (Advertising Exposure & Fingerprinting)** | BLE cihazları eşleşmeden bile `ADV_IND` ile cihaz adını, servis UUID'lerini ve sinyal gücünü (RSSI) yayınlar. MAC randomizasyonu (RPA) olsa bile statik UUID/isim/zamanlama izlenebilir [1–3]. | **Mode 1 (`NEARBY` + `SUMMARY`)**: Oda içindeki toplam/bağlanabilir cihazları ve UUID yoğunluğunu A–F puanlar; kendi tarafında B1 (60 sn tuzlu SHA-256) ile izleme yapmaz. |
| **2. Şifresiz / Yetkisiz GATT Okuma (Unauthenticated Cleartext GATT & Replay/Eavesdropping)** | Birçok ucuz IoT sensörü/kilidi GATT karakteristiklerine sadece `read` yetkisi verir. Menzildeki herhangi bir Central bağlanıp düz metin okuyabilir (ve havadan dinleme/tekrar oynatma riski doğar). | **Mode 2 (`LAB-UNSAFE`)**: `0x2A19` (`77%`) ve `0xFFF1` (`LOCK_STATUS:CLOSED`) şifresiz okunur → OLED **`GRADE F - EXPOSED! (Open: Battery:77%)`** + Web UI kırmızı ihlal alarmı! |
| **3. Zayıf "Just Works" Eşleştirme (No MITM Protection)** | `encrypt-read` bayrağı şifreleme ister ama kimlik doğrulaması (Passkey / Numeric Comparison) istemez. Pasif dinlemeyi zorlaştırsa da aktif **MITM** ve **downgrade** saldırılarına [7] tamamen açıktır. | **Mode 2 (`LAB-WEAK`)**: NimBLE `NO_INPUT_OUTPUT` ile sessizce Just Works kurar (`isEncrypted=1, isAuthenticated=0`) → OLED **`GRADE C - WEAK ENC (Fix: Require Passkey)`** (protocol/UI test suite ile doğrulandı). |
| **4. Yeniden Bağlantı Sahteciliği (BLESA / Reconnection Spoofing & Stale Bonds)** | Önceden eşleşmiş cihazlar yeniden bağlanırken şifreleme zorunluluğunu yeniden doğrulamazsa saldırgan sunucuyu taklit edebilir [8]. | **Mode 2 (`LAB-SAFE`)**: `encrypt-authenticated-read` (LESC+MITM) gerektirir; ESP32 her denemede `deleteBond()` ile eski bağı siler, yetkisiz okuma reddedilir → OLED **`GRADE A - SAFE`** (0 sızıntı). |

### 6.2 A–F Derecelendirme Formülleri (`protocol.c`)
- **Harf Ölçeği:** `A` ($\ge 85$), `B` ($70\text{–}84$), `C` ($55\text{–}69$), `D` ($40\text{–}54$), `F` ($< 40$), `-` (beklemede / non-connectable / hata).
- **Mode 1 Oda Puanı:** 100'den başlar:
  $$\text{Score}_{\text{M1}} = 100 - \left\lfloor 35 \cdot \frac{n_{\text{conn}}}{n_{\text{tot}}} \right\rfloor - \min(35,\ 3 \cdot n_{\text{uuid}}) - \begin{cases} 10, & \text{avg RSSI} > -60\text{ dBm ve } n_{\text{conn}} \ge 3 \\ 0, & \text{diğer} \end{cases}$$
- **Mode 2 Hedef Puanı:** En kötü durum (worst-case) kuralı geçerlidir — tek bir şifresiz karakteristik varsa tüm cihaz `WARN_CLEARTEXT` (25 → **F**) alır; şifresiz yoksa ama Just Works varsa `WARN_JUST_WORKS` (60 → **C**); hepsi korumalıysa `PASS_COMPLIANT` (92 → **A**).

> [!question]- Check 6.1: `LAB-WEAK` (`encrypt-read`, Just Works) ile `LAB-SAFE` (`encrypt-authenticated-read`, LESC+MITM) arasındaki temel güvenlik farkı nedir ve ESP32 bunları kod içinde nasıl ayırt eder?
> - **Güvenlik farkı:** `Just Works` bağlantıyı şifreler ama cihazların kimliğini doğrulamaz (passkey/sayısal karşılaştırma yoktur), bu yüzden ortadaki adam (**MITM**) saldırısına açıktır. `LESC + MITM` ise kimlik doğrulamalı anahtar değişimi zorunlu kılar.
> - **Kod içi ayrım (`ble_auditor.cpp`):** ESP32 kendini `BLE_HS_IO_NO_INPUT_OUTPUT` olarak tanıttığı için LESC+MITM sunucusu okumayı reddeder (`payload.empty()` → `PASS_COMPLIANT`, **Grade A**). Just Works sunucusu ise sessizce şifreli bağlanır (`isEncrypted() == true && isAuthenticated() == false`) ve veriyi döner → **`WARN_JUST_WORKS`**, **Grade C**!

---

## 7. Geliştirme Araç Zinciri (Toolchain) ve CMPE 453 Ders Haritası

![[docs_fig1_1_stm32_toolchain.png]]

![[docs_fig5_1_flashing_paths.png]]

**Bu diyagramlarda ne denmek isteniyor?**
- `project_docs_latex/main.pdf` içindeki **Figure 1.1** ve **Figure 5.1**, STM32F407 için bootloader olmayan **SWD (Serial Wire Debug)** tabanlı geliştirme/yazma akışını gösterir (`0x08000000` Flash başlangıcına `ST-LINK/V2-A` üzerinden yazma, doğrulama ve reset). Term projesinin nihai reposunda aynı derleyici (`arm-none-eabi-gcc` + STM32Cube HAL) ve aynı `ST-LINK` SWD hattı **PlatformIO** (`pio run -t upload`) ile tek komutlu hale getirilmiştir.
- Ayrıca tüm saf-C STM32 modülleri (`protocol.c`, `uart_ringbuf.c`, `sd_logger.c`, `ui_dashboard.c`, `app_main.c`) bilgisayarda `gcc -std=c11 -Wall -Wextra -Werror -fsanitize=address,undefined` (**ASan + UBSan**) ile 17/17 test grubundan geçer.

### CMPE 453 Ders Konuları ↔ Term Project Eşleştirme Tablosu

| CMPE 453 Dersi | Ders Konusu | Term Project'teki Somut Karşılığı |
|---|---|---|
| [[CMPE453 L03.1 - IO port programming]] & [[CMPE453 L03.2 - Bitwise operations]] | GPIO port yönü, bit maskeleme, bit kaydırma | `PA0` buton okuma, `PD12–PD15` LED kontrolü, `uart_ringbuf.c` içinde `(head + 1) & MASK` ve `protocol.c` CRC-8 bit-shift/XOR (`0x07`) |
| [[CMPE453 L04 - Digital input and pull-ups]] | Pull-up / pull-down dirençleri, buton debounce | STM32 `PA0` (kart üstü pull-down, active-HIGH) ve ESP32 `GPIO0` (`INPUT_PULLUP`, active-LOW) için 50 ms yazılımsal debounce + 2 s uzun basış FSM |
| [[CMPE453 L05.1 - UART frame]] & [[CMPE453 L05.2 - Programming the USART]] | UART 8N1 çerçeveleme, baud rate üreteci (`BRR`), hata toleransı | `USART2` (`PA2/PA3`) ↔ ESP32 `UART2` (`GPIO16/17`), 115200 Bd 8N1, `BRR = 0x16C` (+0.16%), `8 MHz` vs `25 MHz` HSE baud kayması bug'ı, `$<body>*CRC\n` |
| [[CMPE453 L06.1 - SPI]] | SPI Master/Slave, Mode 0 (CPOL/CPHA), CS pini | `SPI2` (`PB13/14/15` AF5, `PB12` yazılım CS, Mode 0, `/4` = `10.5 MHz`) — `sd_logger.c` FatFs micro-SD uzantısı |
| [[CMPE453 L06.2 - I2C and LM75]] | I2C Open-Drain, pull-up, 7-bit adresleme, Fast Mode | `I2C3` (`PA8/PC9` `AF_OD`, `400 kHz`) ↔ SSD1306 OLED (`0x3C`); `I2C1` DAC çakışmasından kaçınma, Page Addressing flush (`1112 B / 25 ms`) |
| [[CMPE453 L07 - ADC]] | 12-bit SAR ADC, çözünürlük ($\text{LSB}$), gerilim bölücü | `ADC1_IN1` (`PA1`, 12-bit, 84 cycle, `1.47 mV/LSB` @ 3.0 V ref) ile 18650 pil koruma FSM'i ve floating-pin hatası (`PA1 -> GND` bypass) |
| [[CMPE453 L08 - Interrupt handling]] | Kesme vektörleri (ISR), önceliklendirme (NVIC), `volatile` & race condition | `USART2_IRQn` (prio 5) > `SysTick` (prio 15); lock-free SPSC ring buffer (`__DMB()`); `HAL_BUSY` ISR lockup çözümü (`ensure_uart_rx_armed`) |
| [[CMPE453 L09 - Timers and counters]] | Zaman tabanı, `SysTick` (1 ms), non-blocking polling | `HAL_GetTick()` tabanlı 50 ms debounce, 2000 ms uzun basış, 250 ms OLED refresh, 1000 ms ADC örnekleme, 80 ms mavi LED darbesi (sıfır `HAL_Delay`!) |
| [[CMPE453 L11 - ARM Cortex and STM32F4]] & L12 (ARM GPIO) | Cortex-M4F, `STM32F407G-DISC1`, RCC saat ağacı, `MODER/AF/OD`, SWD Flash (`0x08000000`) | PLL `168 MHz` (`APB1=42 MHz`, `APB2=84 MHz`), RCC saat açma (`__HAL_RCC_*_CLK_ENABLE`), `AF4/AF5/AF7` pin çoklama, ST-LINK SWD flashing |

> [!question]- Check 7.1: Bu projede ana döngüde (`app_loop()`) neden `HAL_Delay()` yerine `HAL_GetTick()` tabanlı zaman damgası karşılaştırması (`now_ms - last_ms >= PERIOD`) kullanılıyor?
> `HAL_Delay()` işlemciyi bloke ederek bekler; bu sırada `poll_button()`, `drain_uart_ringbuf()` ve LED güncellemeleri duraksar. `SysTick` (L09) üzerinden artan `HAL_GetTick()` ile işbirlikçi (non-blocking) zamanlama yapıldığında buton 50 ms/2 s sayacı, UART paket işleme, 250 ms OLED tazeleme ve 1 s ADC örneklemesi birbirini aksatmadan akıcı çalışır. Ayrıca `uint32_t` işaretsiz çıkarma (`now_ms - last_ms`) 49.7 günlük sayaç taşmasında (wraparound) bile doğru çalışır.
