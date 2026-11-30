# OS, Concurrency, RTOS & Embedded Hardware/Protocols Crash Course
**Target:** MathWorks EDG (Dual/Masters/PhD) — Embedded Systems  
**Study Time:** ~4–5 Hours (Day 1 Evening + Day 2 Morning)

---

## PART 1: Operating Systems & Concurrency (GATE CSE -> Embedded Pivot)

### 1.1 Process vs Thread & Context Switch
| Feature | Process | Thread |
| :--- | :--- | :--- |
| **Address Space** | Isolated virtual address space | Shares `.text`, `.data`, `.bss`, Heap, open FDs |
| **Private per Unit** | Everything (unless shared memory IPC) | **Stack, CPU Registers, Program Counter (PC), TLS** |
| **Context Switch Cost** | **Heavy** (Page table switch + TLB flush + cache cold misses) | **Light** (Save/restore registers + SP/PC; same page table) |
| **Crash Isolation** | High (one process segfault doesn't kill others) | Low (one thread corrupting stack/ptr crashes entire process) |

### 1.2 Mutex vs Binary Semaphore vs Counting Semaphore vs Spinlock
> **Guaranteed Question:** *"Isn't a Binary Semaphore the exact same thing as a Mutex?"*  
> **Answer:** **NO!** Never confuse them!

| Primitive | Ownership? | Can an ISR Release It? | Priority Inheritance? | Primary Use Case |
| :--- | :---: | :---: | :---: | :--- |
| **Mutex** | **YES** (Only locking thread may unlock!) | **NO!** (ISRs have no thread identity & cannot block) | **YES** (Solves Priority Inversion!) | **Mutual Exclusion** protecting shared data/peripheral |
| **Binary Semaphore** | **NO** (Any task/ISR can `post`/`give`) | **YES!** (`xSemaphoreGiveFromISR`) | **NO** | **Signaling / Synchronization** (ISR wakes worker task!) |
| **Counting Semaphore** | **NO** | **YES** | **NO** | Resource pools (e.g., $N$ DMA buffers) or counting bursts of events |
| **Spinlock** | Yes (core-level) | Used in SMP kernel/ISR | N/A (interrupts disabled locally) | Tiny critical sections on **multicore** CPUs where sleep/wakeup cost > wait time *(Useless/deadlocks on single-core preemptive OS unless IRQs disabled!)* |

### 1.3 Reentrant vs Thread-Safe Functions (Subtle & Frequently Tested!)
- **Thread-Safe:** Safe to call concurrently from multiple threads (e.g., uses a `mutex` around a static buffer).
- **Reentrant:** Can be **interrupted mid-execution** on a single CPU (e.g., by an ISR or signal handler), invoked **again** before the first call finishes, and still complete both calls without corruption.
- **Shocking Example — Thread-Safe yet NOT Reentrant:**
  ```c
  int counter = 0;
  mutex_t mtx;
  int increment_ts(void) {
      mutex_lock(&mtx);   // If an ISR fires right AFTER lock and calls increment_ts(),
      counter++;          // the ISR tries to lock `mtx` held by the interrupted thread -> DEADLOCK!
      int val = counter;
      mutex_unlock(&mtx);
      return val;
  }
  ```
- **Rules for a Purely Reentrant Function:**
  1. Uses **only local stack variables / parameters** (no non-const `static` or global variables).
  2. Does **not** call `malloc`/`free` or any non-reentrant library function (like `strtok` -> use `strtok_r`!).
  3. Does **not** acquire blocking locks.

### 1.4 Deadlocks (4 Coffman Conditions & Practical Fixes)
All 4 must hold simultaneously:
1. **Mutual Exclusion**
2. **Hold and Wait**
3. **No Preemption**
4. **Circular Wait** -> **Easiest to break in production firmware:** Enforce a **strict global lock acquisition order** (always lock `Mutex_A` before `Mutex_B` everywhere) + use bounded timeouts (`try_lock` / `xSemaphoreTake(..., timeout_ticks)`).

---

## PART 2: Real-Time Operating Systems (RTOS) & Interrupts

### 2.1 Hard Real-Time vs Soft Real-Time
- **Misconception:** *"Real-time means super fast throughput."* -> **WRONG!**
- **Correct Definition:** Real-time means **determinism** — a guaranteed **bounded worst-case response time (WCET)**.
  - **Hard Real-Time:** Missing a single deadline is a **catastrophic system failure** (airbag deployment, ABS braking, pacemaker, flight control, your CARLA emergency brake!).
  - **Soft Real-Time:** Occasional deadline miss degrades quality but isn't fatal (video streaming frame drop, UI refresh).

### 2.2 Priority Inversion & Mars Pathfinder (1997) — MUST KNOW!
```text
Tasks:  High (H, prio 3)   Medium (M, prio 2)   Low (L, prio 1)

1. L runs and locks shared Mutex `M_bus`.
2. H wakes up (needs `M_bus`) -> preempts L -> tries to lock `M_bus` -> H BLOCKS!
3. L resumes inside critical section...
4. Suddenly M wakes up (does NOT even need `M_bus`!) -> since prio(M) > prio(L),
   M PREEMPTS L and runs for a long time!
5. RESULT: High-priority task H is effectively blocked by unrelated Medium-priority task M!
   (Priority is INVERTED! On Mars Pathfinder, a watchdog timed out and rebooted the rover!)
```
- **Fix 1 — Priority Inheritance Protocol:** The moment `H` blocks on `M_bus` held by `L`, the RTOS temporarily **boosts `L`'s priority to `prio(H)`** so `M` cannot preempt `L`. Once `L` unlocks `M_bus`, `L` drops back to its original priority!
- **Fix 2 — Priority Ceiling Protocol:** Every mutex is assigned a ceiling equal to the highest priority of any task that may lock it; locking task immediately runs at that ceiling (also prevents deadlock!).

### 2.3 RTOS Scheduling Algorithms
1. **Fixed-Priority Preemptive Scheduling (FreeRTOS default):** Highest-priority ready task always runs; equal-priority tasks round-robin on SysTick.
2. **Rate Monotonic Scheduling (RMS — Static Priority):**
   - Shorter task period $T_i \implies$ Higher priority!
   - Liu & Layland schedulability bound for $n$ tasks:
     $$U = \sum_{i=1}^{n} \frac{C_i}{T_i} \le n\left(2^{1/n} - 1\right) \approx 0.693 \text{ as } n \to \infty$$
3. **Earliest Deadline First (EDF — Dynamic Priority):**
   - Task whose absolute deadline is closest runs first. Optimal on single core: schedulable iff $\sum \frac{C_i}{T_i} \le 1.0$.

### 2.4 Polling vs Interrupts vs DMA + ISR Golden Rules
- **Polling:** CPU loops checking status flag. Simple, zero context-switch overhead, wastes 100% CPU if events are rare.
- **Interrupt (IRQ):** Hardware peripheral signals Interrupt Controller (NVIC); CPU saves context, jumps via **Interrupt Vector Table (IVT)** in Flash/RAM to **ISR**, services event, restores context.
- **DMA (Direct Memory Access):** Dedicated hardware engine copies bytes directly between peripheral (ADC/SPI/UART) and SRAM **with zero CPU intervention**, firing **one** interrupt only when an entire block/half-buffer finishes!
  - **Senior Bonus Point — DMA + CPU Cache Coherence:**
    - Before **DMA TX (RAM -> Peripheral)** with Write-Back cache: CPU must **Clean/Flush** cache lines to SRAM so DMA doesn't send stale SRAM data!
    - Before CPU reads **DMA RX (Peripheral -> RAM)**: CPU must **Invalidate** cache lines so CPU reads fresh SRAM written by DMA instead of stale cached lines!

#### What You Must NEVER Do Inside an ISR:
1. **Never block or sleep** (`sleep()`, `vTaskDelay()`, `mutex_lock()`).
2. **Never call `malloc()` / `free()`** (non-deterministic latency + heap lock isn't ISR-safe).
3. **Never call `printf()`** (huge stack usage, slow UART/semihosting, non-reentrant).
4. **Never write long loops** -> Use **Top-Half / Bottom-Half (Deferred Interrupt Processing)**:
   - *Top-Half (ISR):* Read hardware register, push byte/sample into lock-free Ring Buffer, signal Binary Semaphore / Task Notification (< 2 microseconds!).
   - *Bottom-Half (RTOS Worker Task):* Wakes up from semaphore, parses packet / runs filter / logs data!

---

## PART 3: Embedded Architecture, Peripherals & Communication Protocols

### 3.1 Quick Architecture Distinctions
- **MCU (Microcontroller — e.g., STM32 ARM Cortex-M4):** CPU + Flash + SRAM + Timers/ADC/SPI/CAN on **one single chip**; deterministic, low power, runs Bare-Metal or RTOS; usually has **MPU** (Memory Protection Unit), **no MMU** (no virtual memory).
- **MPU (Microprocessor — e.g., Cortex-A53 / Raspberry Pi / Jetson):** Needs external DDR RAM + eMMC/Flash; has **MMU** (Virtual Memory + Paging); runs full Linux; higher throughput, worse worst-case jitter.
- **Harvard vs Von Neumann:**
  - *Von Neumann:* Single shared bus for instructions & data (structural hazard bottleneck).
  - *Harvard (most MCUs/DSPs):* Separate buses for Flash instructions and SRAM data -> simultaneous instruction fetch + data load!
- **Watchdog Timer (WDT):** Independent hardware countdown timer clocked by a separate oscillator. Normal firmware periodically "kicks/pets" it in the main sanity check. If software deadlocks or enters an infinite loop, WDT expires and triggers a **hardware system reset** to recover safely!

### 3.2 Nyquist Sampling, Aliasing & Fixed-Point vs Floating-Point
- **Nyquist-Shannon Theorem:** Sampling frequency must satisfy $f_s > 2 \cdot f_{\max}$ (in practice $f_s \ge 5\text{–}10 \times f_{\max}$ for control loops!).
- **Aliasing:** Frequencies above $f_s / 2$ fold back into lower frequencies and masquerade as false low-frequency signals! Prevented by an **analog anti-aliasing low-pass filter** *before* the ADC (and a digital low-pass filter *before* downsampling/decimation!).
- **Fixed-Point (`Qm.n`) vs Floating-Point (`IEEE 754`):**
  - Suppose an MCU lacks a hardware FPU. Representing numbers in **`Q15` (`int16_t` scaled by $2^{15}$)** lets you add/multiply fractional values using 1-cycle integer ALU instructions!
  - Example in `Q8.8` (`scale = 256`): $1.5 \to \text{round}(1.5 \times 256) = 384$.
    - Addition: `c = a + b` (watch overflow -> saturating arithmetic!).
    - Multiplication: `c = (int16_t)(((int32_t)a * (int32_t)b) >> 8)`!

### 3.3 The Big 4 Serial Protocols (Memorize This Table Cold!)
| Feature | UART | SPI | I2C | CAN Bus |
| :--- | :--- | :--- | :--- | :--- |
| **Clock** | **Asynchronous** (No clock wire; matched Baud Rate!) | **Synchronous** (`SCLK`) | **Synchronous** (`SCL`) | **Asynchronous Differential** (Bit timing sync) |
| **Wires** | **2** (`TX`, `RX` + GND) | **4** (`MOSI`, `MISO`, `SCLK`, `CS` per slave) | **2** (`SDA`, `SCL` open-drain + pull-up resistors!) | **2** Twisted pair (`CAN_H`, `CAN_L` differential!) |
| **Duplex** | Full-Duplex | **Full-Duplex** | Half-Duplex | Half-Duplex Broadcast |
| **Topology** | 1-to-1 Peer-to-Peer | 1 Master, Multi-Slave (extra `CS` pin per slave) | Multi-Master, Multi-Slave (7/10-bit Slave Address + `ACK/NACK`) | Multi-Master **Message-Based** (11/29-bit Message ID, NO node addresses!) |
| **Speed** | Slow (~9.6 kbps – 3 Mbps) | **Fastest** (10 – 80+ Mbps on PCB) | Medium (100 kbps Std, 400 kbps Fast, 3.4 Mbps HS) | 1 Mbps (Classical CAN), 5–8 Mbps (CAN-FD) |
| **Arbitration / Pros** | Simplest debug console, GPS, Bluetooth modules | High-speed ADC (like EEG ADS1299!), SD card, Flash, Displays | Minimal pin count for 10+ slow board sensors (IMU, temp) | **Extreme noise immunity** + **Non-destructive bitwise arbitration** (ID `0` dominant beats `1` recessive -> safety brake message NEVER loses!) |

---

## PART 4: Two Classic Embedded System Design Questions (Asked at MathWorks!)

### Scenario 1: *"Design firmware to read an SPI sensor every 1 ms, run a filter, and log over slow UART without missing any 1 ms deadline."*
**Model Architecture Answer:**
1. **Hardware Timer Trigger (1 kHz):** Configure a hardware timer every `1 ms` to trigger an **SPI DMA Read** (or super short timer ISR that kicks off non-blocking SPI transfer). Never busy-wait on SPI in a `delay(1)` loop!
2. **Ping-Pong (Double) Buffer or Lock-Free SPSC Ring Buffer:** When SPI DMA completes ISR (`SPI_RxCpltCallback`), push the raw sample into `rx_ring_buffer` and signal a high-priority `FilterTask` via RTOS Task Notification / Binary Semaphore.
3. **High-Priority `FilterTask` (RTOS Prio 3):** Wakes deterministically every `1 ms`, pops sample, runs bounded $O(1)$ IIR/FIR filter, and pushes formatted telemetry into a second `uart_tx_ring_buffer`.
4. **Low-Priority `LoggerTask` / UART TX DMA (RTOS Prio 1):** Drains `uart_tx_ring_buffer` asynchronously via **UART DMA**. Because UART is slow (e.g. 115200 baud $\approx$ 11.5 bytes/ms), decoupling via the ring buffer ensures UART never blocks the `1 ms` sensor/control loop! Add buffer-overflow counters + Watchdog monitoring.

### Scenario 2: *"You have only ONE hardware timer on an MCU, how do you implement an API for $N$ arbitrary software timers?"*
**Model Answer (Delta-Queue / Min-Heap Timer Wheel):**
1. Hardware timer provides a periodic tick (e.g., `1 ms` monotonic tick counter `now_ms`, or dynamic one-shot compare interrupt set to the *earliest* expiring timer!).
2. Store active software timers `{expiry_tick, period, is_periodic, callback_fn, arg}` in a **Min-Heap** (ordered by `expiry_tick`) or a **Delta List** (each node stores ticks *after* the previous node).
3. In the timer ISR: check ONLY the head (`min_heap.top()`): if `now_ms >= top.expiry_tick`, pop and dispatch callback to a high-priority Timer Daemon task (just like FreeRTOS `prvTimerTask` — so slow user callbacks don't block the hardware ISR!). If periodic, re-insert with `expiry_tick += period`.
