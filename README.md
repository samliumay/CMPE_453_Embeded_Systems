# CMPE 453 Embedded Systems

My lecture notes for CMPE 453 Embedded Systems (TED University, MS, Fall 2026-27), written as an [Obsidian](https://obsidian.md) vault.

## How the notes work

Each lecture has its own folder `lessons/lecture_NN/` with the lesson note and its quiz. The lesson note follows the lecture slide by slide:

- the slide image, then my notes on it, with examples and warnings (also about errors on the slides);
- a folded **check question** for the slide, with the full answer inside (click to open);
- text marked "(beyond the slides)" is extra explanation that is not on the slides;
- "Key formulas and terms" and a "Check yourself" set at the end.

The quiz note next to it (`... - quiz`) has one open-ended or fill-in-the-blank exam question per check question (matching Prof. Hakkı Gökhan İlk's official CMPE 453 final exam format), with a folded step-by-step derivation directly underneath.

Open the folder as a vault in Obsidian to see the slide images and the folded answers. GitHub shows the text, but not the embedded images.

## Lessons

| Lecture | Topic | Check questions | Exam quiz |
|---|---|---|---|
| L00 | [Course intro and lab kit](<lessons/lecture_00/CMPE453 L00 - Course intro and lab kit.md>) | 31 | [quiz](<lessons/lecture_00/CMPE453 L00 - Course intro and lab kit - quiz.md>) |
| L02.1 | [AVR toolchain](<lessons/lecture_02/CMPE453 L02.1 - AVR toolchain.md>) | 19 | [quiz](<lessons/lecture_02/CMPE453 L02.1 - AVR toolchain - quiz.md>) |
| L02.2 | [C data types](<lessons/lecture_02/CMPE453 L02.2 - C data types.md>) | 10 | [quiz](<lessons/lecture_02/CMPE453 L02.2 - C data types - quiz.md>) |
| L03.1 | [IO port programming](<lessons/lecture_03/CMPE453 L03.1 - IO port programming.md>) | 12 | [quiz](<lessons/lecture_03/CMPE453 L03.1 - IO port programming - quiz.md>) |
| L03.2 | [Bitwise operations](<lessons/lecture_03/CMPE453 L03.2 - Bitwise operations.md>) | 16 | [quiz](<lessons/lecture_03/CMPE453 L03.2 - Bitwise operations - quiz.md>) |
| L04 | [Digital input and pull-ups](<lessons/lecture_04/CMPE453 L04 - Digital input and pull-ups.md>) | 14 | [quiz](<lessons/lecture_04/CMPE453 L04 - Digital input and pull-ups - quiz.md>) |
| L05.1 | [UART frame](<lessons/lecture_05/CMPE453 L05.1 - UART frame.md>) | 16 | [quiz](<lessons/lecture_05/CMPE453 L05.1 - UART frame - quiz.md>) |
| L05.2 | [Programming the USART](<lessons/lecture_05/CMPE453 L05.2 - Programming the USART.md>) | 20 | [quiz](<lessons/lecture_05/CMPE453 L05.2 - Programming the USART - quiz.md>) |
| L06.1 | [SPI](<lessons/lecture_06/CMPE453 L06.1 - SPI.md>) | 19 | [quiz](<lessons/lecture_06/CMPE453 L06.1 - SPI - quiz.md>) |
| L06.2 | [I2C and LM75](<lessons/lecture_06/CMPE453 L06.2 - I2C and LM75.md>) | 13 | [quiz](<lessons/lecture_06/CMPE453 L06.2 - I2C and LM75 - quiz.md>) |
| L07 | [ADC](<lessons/lecture_07/CMPE453 L07 - ADC.md>) | 36 | [quiz](<lessons/lecture_07/CMPE453 L07 - ADC - quiz.md>) |
| L08 | [Interrupt handling](<lessons/lecture_08/CMPE453 L08 - Interrupt handling.md>) | 20 | [quiz](<lessons/lecture_08/CMPE453 L08 - Interrupt handling - quiz.md>) |
| L09 | [Timers and counters](<lessons/lecture_09/CMPE453 L09 - Timers and counters.md>) | 22 | [quiz](<lessons/lecture_09/CMPE453 L09 - Timers and counters - quiz.md>) |
| L10 | [Pulse width modulation](<lessons/lecture_10/CMPE453 L10 - Pulse width modulation.md>) | 19 | [quiz](<lessons/lecture_10/CMPE453 L10 - Pulse width modulation - quiz.md>) |
| L11 | [ARM Cortex and STM32F4](<lessons/lecture_11/CMPE453 L11 - ARM Cortex and STM32F4.md>) | 13 | [quiz](<lessons/lecture_11/CMPE453 L11 - ARM Cortex and STM32F4 - quiz.md>) |
| L12 | [ARM GPIO](<lessons/lecture_12/CMPE453 L12 - ARM GPIO.md>) | 12 | [quiz](<lessons/lecture_12/CMPE453 L12 - ARM GPIO - quiz.md>) |

16 lessons, 292 check questions, 352 slide images.

## Term Project & Paper

| Part | Note | Contents |
|---|---|---|
| 00 | [Term Project Overview and Hardware-Software Architecture](<term_project/00 - CMPE453 Term Project Overview and Hardware-Software Architecture.md>) | Dual-MCU ESP32 ↔ UART2 ↔ STM32F4 ↔ I2C3 OLED + Python BLE audit lab, exact pins/CRC/NVIC math, L03–L12 mapping, 8 check questions |
| 01 | [Paper Walkthrough (`ble_audit_kit_1.3`)](<term_project/01 - Paper Walkthrough (ble_audit_kit_1.3).md>) | All 6 paper pages + 10 cropped figures/tables (`Fig. 1–2`, `Table I–VIII`), plain-English section-by-section walkthrough, 7 check questions |
| 02 | [10-Minute Presentation Script, Demo Flow and Defense Q&A](<term_project/02 - 10-Minute Presentation Script, Demo Flow and Defense Q&A.md>) | 10-min timing script, 8-step battery demo checklist, 12 tough jury Q&As, 15 MCQs |

3 project notes, 42 questions/MCQs, 21 rendered & cropped paper/hardware/cheat-sheet visuals (`others/term_project/`).

## Folders

- `lessons/lecture_NN/`: the lesson note of a lecture and its open-ended / fill-in-the-blank exam quiz.
- `term_project/`: step-by-step BLE Security Audit Kit project & paper walkthrough notes.
- `others/slides/`: the slide images the lesson notes embed.
- `others/term_project/`: rendered paper pages, cropped figures/tables, wiring diagrams, and cheat sheet.
- `labs/`, `quizzes/` (for the real course quizzes), `other_resources/`: empty for now.

## Note

These are personal study notes and can contain mistakes. The slides belong to the course instructors and are included only as study material.
