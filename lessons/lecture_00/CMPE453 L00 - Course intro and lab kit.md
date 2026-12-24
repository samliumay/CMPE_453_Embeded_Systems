---
course: CMPE 453 Embedded Systems
lecture: 0
title: Course introduction and the lab kit
tags: [cmpe453, lecture]
slides: lectures/lecture_00/Lecture0.pdf
slides_2: lectures/lecture_00/Lecture1.pdf
full_notes: lecture_notes/lecture_00/CMPE453_Lecture_00_Course_Intro.pdf
---
# CMPE 453 · Lecture 0 · Course introduction and the lab kit

> [!tip] Final Exam Scope & Study Budget (Umay)
> Prof. İlk (Dec 24): **No explicit final questions** from Weeks 1–4 (AVR Digital I/O) — only needed as helper steps inside L05–L12 questions. Keep all of W1–W4 to a **≤30–40 min quick prereq skim** during finals.

> [!summary] In short
> - Embedded system = dedicated computer inside a device: sensors $\to$ MCU $\to$ actuators.
> - Microcontroller (MCU) puts CPU, memory, and I/O on one chip; microprocessor (MPU) is CPU only.
> - Grade: $0.32\cdot\text{midterm}+0.50\cdot\text{final}+\text{labs}$ (6 labs $\times$ 3, no make-up); $<50\%$ attendance gives FX.
> - AVR half: Arduino Uno (ATmega328P, 8-bit, 16 MHz). ARM half: STM32F407 Discovery (32-bit, up to 168 MHz).
> - Part B ("Lecture 1" deck) surveys embedded systems, MPU vs. MCU, and AVR peripherals.

Covers **A. Lecture 0** (course organisation) and **B. Lecture 1** (embedded systems and AVR overview).

> [!warning] Lecture 1 is not in the easybook notes
> The full PDF notes cover Lecture 0 only and describe `Lecture1.pdf` as a duplicate. The current file (dated 8 Nov) is a distinct 23-page deck; Part B is written from those slides.

## A. Lecture 0

## 1. People, outcomes and topics (L0 slides 2–6)

### Slide 2 · Instructors and contact
![[cmpe453_lecture_00_lecture0_p002.jpg]]
- Prof. H. Gökhan İlk teaches Sections 1–3; Asst. Prof. Mert Burkay Çöteli teaches Section 4; announcements are on LMS.

### Slide 3 · Course description and learning outcomes
![[cmpe453_lecture_00_lecture0_p003.jpg]]
- LO1–LO8 form the exam checklist: embedded components, processor types, embedded C, I/O ports, serial buses, interrupts, PWM, and ADC.

### Slide 4 · Course objectives
![[cmpe453_lecture_00_lecture0_p004.jpg]]
- Both processor families (AVR and ARM) are programmed in embedded C.

### Slide 5 · Course topics and schedule
![[cmpe453_lecture_00_lecture0_p005.jpg]]
- Weeks, labs, and midterm come from the syllabus (not on the slide):

| Topic | Week | Lab / exam |
|---|---|---|
| AVR architecture & C programming | W1–W2 | |
| I/O port programming | W3–W4 | Lab 1 (LEDs), Lab 2 (traffic light + 7-seg) |
| Serial: USART, SPI, I2C | W5–W6 | Lab 3 (UART + 7-seg) |
| ADC (paired with I2C LCD) | W7 | Midterm Thu 12 Nov (W1–W6 + labs); Lab 4 (Arduino Uno + Grove Light Sensor ADC + I2C Grove LCD + Grove Button) |
| Interrupts, timers/counters, PWM | W8–W10 | |
| ARM architecture & Cortex in C | W11–W13 | Lab 5 (STM32 ARM GPIO), Lab 6 (STM32 ARM PWM) |

> [!question]- Check (deck A, slides 3–5): Split the 10 topics on slide 5 by processor family, state the common programming language, and identify the topic matching LO8.
> **AVR (first 8):** AVR architecture, C programming, I/O ports, serial communication, ADC, interrupts, timers/counters, PWM. **ARM (last 2):** ARM architecture, coding ARM Cortex. Both use **embedded C**. LO8 ("Convert analogue signal to its digital counterparts / quantization, ADC") matches **ADC**.

### Slide 6 · Prerequisites
![[cmpe453_lecture_00_lecture0_p006.jpg]]
- Assumes computer organisation (CMPE 361) and familiarity with any programming language.

## 2. Books, grading and attendance (L0 slides 7–9)

### Slide 7 · Study material
![[cmpe453_lecture_00_lecture0_p007.jpg]]
- Primary text: Elliot Williams, *Make: AVR Programming* (2015); ARM manual: ST UM1472 (STM32F407VG Discovery).

> [!warning] Watch out
> Slide 7 lists "LPC2148 Datasheet". That chip is **not** used—the course ARM board is the **STM32F407 Discovery (UM1472)**.

### Slide 8 · Assessment and grading
![[cmpe453_lecture_00_lecture0_p008.jpg]]
- Weights: midterm 32, final 50, labs 18 (6 labs $\times$ 3 pts, **no make-up**):
$$\text{total}=0.32\cdot\text{midterm}+0.50\cdot\text{final}+\text{lab points}$$
- One missed lab costs 3 course points, equivalent to $3/0.5=6$ points on the final.

> [!question]- Check (deck A, slide 8): A student scores 60 on the midterm, 70 on the final, and completes 5 of 6 labs with full marks. Compute the weighted total.
> Labs: $5\times 3=15$. Total: $0.32(60)+0.50(70)+15=19.2+35+15=$ **69.2**.

### Slide 9 · Attendance policy
![[cmpe453_lecture_00_lecture0_p009.jpg]]
- Attendance is tracked across lectures and labs.

> [!warning] Watch out
> Below 50% attendance guarantees **FX** regardless of exam scores. Having $\ge 50\%$ (including exactly 50%) only removes FX—it does not guarantee a pass.

> [!question]- Check (deck A, slide 9): Out of 56 total class hours, a student attends 27 and has a weighted total of 69.2. What grade results, and what is the minimum attendance needed?
> $27/56=48.2\%<50\%\implies$ **FX** regardless of the 69.2 score. Minimum needed: $0.5\times 56=$ **28 hours**.

## 3. Labs and software (L0 slides 10–12)

### Slide 10 · Lab platforms
![[cmpe453_lecture_00_lecture0_p010.jpg]]
- Labs 1–4 run on the Arduino Uno (AVR); Labs 5–6 move to the STM32 Discovery (ARM).

### Slide 11 · Arduino IDE and Tinkercad
![[cmpe453_lecture_00_lecture0_p011.jpg]]
| Tool | Role | Used for |
|---|---|---|
| Tinkercad | Browser circuit simulator (no board needed) | Testing before wiring |
| Arduino IDE | Editor + compiler + flash uploader | Labs 1–4 (Uno) |
| STM32CubeIDE | ST IDE for STM32 projects | Labs 5–6 (Discovery) |

> [!info] Own setup
> Plain C with `avr-gcc`, `make`, `avrdude` (Uno) and STM32CubeMX + CMake + OpenOCD (Discovery) produces identical machine code; know the IDE too for lab sheets.

> [!question]- Check (deck A, slides 10–11): Which tool tests a Uno circuit at home without hardware, which uploads code in the lab (and what does it do that the first cannot), and which programs the Discovery board?
> Home: **Tinkercad** (simulates in browser, never touches real hardware). Lab: **Arduino IDE** (compiles and flashes the real ATmega328P over USB). Discovery: **STM32CubeIDE**.

### Slide 12 · STM32CubeIDE welcome screen
![[cmpe453_lecture_00_lecture0_p012.jpg]]
- Entry points: new STM32 project, import from a CubeMX `.ioc` file, or import an existing project/example.

## 4. The parts box, AVR versus ARM (L0 slide 13)

### Slide 13 · Lab kit components and MCU specs
![[cmpe453_lecture_00_lecture0_p013.jpg]]
- **Board vs. chip:** Arduino Uno is the board; **ATmega328P** is the MCU (registers and memory belong to the chip). Largest 8-bit value: $2^8-1=255$.

| | AVR: ATmega328P (Uno) | ARM: STM32F407VG (Discovery) |
|---|---|---|
| Width / clock | 8-bit / 16 MHz | 32-bit (Cortex-M4F) / up to 168 MHz |
| Flash / SRAM / EEPROM | 32 KB / 2 KB / 1 KB | 1 MB / 192 KB / none |

- **Memory retention:** Flash (program) and EEPROM (settings) survive power-off; SRAM (variables) does not.
- **Kit wiring essentials:**
  - **LED + resistor:** anode (+) longer leg $\to$ cathode (−) flat side; keep pin $\le 20\text{ mA}$ (40 mA max) via $R=(V_{cc}-V_f)/I$ ($V_f\approx 2\text{ V}\implies 330\ \Omega$ gives $9.1\text{ mA}$ at 5 V).
  - **Breadboard:** 5-hole middle strips short together per row across the centre gap; outer rails carry 5 V/GND.
  - **Button & touch:** wire button pin-to-GND with internal pull-up (open = 1, pressed = 0); touch `SIG` goes HIGH when touched.
  - **LDR divider:** with LDR on 5 V side and $R_1$ to GND, $V_{\text{out}}=V_{cc}\cdot R_1/(R_{\text{LDR}}+R_1)$ (brighter $\implies$ lower $R_{\text{LDR}}\implies$ higher $V_{\text{out}}$).
  - **7-segment:** give each segment (a–g) its own resistor so digits like 8 don't dim vs. 1.

> [!question]- Check (deck A, slide 13): (a) A yellow LED ($V_f=2.1\text{ V}$) runs from a 5 V pin at target $\le 15\text{ mA}$; pick from $150, 220, 330\ \Omega$ and find the actual current. (b) With an LDR on the 5 V side and $R_1=10\text{ k}\Omega$ to GND, compute $V_{\text{out}}$ in dark ($40\text{ k}\Omega$) vs. bright light ($2.5\text{ k}\Omega$).
> (a) $R=(5-2.1)/0.015=193.3\ \Omega\implies$ pick **$220\ \Omega$**, giving $I=2.9/220=13.2\text{ mA}$ ($150\ \Omega$ gives $19.3\text{ mA}$, above target).
> (b) Dark: $5\cdot 10/(40+10)=$ **1.0 V**. Bright: $5\cdot 10/(2.5+10)=$ **4.0 V**.

## B. Lecture 1: overview, microcontrollers and AVR

## 5. What an embedded system is (L1 slides 2–6)

### Slide 2 · Computing systems everywhere
![[cmpe453_lecture_00_lecture1_p002.jpg]]
- Contrasts familiar general-purpose desktop PCs against the far more numerous invisible embedded computers.

### Slide 3 · Embedded system definition and scale
![[cmpe453_lecture_00_lecture1_p003.jpg]]
- Dedicated computer inside a product (**sensors $\to$ MCU $\to$ actuators**); billions/year vs. millions of desktops.

> [!question]- Check (deck B, slide 3): Classify laptop, washing-machine controller, web server, and ABS unit as embedded or not, and explain the volume gap vs. desktops.
> **Embedded:** washing-machine controller, ABS unit (dedicated, invisible). **Not:** laptop, web server (general-purpose). One home/car has dozens of cheap embedded controllers vs. a few desktops.

### Slide 4 · Short list of embedded systems
![[cmpe453_lecture_00_lecture1_p004.jpg]]
- Every device on the list follows the same sense–compute–actuate loop.

> [!question]- Check (deck B, slide 4): Name one sensor and one actuator for (a) anti-lock brakes and (b) a temperature controller.
> (a) Wheel-speed sensors $\to$ brake-pressure release valves. (b) Temperature sensor $\to$ heater/cooler relay.

### Slide 5 · Dedicated PCs and hidden controllers
![[cmpe453_lecture_00_lecture1_p005.jpg]]
- Function—not form factor—defines an embedded system: even a PC dedicated to an assembly line counts.

> [!question]- Check (deck B, slide 5): Why does slide 5 classify a manufacturing-line PC as embedded when slide 3 says "other than a desktop computer"?
> It runs dedicated software with line interfaces for one fixed task inside a larger system, never as a general-purpose desktop.

### Slide 6 · Application domains and distribution
![[cmpe453_lecture_00_lecture1_p006.jpg]]
- Spans consumer, transport, plant control, and networks across three scopes: local, locally distributed (LAN), and geographically distributed.

> [!question]- Check (deck B, slide 6): Classify by distribution scope: (a) microwave oven, (b) aircraft flight controllers on an on-board LAN, (c) nationwide bank ATMs.
> (a) **Local**; (b) **locally distributed**; (c) **geographically distributed**.

## 6. Parts and characteristics (L1 slides 7–11)

### Slide 7 · Parts of an embedded system
![[cmpe453_lecture_00_lecture1_p007.jpg]]
- Hardwired unit holds fixed hardware blocks (application-specific logic, timers, A/D & D/A) alongside CPU, memory, and user I/O.

> [!question]- Check (deck B, slide 7): From the diagram, which blocks interface with the environment, which talks to the user, and what sits inside the hardwired unit?
> Environment: **sensors** (in) and **actuators** (out). User: **I/O block**. Hardwired unit: application-specific logic, timers, and A/D + D/A converters.

### Slide 8 · Sense–convert–decide–actuate and SoC
![[cmpe453_lecture_00_lecture1_p008.jpg]]
- **System on a Chip (SoC)** integrates processor, memory, converters, and logic onto a single silicon die.

> [!question]- Check (deck B, slide 8): Trace the four steps (sensor, conversion, decision, actuator) for the airbag accelerometer.
> Accelerometer outputs analog deceleration voltage $\to$ ADC digitises it $\to$ software compares against crash threshold $\to$ fires airbag igniter if exceeded.

### Slide 9 · Functions and design criteria
![[cmpe453_lecture_00_lecture1_p009.jpg]]
- Separates physical **monitoring/control** from pure **information processing**; domain dictates top priority (e.g., safety over cost).

> [!question]- Check (deck B, slide 9): Classify (a) car cruise control and (b) modem data compression by function type, and name the top criterion for a pacemaker.
> (a) **Monitoring and control**; (b) **information processing**. Pacemaker top priority: **safety and reliability**.

### Slide 10 · Common characteristics
![[cmpe453_lecture_00_lecture1_p010.jpg]]
- **Single-functioned**, **tightly constrained** (cost/power/size), and **reactive & real-time** (meets deadlines, not necessarily high GHz).

> [!question]- Check (deck B, slide 10): Correct the claim: "Real-time means the processor is very fast."
> **Real-time** means guaranteeing results within a deadline when the environment changes. A slow 8-bit MCU that always meets its millisecond deadline is real-time; a fast PC with unpredictable pauses is not.

### Slide 11 · Digital camera block diagram
![[cmpe453_lecture_00_lecture1_p011.jpg]]
- Combines sensor (CCD), converters (A2D/D2A), dedicated DSP/codec blocks, and serial interface (UART).

> [!question]- Check (deck B, slide 11): Name the two analog/digital converter blocks, the serial PC link block, and why the camera is only mildly real-time.
> Converters: **A2D** and **D2A**. Serial link: **UART**. Only mildly real-time because it reacts to button presses and small delays saving a photo cause no failure.

## 7. Small, medium and large scale (L1 slides 12–15)

### Slide 12 · Three complexity scales
![[cmpe453_lecture_00_lecture1_p012.jpg]]
- Categorises embedded systems by hardware/firmware complexity and performance into small, medium, and large scale.

### Slide 13 · Small-scale embedded systems
![[cmpe453_lecture_00_lecture1_p013.jpg]]
- 8/16-bit MCU/MPU, low cost, optional OS—the Arduino Uno (8-bit ATmega328P) belongs here.

### Slide 14 · Medium-scale embedded systems
![[cmpe453_lecture_00_lecture1_p014.jpg]]
- 16/32-bit MCUs or DSPs running a GPOS (general-purpose OS) or RTOS (real-time OS).

### Slide 15 · Large-scale embedded systems
![[cmpe453_lecture_00_lecture1_p015.jpg]]
- 32/64-bit RISC, multicore, or reconfigurable SoCs with high-performance RTOS and complex firmware.

> [!question]- Check (deck B, slides 12–15): Classify (a) an 8-bit TV remote with no OS, (b) a 32-bit MCU + DSP running an RTOS, (c) a 64-bit multicore reconfigurable SoC, and (d) the course's STM32F407.
> (a) **Small**; (b) **Medium**; (c) **Large**; (d) **Medium** (single-core low-cost 32-bit MCU, bare-metal or small RTOS—width alone does not make it large scale).

## 8. Microprocessor versus microcontroller (L1 slides 16–17)

### Slide 16 · MPU vs. MCU block diagrams
![[cmpe453_lecture_00_lecture1_p016.jpg]]
- MPU connects CPU to 5 external chips over board buses; MCU integrates all 6 blocks inside one chip via internal buses.

> [!warning] Watch out
> "MCU has on-chip memory" does **not** mean an MPU system lacks memory—an MPU puts RAM/ROM on separate external chips.

> [!question]- Check (deck B, slide 16): How many chips do the MPU and MCU diagrams each use for CPU, RAM, ROM, I/O, timer, and serial port, and what links the blocks?
> MPU: **6 separate chips** linked by board buses. MCU: **1 chip** linked by internal buses.

### Slide 17 · MPU vs. MCU trade-offs
![[cmpe453_lecture_00_lecture1_p017.jpg]]
| | Microprocessor (MPU) | Microcontroller (MCU) |
|---|---|---|
| Memory & I/O | External, sized to need | Fixed on-chip |
| Use / trade-off | General-purpose; flexible but bulkier | Single-task embedded; small, cheap, low power |

> [!question]- Check (deck B, slide 17): A finished data logger suddenly needs $4\times$ more RAM. Which architecture allows this without swapping the processor chip, and at what cost?
> **MPU** (external RAM chip can be upgraded). Cost: bulkier board, more chips, higher cost and power. An MCU's on-chip RAM is fixed.

## 9. About the AVR and the ATmega328P (L1 slides 18–23)

### Slide 18 · AVR CPU and fetch–decode–execute cycle
![[cmpe453_lecture_00_lecture1_p018.jpg]]
- 8-bit RISC core (simple, fixed-step instructions).
- Right diagram, bottom-up: **PC** points to next instruction $\to$ **fetch** from program memory $\to$ **decoder** picks opcode/registers $\to$ **ALU** computes $\to$ updates **registers & flags** (zero, carry for branches).

> [!question]- Check (deck B, slide 18): Trace the five blocks in order for "add R2 to R1".
> 1. **PC** supplies address $\to$ 2. **Memory/fetch** reads instruction $\to$ 3. **Decoder** selects ADD, R1, R2 $\to$ 4. **ALU** adds them $\to$ 5. **Registers & flags** store sum in R1 and update flags (e.g. carry).

### Slide 19 · AVR memories and clock tree
![[cmpe453_lecture_00_lecture1_p019.jpg]]
- **Memories:** Flash (compiled code, non-volatile), RAM (temporary variables, volatile), EEPROM (small persistent settings).
- **Clock:** fresh AVR divides internal 8 MHz RC by 8 $\to$ 1 MHz; the **Uno uses an external 16 MHz crystal** (assumed by all later course timing).

> [!question]- Check (deck B, slide 19): (a) Match compiled code, loop counter, and saved calibration value to Flash/RAM/EEPROM. (b) Compute clock period $T=1/f$ at 1 MHz and 16 MHz, plus ticks per 1 ms at 16 MHz.
> (a) Code $\to$ **Flash** (kept); counter $\to$ **RAM** (lost); calibration $\to$ **EEPROM** (kept, writable).
> (b) At 1 MHz: $1\ \mu\text{s}$. At 16 MHz: $62.5\text{ ns}$, giving $16\,000$ ticks per 1 ms.

### Slide 20 · AVR I/O, serial units, and timers
![[cmpe453_lecture_00_lecture1_p020.jpg]]
- **I/O levels:** slide rule-of-thumb is $V_{cc}/2$; datasheet guarantees logic 1 only $\ge 0.6\,V_{cc}$ (3.0 V) and logic 0 only $\le 0.3\,V_{cc}$ (1.5 V at 5 V).
- **Serial (usable simultaneously):** USART (PC link), SPI (fast short-range), I2C (2 wires, 7-bit address $\to 2^7=128$ devices).
- **Timers:** T/C0 (8-bit, 256 steps), T/C1 (16-bit, 65 536 steps), T/C2 (8-bit).

> [!question]- Check (deck B, slide 20): At 16 MHz (1 tick/clock), how long until Timer 0 (8-bit) and Timer 1 (16-bit) overflow? Also pick USART, SPI, or I2C to connect five sensors with minimum wires.
> Timer 0: $256/(16\times 10^6)=$ **16 µs**. Timer 1: $65\,536/(16\times 10^6)=$ **4.096 ms**. Minimum-wire multi-sensor bus: **I2C** (2 wires).

### Slide 21 · AVR ADC and interrupts
![[cmpe453_lecture_00_lecture1_p021.jpg]]
- **10-bit ADC (6 channels, PC0–PC5):** maps $0\text{–}V_{\text{ref}}$ (5 V on Uno) to $0\text{–}1023$ ($4.88\text{ mV/step}$):
$$\text{code}=\left\lfloor\frac{V_{\text{in}}}{V_{\text{ref}}}\cdot 1024\right\rfloor$$
- **Interrupts:** hardware triggers an ISR on events (timer match, ADC done, serial byte) so the main loop avoids polling.

> [!question]- Check (deck B, slide 21): For a 10-bit ADC with $V_{\text{ref}}=5\text{ V}$, compute the step size and integer code for $V_{\text{in}}=3.3\text{ V}$. Which hardware units trigger "counter value reached" and "conversion finished"?
> Step: $5/1024=4.88\text{ mV}$. Code: $\lfloor(3.3/5)\cdot 1024\rfloor=\lfloor 675.84\rfloor=$ **675**. Interrupt sources: **timer/counter** and **ADC**.

### Slide 22 · ATmega328P block diagram and pinout
![[cmpe453_lecture_00_lecture1_p022.jpg]]
- **23 I/O pins** = PORTD (8) + PORTB (8) + PORTC (7) = 28 package pins minus 5 power/ref pins (VCC, 2$\times$GND, AREF, AVCC).
- On the Uno, PB6/PB7 (16 MHz crystal) and PC6 (RESET) are taken, leaving **20 usable I/O pins**.

> [!question]- Check (deck B, slide 22): Does `uint16_t buf[1500];` fit in the ATmega328P's 2 KB SRAM? What is PB5's package pin and alternate function?
> $1500\times 2=3000\text{ B}>2048\text{ B}\implies$ **does not fit** (theoretical max 1024 elements, less in practice with stack/globals). PB5 is **pin 19**, alternate function **SCK** (SPI clock).

### Slide 23 · ATmega328P port banks and registers
![[cmpe453_lecture_00_lecture1_p023.jpg]]
- One 8-bit register controls a whole bank (bit $n$ = pin $n$): read levels via `PINB`, drive outputs via `PORTB`.

> [!question]- Check (deck B, slide 23): After `PORTB = 42;` (all outputs), which PB pins are HIGH? What value sets only PB0 and PB5 HIGH?
> $42=32+8+2=\texttt{0b00101010}\implies$ **PB5, PB3, PB1** HIGH. Only PB0 and PB5: $2^0+2^5=$ **33** (`0b00100001`).

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Embedded system | Dedicated computer inside a device: sensors $\to$ MCU $\to$ actuators |
| MCU vs. MPU | MCU = CPU + memory + I/O on one chip; MPU = CPU only (external memory) |
| Course boards | Arduino Uno (ATmega328P, 8-bit, 16 MHz); STM32F407 Discovery (32-bit ARM) |
| ATmega328P memory | 32 KB Flash, 2 KB SRAM, 1 KB EEPROM; max 8-bit value $2^8-1=255$ |
| LED resistor / LDR | $R=(V_{cc}-V_f)/I$; $V_{\text{out}}=V_{cc}\cdot R_1/(R_{\text{LDR}}+R_1)$ |
| 10-bit ADC code | $\lfloor (V_{\text{in}}/V_{\text{ref}})\cdot 1024\rfloor$ ($4.88\text{ mV/step}$ at 5 V) |
| Grade & rules | $0.32\cdot\text{midterm}+0.50\cdot\text{final}+\text{labs}$; no lab make-up; $<50\%$ attendance = FX |

## Check yourself
> [!question]- 1. Does a microprocessor contain its own program memory on-chip? Explain the difference from a microcontroller.
> **No.** An MPU is CPU-only; program memory sits on external chips. Integrating CPU, memory, and I/O on one chip defines an MCU.

> [!question]- 2. A smart thermostat reads a temperature sensor, updates a display, and switches a heater relay. Classify sensors vs. actuators and name the required on-chip MCU units.
> **Sensor:** temperature sensor. **Actuators:** display, heater relay. **MCU units:** CPU + Flash, RAM, ADC (or I2C), output GPIO pins, timer.

> [!question]- 3. Midterm 45, final 55, labs 12. Compute the weighted total.
> $0.32(45)+0.50(55)+12=14.4+27.5+12=$ **53.9**.

> [!question]- 4. Two labs missed, full marks on the other four, midterm 50. What final score yields a total of 60?
> Labs $4\times 3=12$, midterm $0.32(50)=16$ (subtotal 28). Need $60-28=32$ from final $\implies 0.5x=32\implies x=$ **64**.

> [!question]- 5. Compare the course's AVR and ARM MCUs on data width, clock speed, and Flash/SRAM.
> 8-bit vs. 32-bit; 16 MHz vs. up to 168 MHz; 32 KB / 2 KB vs. 1 MB / 192 KB.

> [!question]- 6. In Lab 1, the yellow LED is on Uno pin 12. Identify the port bit and write the two C lines that turn it on.
> D8–D13 map to PB0–PB5, so D12 = **PB4**.
> ```c
> DDRB  |= (1 << PB4);   // output
> PORTB |= (1 << PB4);   // HIGH (LED on)
> ```

## Links
- Course index: [[README|CMPE453 Home]]
- Next: [[CMPE453 L02.1 - AVR toolchain]]
- Full step-by-step notes (PDF, Lecture 0 only): [CMPE453_Lecture_00_Course_Intro.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lecture_notes/lecture_00/CMPE453_Lecture_00_Course_Intro.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lecture_notes/lecture_00/CMPE453_Lecture_00_Course_Intro.pdf`
- Original slides, Lecture 0 (PDF): [Lecture0.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_00/Lecture0.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_00/Lecture0.pdf`
- Original slides, Lecture 1 (PDF): [Lecture1.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_00/Lecture1.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_00/Lecture1.pdf`
- Quiz: [[CMPE453 L00 - Course intro and lab kit - quiz]]

Slides not embedded: Lecture 0 page 1, Lecture 1 page 1 (title slides).
