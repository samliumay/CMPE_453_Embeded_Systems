---
course: CMPE 453 Embedded Systems
lecture: 8
title: "Interrupt handling: INT0, INT1 and pin-change interrupts"
tags: [cmpe453, lecture]
slides: lectures/lecture_8/Lecture8.pdf
---
# CMPE 453 · Lecture 8 · Interrupt handling

> [!summary] In short
> - An **interrupt** pauses main on a hardware event, runs a short **ISR**, and resumes main without polling overhead or missed short pulses.
> - CPU sequence: finish current instruction $\to$ push next `PC` on stack (`SP -= 2`) $\to$ clear global `I` bit in `SREG` $\to$ jump to vector table $\to$ run ISR $\to$ `RETI` pops `PC` and sets `I = 1`.
> - An ISR executes iff three bits are `1` simultaneously: **flag** $\land$ **local enable** $\land$ **global `I`** (`sei()`/`cli()`).
> - **External interrupts:** `INT0` (`PD2`/D2), `INT1` (`PD3`/D3). `EICRA` sets trigger (`00` low, `01` any change, `10` falling, `11` rising), `EIMSK` enables, `EIFR` holds flags (write-1-to-clear).
> - **Pin-change interrupts (PCINT):** 23 pins in 3 banks (`PCMSK0/1/2` $\to$ `PCICR` `PCIE0/1/2` $\to$ `sei()`), `PCIFR` flags, **any change only**, one shared ISR per port.
> - **C rules:** `ISR(name_vect)`, keep ISRs tiny, mark all shared variables **`volatile`**, and guard multi-byte (16-bit) shared reads with `ATOMIC_BLOCK(ATOMIC_RESTORESTATE)`.

## 1. What an interrupt is (slide 2)

### Slide 2 · Interrupts vs. polling, priority, and masking
![[cmpe453_lecture_8_lecture8_p002.jpg]]

- **Polling** wastes CPU cycles repeatedly asking the device and misses pulses shorter than one main-loop period; **interrupts** latch the event in a hardware flag and react in a few clock cycles.
- **Priority** breaks ties when multiple flags wait; **masking** disables individual sources or all interrupts globally.

> [!question]- Check (slide 2): A main loop takes $350\text{ ms}$ per turn and polls a button once per turn. (a) Give the worst-case reaction delay and whether a $120\text{ ms}$ press can be missed. (b) How do both change with an interrupt?
> (a) Up to **$350\text{ ms}$**; **yes**, a $120\text{ ms}$ press occurring between two checks is completely missed. (b) Hardware latches the edge in a flag and enters the ISR within a few clock cycles ($<1\ \mu\text{s}$), so the press is never missed.

## 2. The ISR and the interrupt vector table (slide 3)

### Slide 3 · ATmega328P interrupt vector table and priority
![[cmpe453_lecture_8_lecture8_p003.jpg]]

- Flash word address of vector number $n$ ($n=1\dots 26$) is **$2(n-1)$** (each entry is a 2-word `jmp` instruction). **Lower vector number = higher priority** (`RESET` $\to$ `INT0` $\to$ `INT1` $\to$ `PCINT0/1/2` $\to$ `WDT` $\to$ timers $\to$ SPI $\to$ USART $\to$ ADC $\to$ ...).
- **Missing-ISR trap (beyond slides):** unused vectors point to `__bad_interrupt`, which jumps to `0x0000`—enabling an interrupt without a matching `ISR(...)` silently resets the MCU.

> [!warning] Slide typo (slide 3)
> The table prints `0x002` for `INT0`; the 4-digit hex word address is **`0x0002`**.

> [!question]- Check (slide 3): (a) Compute the flash word address of vector 22 (`ADC`). (b) `TIMER0_OVF` (vec 17), `INT1` (vec 3), and `PCINT0` (vec 4) all fire at the same instant while enabled. In what order do their ISRs execute?
> - **(a) Flash word address:** $\text{addr} = 2(n - 1) = 2(22 - 1) = 42 = 2 \times 16 + 10 =$ **`0x002A`**.
> - **(b) Execution order:** lowest vector number has highest priority $\implies$ **`INT1` (3) $\to$ `PCINT0` (4) $\to$ `TIMER0_OVF` (17)**.

## 3. What the CPU does when an interrupt arrives (slides 4–5)

### Slide 4 · Saving `PC` on the stack and vectoring
![[cmpe453_lecture_8_lecture8_p004.jpg]]

- Hardware finishes the **current** instruction, pushes the **next** `PC` (2 bytes on ATmega328P, so `SP` decrements by 2 in SRAM from `0x08FF` downward), clears the edge/timer flag, and loads the vector address ($\ge 4$ clocks = $0.25\ \mu\text{s}$ at $16\text{ MHz}$).
- CPU saves only `PC`; `avr-gcc` automatically generates prologue/epilogue code to push/pop `SREG` and modified working registers.
- **Concrete trace:** if `SP = 0x08FF`, next main `PC = 0x0124`, and `INT0` fires: `INTF0` latches $\to$ CPU pushes `0x0124` (`SP = 0x08FD`), clears `I` and `INTF0`, loads `PC = 0x0002` $\to$ `jmp` to `ISR(INT0_vect)` $\to$ `RETI` pops `0x0124` (`SP = 0x08FF`) and restores `I = 1`.

> [!question]- Check (slide 4): Before `PCINT1` (vector 5) fires, `SP = 0x08F0` and the next main instruction is at `0x0200`. Give `PC` and `SP` upon entering the vector table and after `RETI`. Why save the *next* instruction address?
> Vector 5 address $=2(5-1)=\texttt{0x0008}$. On entry: **`PC = 0x0008`**, **`SP = 0x08EE`**. After `RETI`: **`PC = 0x0200`**, **`SP = 0x08F0`**. The current instruction already finishes before vectoring; saving its address would execute it twice.

### Slide 5 · Global `I` bit masking, `RETI`, and queued interrupts
![[cmpe453_lecture_8_lecture8_p005.jpg]]

- Entering an ISR automatically clears `SREG.I = 0` (preventing nested interrupts), and `RETI` pops `PC` and restores `I = 1`.
- **"Served in order"** means **priority (vector) order**, not arrival order. Events arriving during an ISR still set their 1-bit flags and wait (two events from the same source merge into one), and the CPU executes **one instruction of main** after `RETI` before taking the next pending ISR.
- Because `I = 0` blocks all other interrupts, **long ISRs drop UART bytes or timer ticks**.

> [!question]- Check (slide 5): While `ISR(INT0_vect)` is running, enabled `PCINT0` (vec 4) and `TIMER1_OVF` (vec 14) events occur. (a) Do they preempt `INT0`? (b) Trace what runs after `INT0`'s `RETI`.
> (a) **No** (`I = 0` inside the ISR; only their flags latch). (b) `RETI` sets `I = 1` $\to$ 1 instruction of main $\to$ **`PCINT0`** (higher priority) $\to$ `RETI` $\to$ 1 instruction of main $\to$ **`TIMER1_OVF`** $\to$ main resumes.

## 4. Kinds of interrupts and the vector for one pin (slides 6–7)

### Slide 6 · External vs. internal interrupts and enable/flag pairs
![[cmpe453_lecture_8_lecture8_p006.jpg]]

- Every interrupt source has a **flag bit** (set by hardware on the event) and an **enable bit** (e.g., USART0 in `UCSR0A`/`UCSR0B`: `RXC0`/`RXCIE0` bit 7, `TXC0`/`TXCIE0` bit 6, `UDRE0`/`UDRIE0` bit 5; see [[CMPE453 L05.2 - Programming the USART]]).

> [!warning] Slide error (slide 6)
> Calling USART transmit a "software interrupt" is inaccurate—it is an **internal (peripheral) hardware interrupt** triggered by the USART transmitter (`TXCn`). AVR has no software-interrupt instruction.

> [!question]- Check (slide 6): For ATmega328P USART transmit-complete interrupt, name the enable bit/register, flag bit/register, C enable line, and `ISR(...)` header.
> Enable: `TXCIE0` (bit 6, `UCSR0B`); flag: `TXC0` (bit 6, `UCSR0A`). Code: `UCSR0B |= (1 << TXCIE0);` (plus `sei();`) and `ISR(USART_TX_vect)`.

### Slide 7 · Mapping a pin to an avr-libc `ISR(..._vect)` name
![[cmpe453_lecture_8_lecture8_p007.jpg]]

- `<avr/interrupt.h>` macro `ISR(name_vect)` places the `jmp` at the matching vector (datasheet source name with `_` for spaces + `_vect`, e.g., `PD7` $\in$ port D $\to$ `ISR(PCINT2_vect)` at `0x000A`).
- **Key avr-libc vector names (beyond slides):**

| Source | `avr-libc` vector | Source | `avr-libc` vector |
|---|---|---|---|
| External `INT0` / `INT1` | `INT0_vect`, `INT1_vect` | `TIMER0` / `1` / `2` OVF | `TIMER0_OVF_vect`, `TIMER1_OVF_vect`, `TIMER2_OVF_vect` |
| Pin-change banks 0–2 | `PCINT0_vect`, `PCINT1_vect`, `PCINT2_vect` | `TIMER0` / `1` / `2` COMPA | `TIMER0_COMPA_vect`, `TIMER1_COMPA_vect`, `TIMER2_COMPA_vect` |
| USART Rx / UDRE / Tx | `USART_RX_vect`, `USART_UDRE_vect`, `USART_TX_vect` | `ADC` / `SPI` / `TWI` | `ADC_vect`, `SPI_STC_vect`, `TWI_vect` |

- **Misspelled vector trap:** `ISR(PCINT23_vect)` triggers only a compiler warning; the real vector keeps `__bad_interrupt` and resets the MCU on the first edge. Note `PCINT2` names both group 2 (port D) and pin `PB2`.

> [!warning] Slide error (slide 7)
> The vector table excerpt stops at `0x002E`, omitting vectors 25–26: **TWI (`0x0030`)** and **SPM READY (`0x0032`)**.

> [!question]- Check (slide 7): A button moves from `PD7` to `PC3` (Uno `A3`). Give the new vector address and `ISR(...)` header, and state what happens if you enable `PC3` while leaving `ISR(PCINT2_vect)` in code.
> `PC3` is port C $\to$ `PCINT1` at **`0x0008`**, header **`ISR(PCINT1_vect)`**. Keeping only `PCINT2_vect` leaves `0x0008` pointing to `__bad_interrupt`, so the first button change **resets the MCU**.

## 5. Example with INT0: task, pinout, and CPU blocks (slides 8–10)

### Slide 8 · Blinking LED0 in main while INT0 handles button/LED1
![[cmpe453_lecture_8_lecture8_p008.jpg]]

- Main spends ~100% of its time in `_delay_ms(200)` blinking LED0; offloading the button to `INT0` gives instant microsecond response to LED1 without disturbing the blink rhythm.
- Button wires `PD2` (with internal pull-up enabled) to GND: released = `1`, pressed = `0` ([[CMPE453 L04 - Digital input and pull-ups]]).

> [!question]- Check (slide 8): What two visible flaws appear if the button in this task is polled once per loop instead of using `INT0`?
> Up to $200\text{ ms}$ response lag on LED1, and any tap shorter than $200\text{ ms}$ occurring inside `_delay_ms(200)` is completely missed.

### Slide 9 · Arduino Uno interrupt pin mapping
![[cmpe453_lecture_8_lecture8_p009.jpg]]

- Fixed external pins: **`INT0` = `PD2` (D2)**, **`INT1` = `PD3` (D3)**.
- Pin-change banks: `PCINT0..5` = `PB0..5` (D8–D13; `PB6..7` crystal), `PCINT8..13` = `PC0..5` (A0–A5; `PC6` RESET), `PCINT16..23` = `PD0..7` (D0–D7).

> [!question]- Check (slide 9): Give the Uno pin for `INT1`, the `PCINT` number and bank for `D8` and `A5`, and state whether `INT0` can be reassigned to `D7`.
> `INT1` = **`D3`** (`PD3`); `D8` (`PB0`) = **`PCINT0`** (bank 0); `A5` (`PC5`) = **`PCINT13`** (bank 1). **No**, `INT0` is hardwired to `PD2` (`D2`); `D7` (`PD7`/`PCINT23`) must use `PCINT2`.

### Slide 10 · AVR CPU block diagram during an interrupt
![[cmpe453_lecture_8_lecture8_p010.jpg]]

- Block roles: **I/O Modules** set flags $\to$ **Interrupt Unit** arbitrates priority $\to$ **Status & Control** (`SREG.I`) gates entry $\to$ **Program Counter** pushes to stack in **Data SRAM** and loads vector from **Flash Program Memory**.

> [!question]- Check (slide 10): Name the CPU block holding (a) the vector table, (b) the saved return address during an ISR, (c) the global `I` bit, and (d) priority arbitration.
> (a) **Flash Program Memory** (`0x0000`–`0x0033`); (b) **Data SRAM** (stack); (c) **Status and Control** (`SREG`); (d) **Interrupt Unit**.

## 6. External interrupt registers: `SREG`, `EIMSK`, `EICRA` (slides 11–13)

### Slide 11 · `SREG` and global interrupt enable (`I`)
![[cmpe453_lecture_8_lecture8_p011.jpg]]

- `SREG` bit 7 (`I`) resets to **`0`** (all interrupts disabled). Control via `<avr/interrupt.h>` macros **`sei();`** (set `I=1`) and **`cli();`** (clear `I=0`). Bits 6..0 (`T H S V N Z C`) are ALU flags.

> [!warning] Slide error (slide 11)
> The slide says `I = 1` enables interrupts with their "**flag** bits set to 1"; it means their **enable (mask)** bits. Firing requires `flag` $\land$ `enable` $\land$ `I`.

> [!question]- Check (slide 11): `INT0` is configured for falling edge. While `cli()` disables interrupts for $3\text{ ms}$, the button is pressed (a) once, (b) twice. What happens after `sei()` in each case?
> (a) `INTF0` latches `1` while `I=0`; after `sei()` + 1 instruction, `ISR(INT0_vect)` runs **once** (delayed, not lost). (b) A 1-bit flag cannot count to 2, so the ISR still runs only **once** (one press is lost).

### Slide 12 · `EIMSK` (and `EIFR` write-1-to-clear)
![[cmpe453_lecture_8_lecture8_p012.jpg]]

- `EIMSK`: bit 1 = `INT1`, bit 0 = `INT0` (`0x01` INT0 only, `0x02` INT1 only, `0x03` both).
- **`EIFR` (beyond slides):** holds `INTF1` (bit 1) and `INTF0` (bit 0). Hardware sets flags even when masked, auto-clears them on ISR entry, and software clears a stale flag by **writing `1`**: `EIFR = (1 << INTF0);` (always `=`, not `|=`).

> [!question]- Check (slide 12): With `EIMSK = 0x02`, `I = 1`, and falling-edge mode on both pins, `PD2` falls and then `PD3` falls. Which ISR runs? What happens immediately if you later execute `EIMSK |= (1 << INT0);`, and how do you prevent it?
> Only **`ISR(INT1_vect)`** runs (`0x02` enables only `INT1`); `PD2` still sets `INTF0`. Enabling `INT0` later fires `ISR(INT0_vect)` immediately for the stale edge unless you clear it first with **`EIFR = (1 << INTF0);`**.

### Slide 13 · `EICRA` trigger sense control (`ISC11:10`, `ISC01:00`)
![[cmpe453_lecture_8_lecture8_p013.jpg]]

- `EICRA` bits 3..2 = `ISC11:10` (`INT1`), bits 1..0 = `ISC01:00` (`INT0`): **`00`** low level (default), **`01`** any change, **`10`** falling edge, **`11`** rising edge.
- **Low-level (`00`) trap:** re-triggers continuously while the pin stays low (main gets only 1 instruction between runs); `EIFR` stays 0. Also note `EICRA |= ...` won't clear previously set `ISC` bits—use `=` or clear first.
- **Example (`INT0` falling + `INT1` rising):** `EICRA = (1 << ISC11) | (1 << ISC10) | (1 << ISC01);` (`0x0E`), `EIMSK = (1 << INT1) | (1 << INT0);` (`0x03`), `sei();`. Writing an output pin on `PD2`/`PD3` also fires `INT0`/`INT1` (AVR's way to trigger a software interrupt).

> [!question]- Check (slide 13): (a) Give `EICRA` in hex for `INT0` rising edge and `INT1` any logical change. (b) Decode `EICRA = 0x09`. (c) Which `ISC` mode gives exactly one interrupt per active-low pulse?
> - **(a) Encode `EICRA` (`[7:4]=0000`, `ISC11:10` at b3:2, `ISC01:00` at b1:0):** `INT1` any change $\to$ `ISC11:10 = 01`; `INT0` rising edge $\to$ `ISC01:00 = 11` $\implies$ `0b0000_0111` = **`0x07`**.
> - **(b) Decode `0x09` = `0b0000_1001`:** `ISC11:10 (b3:2) = 10` $\to$ `INT1` **falling edge**; `ISC01:00 (b1:0) = 01` $\to$ `INT0` **any logical change**.
> - **(c) Single trigger:** **Falling (`10`)** or **rising (`11`)** (`01` fires twice; `00` loops continuously while low).

## 7. The INT0 program and ISR safety rules (slide 14)

### Slide 14 · Complete `INT0` program, bounce, `volatile`, and atomicity
![[cmpe453_lecture_8_lecture8_p014.jpg]]

- `EICRA |= (1 << ISC00)` picks **any change** (`01`) so the ISR runs on both press and release, copying the live pin level (`bit_is_clear(BUTTON_PIN, BUTTON)`) to LED1—inherently immune to **switch bounce** (whereas edge-counting/toggling ISRs need a ~100 nF cap or ~20 ms non-blocking software debounce; never `_delay_ms()` in an ISR).
- **Keep ISRs short + `volatile` + atomic 16-bit reads (beyond slides):** mark every shared variable `volatile` so `-Os` never caches it in a CPU register; wrap shared 16-bit reads in `ATOMIC_BLOCK(ATOMIC_RESTORESTATE)` (`<util/atomic.h>`) so an ISR cannot tear `0x01FF` $\to$ `0x0200` into `0x02FF` between the two 8-bit byte reads:

```c
volatile uint8_t  flag  = 0;        /* single byte: atomic read/write on 8-bit AVR */
volatile uint16_t count = 0;        /* two bytes: must guard reads in main */

ISR(INT0_vect) { flag = 1; count++; }

/* inside main(): */
uint16_t copy;
ATOMIC_BLOCK(ATOMIC_RESTORESTATE) { copy = count; }  /* saves SREG, cli(), copies, restores SREG */
```

> [!warning] Watch out (slide 14)
> - **Safe init order:** set `EICRA` $\to$ clear stale flag (`EIFR = (1 << INTF0);`) $\to$ enable `EIMSK` $\to$ `sei()` (forgetting `sei()` is the #1 bug).
> - **Shared-port RMW race (beyond slides):** main's `LED_PORT ^= (1 << LED0);` compiles to 3 instructions (`in`/`eor`/`out`); if the ISR modifies `LED1` on the same port between `in` and `out`, main overwrites it.

> [!question]- Check (slide 14): In `initInterrupt0()`, if a student writes `EICRA |= (1 << ISC01);` instead of `ISC00`, what does LED1 do after the first press and release? What happens if `EICRA` is left at `0`?
> `ISC01` alone (`10`, falling edge) runs the ISR only on press, turning LED1 on; release never triggers the ISR, so **LED1 stays on forever**. `EICRA = 0` (low level) re-enters the ISR continuously while held (stalling LED0's blink) and still never clears LED1 on release.

## 8. Pin-change interrupts (slides 15–17)

### Slide 15 · PCINT overview vs. INT0/INT1
![[cmpe453_lecture_8_lecture8_p015.jpg]]

- `PCINT` covers almost every I/O pin (`PCINT0..23` except `PCINT15`), triggers on **any change only**, and shares **one ISR vector per port** (`PCINT0_vect`, `PCINT1_vect`, `PCINT2_vect`, vectors 4–6).
- **Finding the pin and edge in a shared PCINT ISR (beyond slides):** save the previous port byte and XOR against the new reading (`1` = pin changed), then inspect the live bit for edge direction:

```c
volatile uint8_t oldD = 0xFF;                /* pull-ups enabled */
ISR(PCINT2_vect) {
  uint8_t nowD = PIND, changed = nowD ^ oldD;
  oldD = nowD;
  if ((changed & (1 << PD5)) && !(nowD & (1 << PD5))) { /* PD5 falling edge */ }
}
```

> [!warning] Slide error (slide 15)
> The slide says "all 8x3=24 I/O pins." ATmega328P has **23** PCINT pins (`PC7`/`PCINT15` does not exist), and only **20** are usable on Uno (`PB6..7` crystal, `PC6` RESET).

> [!question]- Check (slide 15): A sensor on Uno `A0` outputs a high pulse, and `INT0`/`INT1` are busy. How do you trigger an action only on the **rising edge** using `PCINT`?
> `A0` = `PC0` = `PCINT8` (bank 1, `PCINT1_vect`). Because PCINT fires on both edges, check the live level inside `ISR(PCINT1_vect)`: `if (PINC & (1 << PC0)) { /* rising edge */ }`.

### Slide 16 · The three PCINT banks and numbering rule
![[cmpe453_lecture_8_lecture8_p016.jpg]]

- Numbering rule: `PBk` = `PCINTk`, `PCk` = `PCINT(8+k)`, `PDk` = `PCINT(16+k)`.

| Bank | Port | Pin numbers | Mask | `PCICR` bit | `PCIFR` bit | ISR vector | Uno pins |
|---|---|---|---|---|---|---|---|
| 0 | B | `PCINT0..7` (`PB0..7`) | `PCMSK0` | `PCIE0` (b0) | `PCIF0` | `PCINT0_vect` | D8–D13 (`PB6..7` XTAL) |
| 1 | C | `PCINT8..14` (`PC0..6`) | `PCMSK1` | `PCIE1` (b1) | `PCIF1` | `PCINT1_vect` | A0–A5 (`PC6` RESET) |
| 2 | D | `PCINT16..23` (`PD0..7`) | `PCMSK2` | `PCIE2` (b2) | `PCIF2` | `PCINT2_vect` | D0–D7 |

> [!warning] Slide error (slide 16)
> The slide text writes "PC0-PC7 (Bank 1)"; the table below it is correct: **`PC0..PC6`** (7 pins).

> [!question]- Check (slide 16): Buttons sit on `D9`, `A3`, and `D6`. Give each pin's AVR name, `PCINT` number, ISR vector, and the hex values of `PCMSK0`, `PCMSK1`, `PCMSK2`, and `PCICR`.
> - **`D9`** = `PB1` $\to$ `PCINT1` (bank 0, `PCINT0_vect`): `PCMSK0 = (1 << 1) = 0b0000_0010` = **`0x02`**.
> - **`A3`** = `PC3` $\to$ `PCINT(8+3) = PCINT11` (bank 1, `PCINT1_vect`): `PCMSK1 = (1 << 3) = 0b0000_1000` = **`0x08`**.
> - **`D6`** = `PD6` $\to$ `PCINT(16+6) = PCINT22` (bank 2, `PCINT2_vect`): `PCMSK2 = (1 << 6) = 0b0100_0000` = **`0x40`**.
> - **`PCICR`:** all three banks (`PCIE2` b2, `PCIE1` b1, `PCIE0` b0) enabled $\implies$ `0b0000_0111` = **`0x07`**.

### Slide 17 · Three-layer enable architecture
![[cmpe453_lecture_8_lecture8_p017.jpg]]

- Three switches in series (logical AND): **Layer 1** pin bit in `PCMSKn` $\land$ **Layer 2** bank bit `PCIEn` in `PCICR` $\land$ **Layer 3** global `I` via `sei()`.
- **`PCIFR` (beyond slides):** holds `PCIF2..0` (bits 2..0); auto-cleared on ISR entry, or manually cleared by writing `1` (`PCIFR = (1 << PCIFn);`).

> [!question]- Check (slide 17): Code sets `PCMSK0 |= (1 << PCINT4);` and calls `sei();`, yet `PB4` changes never invoke `ISR(PCINT0_vect)`. Which layer is missing, and what C line fixes it?
> **Layer 2** (bank enable in `PCICR`) is missing. Fix: **`PCICR |= (1 << PCIE0);`** (`0x01`).

## 9. Example 1: enable `PCINT10` on `PC2` (slides 18–20)

### Slide 18 · Layer 1: `PCMSK0/1/2` pin masks
![[cmpe453_lecture_8_lecture8_p018.jpg]]

- Mask bit position always equals the pin's bit inside its port, so `(1 << PCINT10)` and `(1 << PC2)` both equal `1 << 2` = `0x04` in `PCMSK1` (bit 7 of `PCMSK1` is unused because `PC7` does not exist).

> [!question]- Check (slide 18): Write one C line and the resulting hex value of `PCMSK1` to enable pin-change interrupts on Uno pins `A0` and `A4`.
> - `A0` = `PC0` $\to$ `PCINT8` (bit 0 = `0b0000_0001` = `0x01`); `A4` = `PC4` $\to$ `PCINT12` (bit 4 = `0b0001_0000` = `0x10`).
> - C line: `PCMSK1 |= (1 << PCINT12) | (1 << PCINT8);` $\implies$ `0b0001_0000 | 0b0000_0001 = 0b0001_0001` = **`0x11`**.

### Slide 19 · Layer 2: `PCICR` bank enable
![[cmpe453_lecture_8_lecture8_p019.jpg]]

- `PCICR` (`0x68`) gates each port bank: bit `2` = `PCIE2` (Port D), bit `1` = `PCIE1` (Port C), bit `0` = `PCIE0` (Port B); bits `7..3` are reserved `0`.
- `PCINT10` (`PC2`, Uno `A2`) belongs to Port C (bank 1), so enable bank 1 with `PCICR |= (1 << PCIE1);` (`0x02`).
- Use `|=` (never `=`) to preserve other enabled banks, and clear any stale `PCIF1` flag in `PCIFR` beforehand.

### Slide 20 · Layer 3: global enable (`sei()`)
![[cmpe453_lecture_8_lecture8_p020.jpg]]

- Layer 3 closes the final switch by setting bit `7` (`I`) of `SREG` (`0x3F`/`0x5F`, reset value `0`), globally enabling every locally unmasked interrupt source at once.
- Call **`sei();`** (single-cycle `SEI` instruction from `<avr/interrupt.h>`) **last**, after `PCMSK1` and `PCICR` are configured, so no half-configured interrupt fires mid-initialization.
- With all three gates (`PCINT10` $\land$ `PCIE1` $\land$ `SREG.I`) active, any rising or falling edge on `PC2` vectors to `ISR(PCINT1_vect)`.

> [!warning] Slide error (slide 20)
> `SREG |= (1 << I);` **does not compile** in `avr-gcc` (`'I' undeclared`). The macro name is `SREG_I` (7), so use **`sei();`** (preferred, 1 instruction) or `SREG |= (1 << SREG_I);`.

> [!question]- Check (slides 19–20): Find both bugs in `PCMSK1 |= (1 << PCINT10); PCICR |= (1 << PCIE2); SREG |= (1 << I);` (intended for `PC2`) and give the corrected `PCMSK1` and `PCICR` hex values.
> - **Bug 1:** `PCIE2` (bit 2) enables Port D (bank 2); `PC2` belongs to Port C (bank 1), so it requires **`PCIE1`** (bit 1).
> - **Bug 2:** `I` is undeclared in `avr-gcc`; replace `SREG |= (1 << I);` with **`sei();`**.
> - **Corrected values:** `PCMSK1 = (1 << 2) = 0b0000_0100` = **`0x04`**, `PCICR = (1 << 1) = 0b0000_0010` = **`0x02`**.

## 10. Example 2: enable `PCINT21` on `PD5` (slides 21–23)

### Slide 21 · Layer 1 for `PCINT21` (`PD5`, bank 2)
![[cmpe453_lecture_8_lecture8_p021.jpg]]

- `PD5` (Uno `D5`, DIP pin 11) resides in Port D (bank 2), where pin-change numbers follow `PCINT(16 + k)` $\implies$ `PCINT(16 + 5) = PCINT21` in `PCMSK2` (`0x6D`).
- Enable Layer 1 with `PCMSK2 |= (1 << PCINT21);` or `PCMSK2 |= (1 << PD5);`—both `<avr/io.h>` macros expand to bit position `5` (`1 << 5 = 0b0010_0000 = 0x20`).
- Using `|=` preserves any other Port D pins (`PCINT16..23`) already enabled in `PCMSK2`.

> [!question]- Check (slide 21): Why does `(1 << PCINT21)` equal `(1 << PD5)` in `PCMSK2`, and what is the hex value of `PCMSK2` if only `PD5` is enabled?
> Both macros equal bit index **5** (pin 5 inside Port D), so `1 << 5 = 0b0010_0000` = **`0x20`**.

### Slide 22 · Layer 2 for bank 2 (`PCIE2`)
![[cmpe453_lecture_8_lecture8_p022.jpg]]

- Because `PCINT21` (`PD5`) sits in Port D (bank 2), Layer 2 enables bit `2` (`PCIE2`) of `PCICR` (`0x68`) via `PCICR |= (1 << PCIE2);` (`0b0000_0100 = 0x04`).
- Clear any stale Port D flag before enabling (`PCIFR = (1 << PCIF2);`, write-1-to-clear) so an earlier floating or power-up transition does not immediately trigger `ISR(PCINT2_vect)`.
- Enabling `PCIE2` activates the Port D bank gate, while `PCMSK2` still restricts interrupts strictly to masked pins.

> [!warning] Slide error (slide 22)
> The prompt still reads "enable `PCINT10`" (copy-paste from Example 1); this is **`PCINT21`** (the code `PCIE2` for bank 2 is right).

### Slide 23 · Layer 3 and multi-pin port-D dispatch
![[cmpe453_lecture_8_lecture8_p023.jpg]]

- With `sei();`, any change on `PD5` runs `ISR(PCINT2_vect)`. Full safe setup order for an active-low button on `PD5`: `PORTD |= (1 << PD5);` (pull-up) $\to$ `PCMSK2 |= (1 << PCINT21);` $\to$ `PCIFR = (1 << PCIF2);` (clear stale flag) $\to$ `PCICR |= (1 << PCIE2);` $\to$ `sei();`.
- Inside `ISR(PCINT2_vect)`, keep work minimal (e.g., check `bit_is_clear(PIND, PD5)` and set a `volatile uint8_t pressed = 1;` flag for main to toggle the LED).

> [!warning] Slide error (slide 23)
> Repeats both earlier errors: prompt says `PCINT10` (means `PCINT21`) and code shows `SREG |= (1 << I);` (use `sei();`).

> [!question]- Check (slides 21–23): You add a second pull-up button on `PD7` (`D7`) alongside `PD5`. (a) Give the new hex values of `PCMSK2` and `PCICR`. (b) How many ISRs do you write, and how does the ISR tell `PD7` pressed apart from `PD5`?
> - **(a) Register values:** `PD7` = `PCINT23` (b7 = `0x80`) and `PD5` = `PCINT21` (b5 = `0x20`) $\implies$ `PCMSK2 = (1 << 7) | (1 << 5) = 0b1010_0000` = **`0xA0`**; both share Port D (bank 2), so `PCICR` stays `(1 << PCIE2) = 0b0000_0100` = **`0x04`**.
> - **(b) Shared ISR dispatch:** Write **one** ISR (`ISR(PCINT2_vect)`). Compute `changed = PIND ^ oldD`; if `(changed & (1 << PD7))` (`0x80`) is set and `(PIND & (1 << PD7)) == 0`, `PD7` just had a falling edge (pressed).

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Vector address | Flash word address of vector $n$: $2(n-1)$ (lower $n$ = higher priority) |
| CPU sequence | Finish instruction $\to$ push next `PC` (`SP -= 2`) $\to$ `I = 0` $\to$ vector $\to$ ISR $\to$ `RETI` (`PC` popped, `I = 1`) |
| Firing condition | `flag` $\land$ `local enable` $\land$ `SREG.I` (1 instruction of main runs between back-to-back ISRs) |
| `SREG` bit 7 (`I`) | Global enable (`sei()` / `cli()`); `0` after reset |
| `INT0`, `INT1` | `PD2` (D2) $\to$ `INT0_vect`; `PD3` (D3) $\to$ `INT1_vect` |
| `EICRA` | `ISC11:10` (`INT1`), `ISC01:00` (`INT0`): `00` low, `01` change, `10` falling, `11` rising |
| `EIMSK` / `EIFR` | `INT1`/`INT0` (b1/b0); `INTF1`/`INTF0` cleared on ISR entry or write-`1` (`=`) |
| PCINT banks | Port B `PCINT0..7` (`PCMSK0`/`PCIE0`), Port C `PCINT8..14` (`PCMSK1`/`PCIE1`), Port D `PCINT16..23` (`PCMSK2`/`PCIE2`) |
| `PCIFR` | `PCIF2..0` (b2..b0), cleared on ISR entry or write-`1` (`=`) |
| `PCINTn_vect` | `PCINT0_vect`, `PCINT1_vect`, `PCINT2_vect` (any change only, shared per port) |
| `volatile` | Mandatory on every variable shared between ISR and main |
| Atomic access | Guard shared $>8$-bit accesses with `ATOMIC_BLOCK(ATOMIC_RESTORESTATE)` |
| Bounce | Mechanical edges over 1–20 ms; fix via ~100 nF cap or non-blocking software debounce |

## Check yourself
> [!question]- 1. Write the complete setup (with hex register values) so a rising edge on Uno `D3` triggers `ISR(INT1_vect)`.
> - Pin mapping: Uno `D3` = `PD3` = **`INT1`**.
> - `EICRA` (`ISC11:10` at b3:2 = `11` for rising edge, `ISC01:00` = `00`): `EICRA = (1 << ISC11) | (1 << ISC10);` $\to$ `0b0000_1100` = **`0x0C`**.
> - Clear stale flag (`INTF1` at b1): `EIFR = (1 << INTF1);` $\to$ `0b0000_0010` = **`0x02`**.
> - Local & global enable (`INT1` at b1): `EIMSK = (1 << INT1);` $\to$ `0b0000_0010` = **`0x02`**, followed by **`sei();`**.

> [!question]- 2. Main loops `while (!done) {}` while an ISR sets `done = 1;`, but with `-Os` optimization main hangs forever. Why, and what is the one-word fix?
> The compiler sees nothing in main modifying `done`, caches `0` in a register, and never re-reads SRAM. Fix: declare **`volatile`** `uint8_t done = 0;`.

> [!question]- 3. `volatile uint16_t ticks` increments in a timer ISR. Show numerically how an unprotected read in main around `0x02FF` $\to$ `0x0300` returns a corrupted value, and write the fix.
> Main reads low byte `0xFF` $\to$ ISR increments `0x02FF` to `0x0300` $\to$ main reads high byte `0x03` $\to$ main gets **`0x03FF` (1023)**, which never occurred. Fix: `ATOMIC_BLOCK(ATOMIC_RESTORESTATE) { copy = ticks; }`.

> [!question]- 4. A falling-edge `INT0` ISR increments `count++`, but 10 button presses produce `count = 34`. Give the cause, two valid fixes, and why `_delay_ms(20)` in the ISR is wrong.
> **Switch bounce** creates multiple falling edges per press. Fixes: ~100 nF hardware RC capacitor or ~20 ms non-blocking timestamp debounce in main. `_delay_ms(20)` inside an ISR keeps `I = 0` for 20 ms, blocking and dropping other interrupts.

> [!question]- 5. Decode `EIMSK = 0x03`, `EICRA = 0x0A`, `PCICR = 0x01`, `PCMSK0 = 0x01` (`I = 1`). If `PD2` falls, `PD3` falls, and `PB0` changes simultaneously, give the ISR execution order.
> - `EIMSK = 0x03` (`0b0000_0011`): `INT1` (b1) and `INT0` (b0) both enabled.
> - `EICRA = 0x0A` (`0b0000_1010`): `ISC11:10 (b3:2) = 10` (`INT1` falling edge) and `ISC01:00 (b1:0) = 10` (`INT0` falling edge).
> - `PCICR = 0x01` (`PCIE0` b0 = Port B bank) and `PCMSK0 = 0x01` (`PCINT0` b0 = `PB0`/D8 enabled for any change).
> - **Execution order (lowest vector number first):** **`INT0_vect` (vec 2) $\to$ `INT1_vect` (vec 3) $\to$ `PCINT0_vect` (vec 4)**, with 1 main instruction between consecutive ISRs.

> [!question]- 6. What happens at runtime when `ADIE` and `sei()` are enabled, but the code either omits `ISR(ADC_vect)` or misspells it as `ISR(ADC_Vect)`?
> In both cases vector `0x002A` retains `__bad_interrupt` (misspelling gives only a compiler warning), which jumps to `0x0000` and **restarts the MCU** on the first completed conversion.

## Links
- Course index: [[README|CMPE453 Home]]
- Previous: [[CMPE453 L07 - ADC]]
- Pull-ups and buttons: [[CMPE453 L04 - Digital input and pull-ups]]
- The USART registers `UCSR0A`, `UCSR0B`: [[CMPE453 L05.2 - Programming the USART]]
- Original slides (PDF): [Lecture8.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_8/Lecture8.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_8/Lecture8.pdf`
- Quiz: [[CMPE453 L08 - Interrupt handling - quiz]]

Slides not embedded: 1 (title).
