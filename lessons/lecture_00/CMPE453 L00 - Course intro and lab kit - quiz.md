---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L00 - Course intro and lab kit
type: quiz
questions: 31
---

# CMPE453 L00 - Course intro and lab kit - quiz

Lesson note: [[CMPE453 L00 - Course intro and lab kit]]. One question per check question of the lesson. Official CMPE 453 final exam format (Prof. Hakkı Gökhan İlk): open-ended and fill-in-the-blank questions only (no multiple choice). Attempt each problem, then check the step-by-step solution directly underneath.

## 1. People, outcomes and topics (L0 slides 2-6)

### Q1 (deck A, slides 3-5)

The course topic list has ten topics in order: AVR architecture, C programming, I/O port programming, serial communication, ADC, interrupts, timers/counters, PWM, ARM architecture, coding the ARM Cortex. Learning outcome 8 is "Convert analogue signal to its digital counterparts / use of quantization".
1. How many topics belong to the AVR family and how many to ARM?
2. What common programming language is used for both families?
3. Fill in the blank: Learning outcome 8 corresponds to the course topic _____.

> [!answer]- Solution
> - **Processor split:** The first **8 topics** (AVR architecture through PWM) are taught on the **AVR**, and the last **2 topics** (ARM architecture and coding the ARM Cortex) are taught on **ARM**.
> - **Language:** Both processor families are programmed in **embedded C**.
> - **LO8 match:** **ADC** (analog-to-digital conversion with quantization).

## 2. Books, grading and attendance (L0 slides 7-9)

### Q2 (deck A, slides 8-9)

The course grade is $0.32\cdot\text{midterm}+0.50\cdot\text{final}+\text{lab points}$, with 6 labs $\times$ 3 points each (no make-up), and attendance below $50\%$ yields FX. A student scores 60 on the midterm, 70 on the final, completes 5 of 6 labs with full marks, and attends 27 of 56 total class hours. Compute the weighted total, determine the final grade, and find the minimum attendance hours required to avoid FX.

> [!answer]- Solution
> - **Lab points:** $5 \times 3 = 15$ (the missed lab scores 0 with no make-up).
> - **Weighted total:** $0.32(60) + 0.50(70) + 15 = 19.2 + 35.0 + 15 = \mathbf{69.2}$.
> - **Attendance check:** $27/56 = 48.2\% < 50\% \implies$ final grade is **FX** regardless of the 69.2 score.
> - **Minimum attendance:** $0.50 \times 56 = \mathbf{28\text{ hours}}$.

## 3. Labs and software (L0 slides 10-12)

### Q3 (deck A, slides 10-11)

Fill in the blanks using the three software tools named in the slides (`Arduino IDE`, `Tinkercad`, `STM32CubeIDE`):
1. At home without hardware, you simulate an Arduino Uno traffic-light circuit in _____.
2. In the lab, you compile and upload the program into the real ATmega328P flash over USB using _____.
3. For Labs 5–6 on the STM32F407 Discovery board, you program in _____.

> [!answer]- Solution
> - **Home simulation:** **Tinkercad** (browser circuit simulator; never flashes physical hardware).
> - **Uno lab upload:** **Arduino IDE** (compiles the sketch and flashes the ATmega328P over USB).
> - **ARM Discovery board:** **STM32CubeIDE** (ST's IDE for STM32F407 projects).

## 4. The parts box, AVR versus ARM (L0 slide 13)

### Q4 (deck A, slide 13a)

From the lab kit (LEDs, push buttons, LDRs, 7-segment display, touch sensor, breadboard), assign one part and its MCU direction (**input**, **output**, or **neither**) to each task:
1. Measure room brightness
2. Display the digit 5
3. Detect a finger without a moving mechanical part
4. Build the circuit without soldering

> [!answer]- Solution
> - **(1) LDR — input:** resistance varies with light and is read as an analog voltage via the ADC.
> - **(2) 7-segment display — output:** driven by MCU digital output pins through current-limiting resistors.
> - **(3) Touch sensor — input:** capacitive module outputs a digital HIGH on `SIG` when touched (no moving parts, unlike a push button).
> - **(4) Breadboard — neither:** passive interconnect board that holds and wires components without soldering.

### Q5 (deck A, slide 13b)

A yellow LED ($V_f = 2.1\text{ V}$) is driven from a $5\text{ V}$ MCU pin through a series resistor $R = (V_{cc} - V_f)/I$. You want the current as close to $15\text{ mA}$ as possible without exceeding $15\text{ mA}$, choosing from $150\ \Omega$, $220\ \Omega$, and $330\ \Omega$. Show your calculation for the minimum resistor, pick the best available resistor, and compute the resulting LED current.

> [!answer]- Solution
> - **Voltage across resistor:** $V_R = V_{cc} - V_f = 5.0 - 2.1 = 2.9\text{ V}$.
> - **Minimum resistance for $I \le 15\text{ mA}$:** $R_{\min} = 2.9 / 0.015 = 193.3\ \Omega$.
> - **Selection & actual current:** Choose the next larger standard resistor, **$220\ \Omega$**, giving $I = 2.9 / 220 = \mathbf{13.2\text{ mA}}$ ($150\ \Omega$ would draw $19.3\text{ mA} > 15\text{ mA}$, while $330\ \Omega$ gives only $8.8\text{ mA}$).

### Q6 (deck A, slide 13c)

In the middle area of a breadboard, each 5-hole strip is one connected metal clip. A student inserts both legs of an LED into the **same** 5-hole strip, wires a $330\ \Omega$ resistor from a $5\text{ V}$ pin to that strip, and wires that strip to GND. Explain why the LED stays dark, compute the current flowing from the $5\text{ V}$ pin, and state how to fix the wiring.

> [!answer]- Solution
> - **Why dark:** Both LED legs sit on the same metal strip, creating a **short circuit** ($0\text{ V}$ across the LED), so zero current flows through the LED.
> - **Pin current:** All $5\text{ V}$ drops across the $330\ \Omega$ resistor straight to GND: $I = 5 / 330 = \mathbf{15.2\text{ mA}}$ (not $(5-2)/330$, since the LED is bypassed).
> - **Fix:** Place the anode (longer leg) and cathode (flat side) in two separate 5-hole strips so current must pass through the LED.

### Q7 (deck A, slide 13d)

An LDR sits on the $5\text{ V}$ side of a voltage divider with $R_1 = 10\text{ k}\Omega$ connected to GND, and the output node lies between them: $V_{\text{out}} = V_{cc}\cdot R_1/(R_{\text{LDR}} + R_1)$. Compute $V_{\text{out}}$ in the dark ($R_{\text{LDR}} = 40\text{ k}\Omega$) and in bright light ($R_{\text{LDR}} = 2.5\text{ k}\Omega$), and state whether $V_{\text{out}}$ rises or falls as light increases.

> [!answer]- Solution
> - **Dark ($40\text{ k}\Omega$):** $V_{\text{out}} = 5 \times \dfrac{10}{40 + 10} = 5 \times 0.2 = \mathbf{1.0\text{ V}}$.
> - **Bright ($2.5\text{ k}\Omega$):** $V_{\text{out}} = 5 \times \dfrac{10}{2.5 + 10} = 5 \times 0.8 = \mathbf{4.0\text{ V}}$.
> - **Trend:** $V_{\text{out}}$ **rises** with brighter light because $R_{\text{LDR}}$ drops, leaving a larger share of the $5\text{ V}$ across $R_1$.

### Q8 (deck A, slide 13e)

Each segment of a 7-segment display has its own $330\ \Omega$ resistor, $V_f = 2\text{ V}$, and a $5\text{ V}$ supply. Compute the total display current for digit **7** (segments a, b, c) and digit **8** (all 7 segments, no decimal point), and explain why each segment needs its own resistor.

> [!answer]- Solution
> - **Current per segment:** $I_{\text{seg}} = (5 - 2) / 330 = 9.09\text{ mA}$.
> - **Total currents:** Digit **7** (3 segments) $= 3 \times 9.09 = \mathbf{27.3\text{ mA}}$; digit **8** (7 segments) $= 7 \times 9.09 = \mathbf{63.6\text{ mA}}$.
> - **Why separate resistors:** A single shared resistor fixes the total current and splits it across lit segments, making digit `8` much dimmer than digit `1`.

## 5. What an embedded system is (L1 slides 2-6)

### Q9 (deck B, slides 2-3)

Classify each of the following as **embedded** or **not embedded** under the course definition, and briefly explain why embedded units are produced in billions while desktops are produced in millions:
1. Laptop
2. Washing-machine controller
3. Web server
4. Car anti-lock brake (ABS) unit

> [!answer]- Solution
> - **Embedded:** **washing-machine controller** and **car ABS unit** (dedicated computers hidden inside a larger product).
> - **Not embedded:** **laptop** and **web server** (general-purpose computers of the desktop/server class).
> - **Volume gap:** Every household appliance and vehicle contains dozens of inexpensive dedicated controllers, compared to only a handful of general-purpose PCs.

### Q10 (deck B, slide 4)

For each embedded system below, identify one **sensor** (input read by the MCU) and one **actuator** (output driven by the MCU):
1. Anti-lock brakes (ABS)
2. Temperature controller

> [!answer]- Solution
> - **(1) Anti-lock brakes:** Sensor = **wheel-speed sensors**; Actuator = **brake-pressure release valves**.
> - **(2) Temperature controller:** Sensor = **temperature sensor** (thermistor/LM75); Actuator = **heater or cooler relay**.
> - Both follow the embedded **sense $\to$ decide $\to$ actuate** loop.

### Q11 (deck B, slide 5)

A standard PC controls a manufacturing assembly line. Explain why Slide 5 classifies this PC as an embedded system even though Slide 3 says "other than a desktop computer."

> [!answer]- Solution
> - **Function over form factor:** An embedded system is defined by its **dedicated role**, not its physical enclosure or OS.
> - Because this PC runs dedicated control software with factory-line interfaces for one fixed task inside a larger machine—and is never used as a general-purpose desktop—it qualifies as embedded.

### Q12 (deck B, slide 6)

![[cmpe453_lecture_00_lecture1_p006.jpg]]

Classify each system by distribution scope (**local**, **locally distributed**, or **geographically distributed**):
- (a) A microwave oven
- (b) Aircraft flight-control computers linked by an on-board LAN
- (c) A bank's nationwide network of ATMs

> [!answer]- Solution
> - **(a) Microwave oven:** **Local** (single standalone unit in one place).
> - **(b) Aircraft flight controllers:** **Locally distributed** (multiple nodes inside one vehicle connected over a local network/LAN).
> - **(c) Nationwide ATMs:** **Geographically distributed** (many units spread across wide distances over a WAN/telecom network).

## 6. Parts and characteristics (L1 slides 7-11)

### Q13 (deck B, slide 7)

![[cmpe453_lecture_00_lecture1_p007.jpg]]

Using the block diagram on Slide 7, fill in the blanks:
1. Information enters from the environment through _____ and acts back on the environment through _____.
2. The human user interacts with the system through the _____.
3. The hardwired unit contains application-specific logic, _____, and _____ conversion blocks.

> [!answer]- Solution
> - **(1) Environment interface:** **sensors** (input from left) and **actuators** (output to right).
> - **(2) User interface:** **I/O block** (top left, bidirectional arrows to user).
> - **(3) Hardwired unit:** **timers** and **A/D & D/A** converters (fixed hardware alongside the CPU and memory blocks).

### Q14 (deck B, slide 8)

Trace the four sense–convert–decide–actuate steps of Slide 8 for an **airbag accelerometer** system.

> [!answer]- Solution
> - **1. Sensor:** The accelerometer measures sudden deceleration and outputs an **analog voltage**.
> - **2. Data conversion:** An **A/D converter (ADC)** digitizes that voltage into a numeric value.
> - **3. Decision-making:** Software compares the digitized value against a crash threshold.
> - **4. Actuator:** If the threshold is exceeded, the MCU fires the **airbag igniter**.

### Q15 (deck B, slide 9)

Using Slide 9's function types (**monitoring and control** vs. **information processing**) and design criteria:
1. Classify (a) car cruise control and (b) modem data compression.
2. Name the two most critical design criteria for a heart pacemaker and justify why.

> [!answer]- Solution
> - **(1) Functions:** (a) Cruise control = **monitoring and control** (measures speed and regulates throttle); (b) modem compression = **information processing** (transforms data without controlling a physical plant).
> - **(2) Pacemaker criteria:** **Safety and reliability** outrank performance, cost, or usability because any failure can be fatal.

### Q16 (deck B, slide 10)

A student claims: *"Real-time means that the processor has a very high clock speed."* Correct this statement and give an example showing why clock speed alone does not make a system real-time.

> [!answer]- Solution
> - **Correction:** **Real-time** means guaranteeing that a response completes within a strict **time deadline** when the environment changes, not raw GHz speed.
> - **Example:** A modest 8-bit MCU that deterministically triggers an airbag within milliseconds is real-time, whereas a fast desktop PC with unpredictable OS pauses is not.

### Q17 (deck B, slide 11)

![[cmpe453_lecture_00_lecture1_p011.jpg]]

From the digital camera block diagram on Slide 11:
1. Name the two blocks that convert between analog and digital signals.
2. Name the block that transfers pictures to a PC over a serial link.
3. Explain why the slide describes the camera as only mildly real-time.

> [!answer]- Solution
> - **(1) Converters:** **A2D** (after the CCD sensor) and **D2A** (at the analog output).
> - **(2) Serial link:** **UART** (ISA is a parallel bus, not serial).
> - **(3) Mild real-time:** It reacts to shutter button presses, and small extra delays while saving a photo cause no catastrophic failure.

## 7. Small, medium and large scale (L1 slides 12-15)

### Q18 (deck B, slides 12-15)

Classify each system as **small**, **medium**, or **large** scale according to Slides 12–15, and justify the classification of the course's **STM32F407**:
- (a) TV remote with an 8-bit MCU and no OS
- (b) 32-bit MCU + DSP running an RTOS
- (c) 64-bit multicore reconfigurable SoC running a high-performance RTOS
- (d) Course STM32F407 Discovery (single-core low-cost 32-bit MCU, bare-metal or small RTOS)

> [!answer]- Solution
> - **(a) Small scale** (8-bit MCU, low cost, no OS); **(b) Medium scale** (32-bit MCU + DSP with RTOS); **(c) Large scale** (64-bit multicore reconfigurable SoC with high-performance RTOS).
> - **(d) STM32F407 = Medium scale:** 32-bit width appears in both medium and large categories, so width alone does not decide; as a single-core, low-cost, medium-performance MCU without programmable logic, it belongs to **medium scale**.

## 8. Microprocessor versus microcontroller (L1 slides 16-17)

### Q19 (deck B, slide 16)

![[cmpe453_lecture_00_lecture1_p016.jpg]]

Compare the MPU and MCU block diagrams on Slide 16:
1. How many separate chips does the microprocessor (MPU) system require for CPU, RAM, ROM, I/O port, timer, and serial port?
2. How many chips does the microcontroller (MCU) require for those same six blocks?
3. What connects the blocks inside each architecture?

> [!answer]- Solution
> - **MPU chip count:** **6 separate chips** (CPU + external RAM, ROM, I/O, timer, and serial chips on a PCB).
> - **MCU chip count:** **1 single chip** integrating all six blocks in one silicon package.
> - **Interconnect:** **Buses** (external board buses on the MPU; internal on-chip buses on the MCU).

### Q20 (deck B, slide 17)

A finished data logger suddenly requires $4\times$ more RAM. State whether an **MPU** or **MCU** architecture allows this upgrade without replacing the processor chip, and explain the design trade-off (cost) of that architecture.

> [!answer]- Solution
> - **Architecture:** **Microprocessor (MPU)**, because its RAM is on separate external chips that can be swapped or expanded (an MCU's on-chip RAM is fixed).
> - **Trade-off:** Higher chip count, bulkier board area, higher system cost, and greater power consumption compared to a single-chip MCU.

## 9. About the AVR and the ATmega328P (L1 slides 18-23)

### Q21 (deck B, slide 18)

![[cmpe453_lecture_00_lecture1_p018.jpg]]

Trace the five CPU blocks on the right side of Slide 18 in execution order for the instruction `"add R2 to R1"`.

> [!answer]- Solution
> - **1. PC (Program Counter):** supplies the address of the next instruction.
> - **2. Memory & instruction fetch:** reads the instruction word from program Flash at that address.
> - **3. Instruction decoder:** decodes the `ADD` opcode and selects operands `R1` and `R2`.
> - **4. ALU $\to$ 5. Registers & flags:** ALU computes `R1 + R2`, stores the sum back into `R1`, and updates status flags (e.g., carry, zero).

### Q22 (deck B, slide 19a)

Assign each item to the proper AVR memory (**Flash**, **SRAM**, or **EEPROM**) and state whether it survives power-off:
- (a) The compiled program
- (b) A temporary loop counter
- (c) A field-measured calibration constant needed next week

> [!answer]- Solution
> - **(a) Compiled program $\to$ Flash (non-volatile, kept):** large read-only-at-runtime program ROM.
> - **(b) Loop counter $\to$ SRAM (volatile, lost):** fast temporary working memory for variables.
> - **(c) Calibration constant $\to$ EEPROM (non-volatile, kept):** small runtime-writable memory for persistent settings.

### Q23 (deck B, slide 19b)

A fresh AVR divides its internal $8\text{ MHz}$ master oscillator down to a $1\text{ MHz}$ CPU clock by default, whereas the Arduino Uno runs at $16\text{ MHz}$. Compute:
1. The default clock division factor
2. The clock period $T = 1/f$ at $1\text{ MHz}$ and at $16\text{ MHz}$
3. The number of clock cycles in $1\text{ ms}$ at $16\text{ MHz}$

> [!answer]- Solution
> - **Division factor:** $8\text{ MHz} / 1\text{ MHz} = \mathbf{8}$.
> - **Clock periods:** At $1\text{ MHz}$, $T = 1/10^6 = \mathbf{1\ \mu\text{s}}$; at $16\text{ MHz}$, $T = 1/(16\times 10^6) = \mathbf{62.5\text{ ns}}$.
> - **Cycles per 1 ms at 16 MHz:** $16\times 10^6\text{ Hz} \times 0.001\text{ s} = \mathbf{16\,000\text{ cycles}}$.

### Q24 (deck B, slide 20a)

Using Slide 20's input threshold rule ($V_{cc}/2$) and output levels ($V_{cc}$ / GND):
1. With $V_{cc} = 5\text{ V}$, what logic level does an input read at $3.4\text{ V}$ and at $1.2\text{ V}$?
2. What voltage appears on an output pin written to logic `1` at $V_{cc} = 5\text{ V}$?
3. What is the approximate input threshold if the chip runs at $V_{cc} = 3.3\text{ V}$? (Also note the datasheet's guaranteed thresholds at $5\text{ V}$.)

> [!answer]- Solution
> - **Input readings at 5 V:** Threshold $V_{cc}/2 = 2.5\text{ V}$, so $3.4\text{ V} \to$ **logic `1`** and $1.2\text{ V} \to$ **logic `0`** (both also satisfy datasheet guarantees $\ge 0.6V_{cc} = 3.0\text{ V}$ and $\le 0.3V_{cc} = 1.5\text{ V}$).
> - **Output logic `1`:** Full supply voltage = **$5\text{ V}$**.
> - **Threshold at 3.3 V:** $3.3 / 2 = \mathbf{1.65\text{ V}}$ (threshold scales with $V_{cc}$).

### Q25 (deck B, slide 20b)

Choose the best AVR serial peripheral (**USART**, **SPI**, or **I2C**) for each task, and state whether one program can run all three simultaneously:
- (a) Sending logged text to a PC terminal
- (b) Reading a high-speed flash chip a few centimetres away
- (c) Connecting five sensors using the fewest possible wires

> [!answer]- Solution
> - **(a) USART** (standard PC serial link); **(b) SPI** (highest short-range speed); **(c) I2C** (only 2 shared bus wires—SDA and SCL—for many addressed sensors).
> - **Simultaneous use:** **Yes**—USART, SPI, and I2C are independent on-chip hardware peripherals with separate pins, so all three can operate at the same time.

### Q26 (deck B, slide 20c)

Timer 0 is 8-bit and Timer 1 is 16-bit (an $n$-bit timer overflows after $2^n$ counts). If each timer increments once per clock cycle at $16\text{ MHz}$, compute the overflow time of Timer 0 and Timer 1.

> [!answer]- Solution
> - **Counts before overflow:** Timer 0 = $2^8 = 256$ steps; Timer 1 = $2^{16} = 65\,536$ steps (counting from 0 through $2^n - 1$).
> - **Timer 0 overflow:** $256 / (16\times 10^6) = \mathbf{16\ \mu\text{s}}$.
> - **Timer 1 overflow:** $65\,536 / (16\times 10^6) = \mathbf{4.096\text{ ms}}$ ($256\times$ longer).

### Q27 (deck B, slide 21a)

A 10-bit ADC uses $V_{\text{ref}} = 5\text{ V}$ with $\text{code} = \lfloor (V_{\text{in}}/V_{\text{ref}})\cdot 2^{10}\rfloor$. Compute:
1. Total number of distinct output values (and range)
2. Step size in mV
3. Integer ADC code for $V_{\text{in}} = 3.3\text{ V}$

> [!answer]- Solution
> - **Distinct values:** $2^{10} = \mathbf{1024}$ codes (integer range `0` to `1023`).
> - **Step size:** $5\text{ V} / 1024 = \mathbf{4.88\text{ mV/step}}$.
> - **Code at 3.3 V:** $\lfloor (3.3 / 5) \times 1024 \rfloor = \lfloor 675.84 \rfloor = \mathbf{675}$ (ADC truncates/floors, never rounds up).

### Q28 (deck B, slide 21b)

Compare **polling** vs. **interrupts** when a program must blink an LED while reacting to incoming serial bytes, and name the hardware peripherals that raise (1) *"a counter value being reached"* and (2) *"an analog-to-digital conversion finishing."*

> [!answer]- Solution
> - **Polling vs. interrupts:** Polling wastes CPU cycles repeatedly checking status flags in the main loop; with an **interrupt**, hardware watches for the event, pauses `main()`, executes the ISR, and resumes `main()` where it left off.
> - **Interrupt sources:** (1) **Timer/Counter** (compare match / overflow); (2) **ADC** (conversion complete).

### Q29 (deck B, slide 22a)

![[cmpe453_lecture_00_lecture1_p022.jpg]]

From the ATmega328P block diagram and 28-pin DIP pinout on Slide 22:
1. How many total I/O pins exist across Ports B, C, and D (show both the port sum and the 28-pin check), and how many remain usable on the Arduino Uno?
2. Which DIP package pin is `PB5`, and what is its alternate SPI function?

> [!answer]- Solution
> - **Total chip I/O pins:** `PORTD` (8) + `PORTB` (8) + `PORTC` (7) = **23 I/O pins** (check: $28 - 5$ power/ref pins `VCC, 2×GND, AREF, AVCC` $= 23$).
> - **Usable on Uno:** $23 - 3 = \mathbf{20\text{ pins}}$ (`PB6`/`PB7` connect to the 16 MHz crystal; `PC6` is `RESET`).
> - **`PB5`:** Package **pin 19**, alternate function **`SCK`** (SPI serial clock).

### Q30 (deck B, slide 22b)

The ATmega328P has $32\text{ KB}$ Flash and $2\text{ KB}$ SRAM ($1\text{ KB} = 1024\text{ bytes}$). Determine whether `uint16_t buf[1500];` fits in SRAM, and compute the theoretical maximum number of `uint16_t` elements that could fit in SRAM.

> [!answer]- Solution
> - **Array size:** Each `uint16_t` is 2 bytes $\implies 1500 \times 2 = \mathbf{3000\text{ bytes}}$.
> - **Available SRAM:** $2 \times 1024 = \mathbf{2048\text{ bytes}}$ (variables live in SRAM, not 32 KB Flash).
> - **Verdict & limit:** $3000 > 2048 \implies$ **does not fit**; theoretical upper bound is $2048 / 2 = \mathbf{1024\text{ elements}}$ (fewer in practice because globals and the stack also share SRAM).

### Q31 (deck B, slide 23)

All Port B pins are configured as outputs (bit $n$ corresponds to `PB`$_n$, bit 0 rightmost).
```c
PORTB = 42;       // writing
thePins = PINB;   // reading
```
1. Which Port B pins are HIGH after `PORTB = 42;`?
2. What decimal (and binary) value sets **only** `PB0` and `PB5` HIGH?
3. If only `PB2` and `PB4` are HIGH, what decimal value does `thePins = PINB;` read?

> [!answer]- Solution
> - **`PORTB = 42`:** $42 = 32 + 8 + 2 = 2^5 + 2^3 + 2^1 = \texttt{0b00101010} \implies$ **`PB5`, `PB3`, `PB1`** are HIGH.
> - **Only `PB0` and `PB5`:** $2^0 + 2^5 = 1 + 32 = \mathbf{33}$ (`0b00100001`).
> - **Reading `PB2` and `PB4`:** $2^2 + 2^4 = 4 + 16 = \mathbf{20}$ (`0b00010100`).
