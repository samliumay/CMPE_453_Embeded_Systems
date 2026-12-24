---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L08 - Interrupt handling
type: quiz
questions: 20
---

# CMPE453 L08 - Interrupt handling - quiz

Lesson note: [[CMPE453 L08 - Interrupt handling]]. One question per check question of the lesson. Official CMPE 453 final exam format (Prof. Hakkı Gökhan İlk): open-ended and fill-in-the-blank questions only (no multiple choice). Attempt each problem, then check the step-by-step solution directly underneath.

## 1. What an interrupt is (slide 2)

### Q1 (slide 2)

A polling main loop takes $350\text{ ms}$ per iteration and reads a button once per iteration. (a) What is the worst-case reaction delay? (b) Can a $120\text{ ms}$ button press be completely missed? (c) How does switching to a hardware interrupt solve both problems?

> [!success]- Answer
> - **(a) Worst-case polling delay:** **$350\text{ ms}$** (if the press occurs immediately after the loop's single pin check).
> - **(b) Missed press:** **Yes** — a $120\text{ ms}$ press ($< 350\text{ ms}$) that starts after one read and ends before the next read is never detected.
> - **(c) Hardware interrupt:** The edge immediately latches a hardware flag bit and vectors to the ISR within a few clock cycles ($< 1\ \mu\text{s}$ at $16\text{ MHz}$), so the press is never missed.

## 2. The ISR and the interrupt vector table (slide 3)

### Q2 (slide 3)

On the `ATmega328P`, vector 1 (`RESET`) sits at flash word address `0x0000` and each vector occupies 2 words. Given vector numbers `INT1 = 3`, `PCINT0 = 4`, `TIMER0 OVF = 17`, and `ADC = 22`: (a) compute the flash word address of the `ADC` vector in hex, and (b) give the execution order if `TIMER0 OVF`, `INT1`, and `PCINT0` all fire simultaneously while enabled.

> [!success]- Answer
> - **(a) `ADC` word address:** $\text{addr} = 2(n - 1) = 2(22 - 1) = 42 = 2 \times 16 + 10 =$ **`0x002A`**.
> - **(b) Priority order:** Lower vector number means higher hardware priority $\implies$ **`INT1` (3) $\to$ `PCINT0` (4) $\to$ `TIMER0 OVF` (17)**.

## 3. What the CPU does when an interrupt arrives (slides 4-5)

### Q3 (slide 4)

Before `PCINT1` (vector 5) fires, `SP = 0x08F0` and the next instruction of `main()` is at word address `0x0200`. Compute `PC` and `SP` (a) right after entering the vector table and (b) immediately after `RETI`, and explain why the CPU saves the *next* instruction address.

> [!success]- Answer
> - **(a) On vector entry:** Vector 5 word address $= 2(5 - 1) = 8 =$ **`0x0008`** (`PC = 0x0008`); pushing the 2-byte return `PC` onto the downward-growing SRAM stack gives **`SP = 0x08F0 - 2 = 0x08EE`**.
> - **(b) After `RETI`:** Hardware pops `0x0200` back into `PC`, increments `SP` back to **`0x08F0`**, and sets `SREG.I = 1`.
> - **Why next instruction:** The CPU finishes the current instruction before vectoring; saving its own address would execute it twice.

### Q4 (slide 5)

While `ISR(INT0_vect)` (vector 2) is executing, enabled `TIMER1_OVF` (vector 14) occurs first, followed by enabled `PCINT0` (vector 4). State whether they preempt `INT0`, and trace the exact execution sequence after `INT0`'s `RETI`.

> [!success]- Answer
> - **No nesting:** Entering `ISR(INT0_vect)` clears `SREG.I = 0`, so both events only latch their hardware flags and wait.
> - **Post-`RETI` trace (priority order, not arrival order):** `RETI` sets `I = 1` $\to$ **1 instruction of `main()`** $\to$ **`PCINT0`** (vector 4, higher priority) $\to$ `RETI` $\to$ **1 instruction of `main()`** $\to$ **`TIMER1_OVF`** (vector 14) $\to$ `main()` resumes.

## 4. Kinds of interrupts and the vector for one pin (slides 6-7)

### Q5 (slide 6)

![[cmpe453_lecture_8_lecture8_p006.jpg]]

For the `ATmega328P` USART0 transmit-complete interrupt, fill in the blanks: the local enable bit is `_____` (bit `___` of `_____`), the hardware flag bit is `_____` (bit `___` of `_____`), the C enable line before `sei()` is `_____`, and the avr-libc ISR header is `_____`.

> [!success]- Answer
> - **Enable bit & register:** **`TXCIE0`** (bit **6**, mask `0x40`) in **`UCSR0B`** $\to$ C line: `UCSR0B |= (1 << TXCIE0);`.
> - **Flag bit & register:** **`TXC0`** (bit **6**, mask `0x40`) in **`UCSR0A`** (set by hardware when the frame finishes shifting out; writing `1` clears it, it does not enable anything).
> - **ISR header:** **`ISR(USART_TX_vect)`** (not `USART_UDRE_vect`, which is data-register-empty).

### Q6 (slide 7)

![[cmpe453_lecture_8_lecture8_p007.jpg]]

A button moves from `PD7` to `PC3` (Uno `A3`, `PCINT11`). Give the new vector word address and exact `ISR(...)` header, and explain what happens at runtime if you enable `PC3` while leaving `ISR(PCINT2_vect)` in the code.

> [!success]- Answer
> - **New vector & header:** `PC3` is on Port C (**bank 1**, `PCINT1`, vector 5) $\implies$ word address $2(5 - 1) =$ **`0x0008`**, header **`ISR(PCINT1_vect)`** (vectors are per port bank, never `PCINT11_vect`).
> - **Runtime failure:** Leaving only `ISR(PCINT2_vect)` leaves `0x0008` pointing to `__bad_interrupt`, which jumps to `0x0000` and **restarts the MCU** on the first button edge.

## 5. Example with INT0: the task, the pins, the CPU (slides 8-10)

### Q7 (slide 8)

In the task where `LED0` blinks via `_delay_ms(200)` in `main()` and `LED1` tracks a button, describe the two user-visible defects if the button is polled once per main-loop iteration instead of using `INT0`.

> [!success]- Answer
> - **Lag:** Because `main()` spends nearly 100% of its time inside `_delay_ms(200)`, `LED1` can react up to **$200\text{ ms}$ late**.
> - **Missed presses:** Any short tap ($< 200\text{ ms}$) that starts and finishes during `_delay_ms(200)` is completely ignored.

### Q8 (slide 9)

![[cmpe453_lecture_8_lecture8_p009.jpg]]

Using the Arduino Uno interrupt pinout: (a) give the AVR port pin, `PCINT` number, and avr-libc ISR vector for a button on `A5`; (b) state whether `INT0` can be reassigned to `D7` via `EICRA` and justify your answer.

> [!success]- Answer
> - **(a) Uno `A5`:** **`PC5`** = **`PCINT13`** ($8 + 5$, Port C / bank 1) $\implies$ **`ISR(PCINT1_vect)`** (one shared vector per port, never `PCINT13_vect`).
> - **(b) Moving `INT0` to `D7`:** **No** — `INT0` is hardwired solely to **`PD2` (`D2`)** (`EICRA` only configures trigger sense, not pin routing). `D7` (`PD7`/`PCINT23`) must use **`ISR(PCINT2_vect)`**.

### Q9 (slide 10)

![[cmpe453_lecture_8_lecture8_p010.jpg]]

From the AVR CPU block diagram, name the exact hardware block that stores: (a) the interrupt vector table, (b) the saved return address while an ISR executes, (c) the global interrupt bit `I`, and (d) priority arbitration among pending interrupts.

> [!success]- Answer
> - **(a) Vector table:** **Flash Program Memory** (`0x0000`–`0x0033`); **(b) Saved return `PC`:** stack in **Data SRAM**.
> - **(c) Global `I` bit:** **Status and Control** (`SREG` bit 7); **(d) Priority arbitration:** **Interrupt Unit**.

## 6. The registers: SREG, EIMSK, EICRA (slides 11-13)

### Q10 (slide 11)

`INT0` is enabled for falling-edge triggering (`ISC01:00 = 10`). Software executes `cli();`, runs a $3\text{ ms}$ critical section, and then calls `sei();`. If the button is pressed and released **twice** during those $3\text{ ms}$, how many times does `ISR(INT0_vect)` execute after `sei();`? Explain step by step.

> [!success]- Answer
> - **During `cli()`:** The first falling edge sets hardware flag `INTF0 = 1` (it waits because `I = 0`); the second falling edge hits an already-set 1-bit flag, which cannot count to 2.
> - **After `sei();`:** The CPU executes 1 instruction and runs `ISR(INT0_vect)` **exactly once** — one press is served late (up to $3\text{ ms}$) and the second press is permanently lost.

### Q11 (slide 12)

Given `EIMSK = 0x02` (`INT0` = b0, `INT1` = b1), `I = 1`, and falling-edge mode on both pins, a falling edge arrives on `PD2` (`INT0`) followed by a falling edge on `PD3` (`INT1`). Later, code executes `EIMSK |= (1 << INT0);`. State: (a) which ISR runs initially, (b) the new hex value of `EIMSK`, (c) what happens to `INTF0` immediately after that line, and (d) the C line that prevents a spurious ISR call.

> [!success]- Answer
> - **(a) Initial response:** `EIMSK = 0x02` enables only `INT1`, so only **`ISR(INT1_vect)`** runs; however, the `PD2` edge still latches **`INTF0 = 1`** in `EIFR` (masking blocks the ISR, not the flag).
> - **(b)–(c) After `EIMSK |= (1 << INT0);`:** `EIMSK` becomes `0x02 | 0x01 =` **`0x03`**, and the stale `INTF0 = 1` triggers **`ISR(INT0_vect)` immediately**.
> - **(d) Prevention:** Clear the stale W1C flag beforehand with **`EIFR = (1 << INTF0);`**.

### Q12 (slide 13)

`EICRA` assigns `ISC11:10` (`INT1`) to bits `3:2` and `ISC01:00` (`INT0`) to bits `1:0` (`00` low level, `01` any change, `10` falling, `11` rising). (a) Compute `EICRA` in binary and hex for `INT0` rising edge and `INT1` any logical change. (b) Decode `EICRA = 0x09`.

> [!success]- Answer
> - **(a) Encode:** `INT1` any change $\to$ `ISC11:10 (b3:2) = 01`; `INT0` rising edge $\to$ `ISC01:00 (b1:0) = 11` $\implies$ `0b0000_0111` = **`0x07`**.
> - **(b) Decode `0x09` = `0b0000_1001`:** `ISC11:10 (b3:2) = 10` (**`INT1` falling edge**); `ISC01:00 (b1:0) = 01` (**`INT0` any logical change**).

## 7. The INT0 program (slide 14)

### Q13 (slide 14, trace)

In the slide 14 program (`EICRA |= (1 << ISC00);`, any change), the ISR turns `LED1` ON when `PD2` is LOW (pressed) and OFF when HIGH, while `main()` blinks `LED0` every $200\text{ ms}$. Trace what happens to both `LED0` and `LED1` when the button is pressed, held for $1\text{ s}$, and released.

> [!success]- Answer
> - **Press (`1 -> 0`):** Any-change trigger fires `ISR(INT0_vect)`, reads `PD2 == 0`, turns **`LED1` ON**, and returns via `RETI` (`I = 1`).
> - **Held for $1\text{ s}$:** Pin level stays constant, so no ISR fires and **`LED0` continues blinking normally** every $200\text{ ms}$.
> - **Release (`0 -> 1`):** Rising edge fires the ISR again, reads `PD2 == 1`, and turns **`LED1` OFF** (`LED1` is ON strictly while held).

### Q14 (slide 14, change)

In the same `INT0` program, describe what happens to `LED0` and `LED1` during a press-hold-release cycle under two separate bugs: (1) writing `EICRA |= (1 << ISC01);` (falling edge `10`) instead of `ISC00`, and (2) leaving `EICRA = 0x00` (low level `00`).

> [!success]- Answer
> - **(1) `ISC01` (`10`, falling edge):** ISR runs only on press (turning `LED1` ON); release produces a rising edge that triggers no ISR, so **`LED1` stays ON forever** while `LED0` keeps blinking.
> - **(2) `EICRA = 0x00` (`00`, low level):** While held LOW, the ISR re-enters continuously with only 1 instruction of `main()` between runs (**`LED0` almost stops blinking**), and releasing still fires no edge so **`LED1` remains ON**.

## 8. Pin-change interrupts (slides 15-17)

### Q15 (slide 15)

A sensor on `A0` (`PC0` = `PCINT8`, bank 1) produces active-high pulses, and `INT0`/`INT1` are already taken. Since pin-change interrupts trigger on *both* edges, explain how to run an action **only on the rising edge** using `PCINT` and write the key `if` check inside the ISR.

> [!success]- Answer
> - **Configuration:** Enable `PCINT8` in `PCMSK1`, enable `PCIE1` in `PCICR`, call `sei()`, and implement **`ISR(PCINT1_vect)`**.
> - **Software rising-edge filter:** Immediately sample the live pin state inside the ISR and execute only when HIGH (rising edge): `if (PINC & (1 << PC0)) { /* rising edge action */ }` (falling edges read `0` and return immediately).

### Q16 (slide 16)

Pull-up buttons are connected to Uno `A3`, `D6`, and `D9`. Derive the AVR pin name, `PCINT` number, and exact hex values of `PCMSK0`, `PCMSK1`, `PCMSK2`, and `PCICR` to enable all three buttons.

> [!success]- Answer
> - **`D9`** = `PB1` (`PCINT1`, bank 0): `PCMSK0 = (1 << 1) = 0b0000_0010` = **`0x02`**.
> - **`A3`** = `PC3` (`PCINT11`, bank 1): `PCMSK1 = (1 << 3) = 0b0000_1000` = **`0x08`**.
> - **`D6`** = `PD6` (`PCINT22`, bank 2): `PCMSK2 = (1 << 6) = 0b0100_0000` = **`0x40`**.
> - **`PCICR`:** All three banks (`PCIE2`, `PCIE1`, `PCIE0` at bits `2:0`) enabled $\implies$ `0b0000_0111` = **`0x07`**.

### Q17 (slide 17)

Firmware executes `PCMSK0 |= (1 << PCINT4);` and `sei();`, yet transitions on `PB4` never invoke `ISR(PCINT0_vect)`. Identify which of the 3 enable layers is missing, write the missing C line (with its hex mask), and state whether the ISR would still run if `sei();` were later omitted.

> [!success]- Answer
> - **Missing layer & fix:** **Layer 2** (Port B bank enable in `PCICR`) is missing $\to$ add **`PCICR |= (1 << PCIE0);`** (`0x01`).
> - **Effect of omitting `sei();`:** All three layers act as a logical AND (`PCINT4` $\land$ `PCIE0` $\land$ `SREG.I`); without `sei();`, `I = 0` blocks every interrupt and the ISR **will not run**.

## 9. Example 1: enable PCINT10 on PC2 (slides 18-20)

### Q18 (slide 18)

![[cmpe453_lecture_8_lecture8_p018.jpg]]

Write the single C statement and compute the exact 8-bit hex value of `PCMSK1` to enable pin-change interrupts on Uno `A0` (`PC0`/`PCINT8`) and `A4` (`PC4`/`PCINT12`) only.

> [!success]- Answer
> - **Bit positions within Port C:** `A0` = `PC0` $\to$ bit `0` (`1 << 0 = 0x01`); `A4` = `PC4` $\to$ bit `4` (`1 << 4 = 0x10`).
> - **C line & hex value:** `PCMSK1 |= (1 << PCINT12) | (1 << PCINT8);` $\implies$ `0b0001_0000 | 0b0000_0001 = 0b0001_0001` = **`0x11`**.

### Q19 (slides 19-20)

A student tries to enable pin-change interrupts on `PC2` (`PCINT10`, Port C) with:

```c
PCMSK1 |= (1 << PCINT10);
PCICR  |= (1 << PCIE2);
SREG   |= (1 << I);
```

Identify **both** bugs in this code, write the corrected lines, and compute the resulting hex values of `PCMSK1` and `PCICR` (starting from `0x00`).

> [!success]- Answer
> - **Bug 1 (wrong bank):** `PCIE2` enables Port D (bank 2); `PC2` belongs to Port C (bank 1), so line 2 must be **`PCICR |= (1 << PCIE1);`**.
> - **Bug 2 (compile error from slide 20):** `I` is undeclared in avr-libc; replace line 3 with **`sei();`**.
> - **Corrected register values:** `PCMSK1 = (1 << 2) = 0b0000_0100` = **`0x04`**; `PCICR = (1 << 1) = 0b0000_0010` = **`0x02`**.

## 10. Example 2: enable PCINT21 on PD5 (slides 21-23)

### Q20 (slides 21-23)

Example 2 already enables `PD5` (`PCINT21`: `PCMSK2 = 0x20`, `PCICR = 0x04`). You add a second button on `PD7` (`PCINT23`) while keeping `PD5` active. (a) Compute the new hex values of `PCMSK2` and `PCICR`. (b) State how many ISRs are needed and how the ISR identifies which pin changed.

> [!success]- Answer
> - **(a) Register values:** `PD7` = bit `7` (`0x80`) and `PD5` = bit `5` (`0x20`) $\implies$ `PCMSK2 |= (1 << PCINT23);` gives `0b1010_0000` = **`0xA0`** (never plain `=`, which would erase `PD5`); both share Port D, so `PCICR` stays **`0x04`** (`PCIE2`).
> - **(b) Shared ISR dispatch:** Write **one** ISR — **`ISR(PCINT2_vect)`** (never `PCINT23_vect`). Compute `changed = PIND ^ oldD; oldD = PIND;`; bit 7 set in `changed` with `(PIND & (1 << PD7)) == 0` identifies a falling press on `PD7`.
