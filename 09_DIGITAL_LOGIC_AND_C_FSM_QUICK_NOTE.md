# Digital Logic, Sequential Circuits & C State Machines (15-Min Refresh)
**Relevance for CSE Candidates in MathWorks Embedded Track:** Low-to-Moderate (15–20 mins max). Heavy Verilog/VLSI Static Timing is reserved for EE/ECE/FPGA resumes (*HDL Coder* track), whereas CSE candidates mostly get **Mealy/Moore FSMs in C** or basic synchronous timing concepts.

---

## 1. Combinational vs. Sequential & Latch vs. Flip-Flop
- **Combinational Circuit:** Output depends **strictly on current inputs** ($Y = f(X)$) — e.g., Multiplexer, Decoder, Full Adder, Priority Encoder. Unclocked combinational feedback loops oscillate/glitch (hardware equivalent of a **Simulink Algebraic Loop**!).
- **Sequential Circuit:** Output depends on **current input + stored state** ($Q^+ = f(Q, X)$).
- **Latch vs. Flip-Flop:**
  - **Latch:** **Level-sensitive** (transparent while `Enable = 1` -> input glitches propagate directly to output!).
  - **Flip-Flop:** **Edge-triggered** (samples input strictly on rising/falling clock edge -> deterministic synchronous design).

---

## 2. Finite State Machines (Moore vs. Mealy) — Implemented in Embedded C!
MathWorks builds **Stateflow**, and embedded firmware uses FSMs everywhere (protocol framing, button debouncing, motor/vehicle safety modes).

| Feature | Moore Machine | Mealy Machine |
| :--- | :--- | :--- |
| **Output Depends On** | **Current State ONLY** ($Y = g(S)$) | **Current State + Current Input** ($Y = g(S, X)$) |
| **State Count** | Usually 1 extra state | Fewer states |
| **Reaction Latency & Glitches** | Output changes synchronously on clock edge (safer, glitch-free) | Reacts immediately in same cycle; input glitches can glitch output |

### Example: Overlapping `"1011"` Bit-Sequence Detector in Clean Embedded C
```c
#include <stdint.h>
#include <stdbool.h>

typedef enum {
    S_IDLE = 0, // Matched ""
    S_1,        // Matched "1"
    S_10,       // Matched "10"
    S_101       // Matched "101"
} SeqState;

// Mealy step function: processes 1 input bit per tick, returns true on "1011"
bool seq_1011_step(SeqState *state, uint8_t bit) {
    bool detected = false;
    switch (*state) {
        case S_IDLE:
            *state = (bit == 1U) ? S_1 : S_IDLE;
            break;
        case S_1:
            *state = (bit == 1U) ? S_1 : S_10;
            break;
        case S_10:
            *state = (bit == 1U) ? S_101 : S_IDLE;
            break;
        case S_101:
            if (bit == 1U) {
                detected = true; // Completed "1011"!
                *state = S_1;    // Overlapping: trailing '1' starts next "1011" (non-overlapping -> S_IDLE)
            } else {
                *state = S_10;   // "101" + '0' -> suffix "10" stays valid!
            }
            break;
        default:
            *state = S_IDLE;     // Defensive recovery (MISRA-C mandatory default!)
            break;
    }
    return detected;
}
```

---

## 3. Setup Time, Hold Time, $f_{\max}$ & Metastability
- **Setup Time ($T_{\text{setup}}$):** Minimum time data $D$ must remain stable **before** the active clock edge.
- **Hold Time ($T_{\text{hold}}$):** Minimum time data $D$ must remain stable **after** the active clock edge.
- **Timing Equations (Ignoring clock skew):**
  1. **Setup / Max Clock Frequency Constraint:**
     $$T_{\text{clk}} \ge T_{\text{clk}\to Q} + T_{\text{comb,max}} + T_{\text{setup}} \implies f_{\max} = \frac{1}{T_{\text{clk,min}}}$$
     *(Fix a setup violation by lowering clock frequency, pipelining combinational logic, or reducing logic levels.)*
  2. **Hold Constraint (Independent of $T_{\text{clk}}$!):**
     $$T_{\text{clk}\to Q} + T_{\text{comb,min}} \ge T_{\text{hold}}$$
     *(CRITICAL TRAP: Slowing down the clock does **NOT** fix a hold-time violation! Fixed by adding delay buffers on short paths.)*
- **Metastability & 2-Flip-Flop Synchronizer:** External asynchronous inputs (buttons, UART RX, external IRQ pins) can transition inside $[T_{\text{setup}}, T_{\text{hold}}]$, trapping the flip-flop in an unstable mid-voltage metastable state. Passing external async signals through **two cascaded D flip-flops** clocked by the MCU clock lets the first flop settle before the second flop samples it cleanly!

---

## 4. 2:1 MUX Universal Gate Mapping ($Y = \bar{S}I_0 + SI_1$, Select $S = A$)
- **`NOT(A)`:** $I_0 = 1,\; I_1 = 0$
- **`AND(A, B)`:** $I_0 = 0,\; I_1 = B$
- **`OR(A, B)`:** $I_0 = B,\; I_1 = 1$
- **`XOR(A, B)`:** $I_0 = B,\; I_1 = \bar{B}$
- **Two's Complement Signed Overflow:** Occurs iff adding two same-sign numbers produces the opposite sign ($C_{\text{in,MSB}} \oplus C_{\text{out,MSB}} = 1$).
