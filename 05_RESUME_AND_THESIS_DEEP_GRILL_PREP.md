# Your Resume & M.Tech Thesis Deep-Grill Defense Guide
**Candidate:** Gaurav Singh Bora (M.Tech CSE, IIT Kanpur — Roll No. 251110031)  
**Target:** MathWorks EDG (Dual/Masters/PhD) — Embedded Systems  
**Weight in Interview:** **35%–45% of Technical + Managerial Rounds!**

For Masters/PhD candidates at MathWorks, interviewers do **NOT** accept surface buzzwords. They will open a blank whiteboard/doc and drill 4–5 layers deep into **your M.Tech thesis** and **your projects**. Master every answer below!

---

## SECTION 1: M.Tech Thesis (Prof. Indranil Saha, IIT Kanpur)
### *"EEG Head-Gesture Control for Assistive Driving in CARLA using Signal Temporal Logic"*
**Stack:** Python, Signal Temporal Logic (STL), TeLEx, RTAMT, CARLA, MNE, NumPy

### 1.1 Your 90-Second Whiteboard Pitch (Practice Out Loud!)
```text
               OFFLINE RULE MINING                              ONLINE CLOSED-LOOP CONTROL
+-----------------------------------------------+   +------------------------------------------------+
| Frontal & Temporal EEG (Left/Right/Down/Hold) |   | Live Streaming EEG Window (Frontal + Temporal) |
|                       |                       |   |                       |                        |
|                       v                       |   |                       v                        |
| MNE Preprocessing (Bandpass/Notch, Epoching)  |   | Causal Real-Time Filter & Sliding Buffer       |
|                       |                       |   |                       |                        |
|                       v                       |   |                       v                        |
| Parameterized STL Templates per Gesture       |   | RTAMT Online Monitor (Bounded-Future ->        |
| e.g. F[a?,b?] G[0,c?] (ch_L - ch_R > theta?)  |   | Equirobust Past-STL Quantitative Robustness)   |
|                       |                       |   |                       |                        |
|                       v                       |   |                       v                        |
| TeLEx Tightness-Metric Optimizer              |==>| Audited STL Rules: rho_L, rho_R, rho_Down, ... |
| (Learns tight bounds from positive traces)    |   |                       |                        |
+-----------------------------------------------+   |                       v                        |
                                                    | Gesture Decision & Smooth Control Law          |
                                                    |                       |                        |
                                                    |                       v                        |
                                                    | CARLA Vehicle Client (Steer / Brake / Hold)    |
                                                    +------------------------------------------------+
```
**Key Narrative:**
> *"Assistive driving interfaces for motor-impaired users usually rely on joysticks, eye-trackers, or black-box deep neural networks over EEG. Black-box classifiers are hard to audit when a false command triggers steering or braking in a safety-critical loop. In my thesis with Prof. Indranil Saha, we decode four head gestures (left steer, right steer, down to brake, straight to hold speed) from frontal and temporal EEG channels by mining **human-readable, auditable Signal Temporal Logic (STL)** formulas offline via **TeLEx**, and evaluating their **quantitative robustness** online via **RTAMT** to drive a vehicle in **CARLA**. Crucially, the mined rules for left and right gestures emerge as near-exact physiological mirrors across left and right frontal/temporal electrodes, validating that the specification captures real biophysical asymmetry rather than overfitting noise."*

---

### 1.2 Tough Cross-Questions They WILL Ask on Your Thesis (+ Exact Answers)

#### Q1: *"Explain Signal Temporal Logic (STL) and Quantitative Robustness to an engineer who only knows C and Control Systems."*
- **Boolean vs Quantitative Semantics:** Classical LTL gives only `True/False` over discrete states. **STL** operates on **continuous real-valued signals** $w(t)$ with explicit real-time intervals $[a, b]$ and outputs a real-valued **robustness degree** $\rho(\varphi, w, t) \in \mathbb{R}$:
  - $\rho > 0 \implies \varphi$ is **satisfied**, and $|\rho|$ measures **by what margin** (noise/disturbance margin!).
  - $\rho < 0 \implies \varphi$ is **violated**, and $|\rho|$ measures how close it is to satisfaction.
- **Write These 5 Equations on the Whiteboard Immediately:**
  1. **Atomic Predicate** ($\mu \equiv x(t) \ge c$): $\quad \rho(x \ge c, w, t) = w_x(t) - c$
  2. **Negation** ($\neg \varphi$): $\quad \rho(\neg \varphi, w, t) = -\rho(\varphi, w, t)$
  3. **Conjunction / Disjunction**: $\quad \rho(\varphi_1 \wedge \varphi_2, w, t) = \min(\rho_1, \rho_2), \qquad \rho(\varphi_1 \vee \varphi_2, w, t) = \max(\rho_1, \rho_2)$
  4. **Always / Globally** ($G_{[a,b]} \varphi$): $\quad \rho(G_{[a,b]} \varphi, w, t) = \min_{t' \in [t+a, t+b]} \rho(\varphi, w, t')$
  5. **Eventually / Future** ($F_{[a,b]} \varphi$): $\quad \rho(F_{[a,b]} \varphi, w, t) = \max_{t' \in [t+a, t+b]} \rho(\varphi, w, t')$

#### Q2: *"How does TeLEx mine parameters using ONLY positive examples? Why doesn't the optimizer cheat by setting threshold $\theta = -\infty$ so robustness is $+\infty$?"*
- **Brilliant Question!** If you naively maximize robustness $\rho(\varphi_\theta, w)$ over positive gesture traces, the optimizer picks vacuous bounds (e.g., `x > -10000`, `F[0, 9999]`), which accepts *every* signal (100% false positives!).
- **How TeLEx Solves It:** TeLEx (Jha, Tiwari, Seshia et al.) defines a **smooth tightness metric** that pushes predicates and time intervals to fit the positive traces **as tightly as possible** while keeping all positive traces satisfied ($\rho > 0$ with small positive margin). Because standard `min`/`max` in STL are non-differentiable, TeLEx uses smooth approximations (like log-sum-exp) so gradient-based / `scipy` / `nlopt` numerical optimizers converge fast without exponential grid search!

#### Q3: *"Why do Left and Right gestures recover as near-exact physiological mirrors?"*
- Frontal (`Fp1/Fp2`, `F3/F4`, `F7/F8`) and temporal (`T7/T8`) channels sit symmetrically across the scalp midline. Head-turn gestures induce asymmetric neck/jaw/temporal muscle activation (EMG components) and ocular/vestibular potential shifts of opposite polarity or swapped hemisphere dominance (`ch_left - ch_right > theta` vs `ch_right - ch_left > theta` with matching temporal rise/hold windows `[a, b]`). Seeing symmetric structure emerge purely from data proves physical interpretability — something you can inspect line-by-line, unlike 500k neural weights!

#### Q4: *"How can RTAMT monitor a 'Future' STL operator ($F_{[a,b]}$ or $G_{[a,b]}$) ONLINE when future EEG samples haven't arrived yet?"*
- **Know This Inside Out (From `./downloaded_resources/RTAMT_Official_GitHub_README.md`):**
  1. RTAMT restricts online monitoring to the **bounded-future fragment** of STL (every future operator has finite horizon $[a,b]$, so total formula horizon $H(\varphi) < \infty$ is finite).
  2. Prior to online execution, RTAMT rewrites bounded-future STL into an **equirobust past-time STL** formula (using `historically[a,b]` and `once[a,b]`), introducing a deterministic evaluation delay equal to the bounded horizon $H(\varphi)$!
  3. Sliding-window `min`/`max` over $W$ samples is computed incrementally in **$O(1)$ amortized time per sample** using Lemire's monotonic wedge (double-ended queue), and RTAMT's discrete-time online backend is written in **C++** for low latency!

#### Q5: *"Signal Processing Trap: How did you preprocess EEG in MNE, and what breaks when moving from offline MNE to real-time CARLA control?"*
- **Offline Trap:** Standard `mne.io.Raw.filter()` uses **zero-phase FIR filtering** (forward-backward `filtfilt`), which is **non-causal** (uses future samples to cancel phase delay!). You **cannot** run zero-phase `filtfilt` sample-by-sample in real time without adding an entire filter-window lag!
- **Online Solution:** In real-time streaming, use a **causal IIR Butterworth filter** (second-order sections `scipy.signal.sosfilt` with persistent filter state `zi` across chunks!) + 50 Hz notch filter for Indian mains power-line interference, keeping group delay minimal and deterministic. Also synchronize CARLA in **fixed-timestep synchronous mode** (`fixed_delta_seconds`) so simulator jitter doesn't break closed-loop control timing!

#### Q6: *"THE EMBEDDED SYSTEM DESIGN BOSS QUESTION: Take this out of Python/CARLA and deploy it on a real wheelchair / automotive MCU (e.g., STM32 Cortex-M7 + CAN bus). Design the embedded architecture!"*
Give this structured 5-point answer and watch the interviewer smile:
1. **Sensor Acquisition (SPI + DRDY Interrupt + DMA):** Connect an 8-channel 24-bit biopotential ADC (e.g., TI ADS1299 at 250 Hz or 500 Hz) over **SPI**. Each `DRDY` falling-edge interrupt triggers **SPI DMA** into a lock-free ring buffer (Top-Half ISR < 5 $\mu$s).
2. **Deterministic Filtering (`CMSIS-DSP`):** High-priority RTOS task wakes every sample/frame and runs causal biquad IIR bandpass + 50 Hz notch in `float32` (Cortex-M7 FPU) or `Q15/Q31` fixed-point (`arm_biquad_cascade_df1_q31`). Zero `malloc` — all buffers statically allocated in `.bss`!
3. **Standalone C STL Monitor:** Compile the mined STL AST into static C ring-buffers + monotonic deques for `historically[a,b]` / `once[a,b]` robustness evaluation in guaranteed $O(1)$ worst-case execution time (WCET) per tick!
4. **Actuation over CAN Bus:** Transmit steering/braking torque frames over **CAN bus** with brake commands assigned the **lowest CAN Message ID (highest bitwise priority)**.
5. **Safety & Fault Tolerance (ISO 26262 Mindset):**
   - Lead-off detection / saturation check: if electrode impedance spikes or $|\text{EEG}| > V_{\text{rail}}$, immediately override to safe deceleration/stop!
   - Hardware **Watchdog Timer** + Hysteresis/deadband on $\rho$ so borderline robustness jitter doesn't oscillate the steering actuator!
   - *(Bonus MathWorks tie-in!)* *"In industry, we could model the STL monitor + Stateflow safety supervisor in Simulink, verify requirements with Simulink Design Verifier, generate MISRA-C via Embedded Coder, and prove zero runtime overflows using Polyspace!"*

---

## SECTION 2: Project 1 — `Mnemo` (Offline Semantic Search Engine)
**Stack:** Python, Rust, ONNX Runtime, HNSW, SQLite FTS5, RapidOCR, FastAPI

### Key Questions & Crisp Answers:
1. ***"Why fuse 384-D HNSW dense vectors with SQLite FTS5 BM25? Why did recall@1 jump from 0.538 to 0.708?"***
   - Pure dense embeddings (`all-MiniLM-L6-v2` / 384-D) capture semantic paraphrases well, **but fail on exact identifiers** (error codes, function names, hex addresses, roll numbers) which source code and screenshots are full of!
   - **BM25 (SQLite FTS5)** excels at exact lexical rare-token matching (high IDF).
   - **Rank-Based Hybrid Fusion (Reciprocal Rank Fusion — RRF):**
     $$\text{Score}(d) = \sum_{m \in \{\text{HNSW}, \text{BM25}\}} \frac{1}{k + \text{rank}_m(d)} \quad (k \approx 60)$$
     RRF needs **no score normalization** between unbounded BM25 logits and $[-1, 1]$ cosine similarities!
2. ***"Explain how HNSW achieves $O(\log N)$ approximate nearest neighbor search."***
   - Combines **Skip Lists** (hierarchical layers with exponentially decaying node probability) + **Navigable Small World graphs**: top layers have long-range edges for fast coarse greedy jumps; layer 0 has dense local edges for fine beam search (`efSearch`).
3. ***"Why ONNX Runtime instead of PyTorch? (Connect to Embedded/Edge!)"***
   - Eliminates multi-GB PyTorch dependency; performs **static graph optimizations** (constant folding, Conv+BN+ReLU operator fusion), memory arena reuse, and supports **INT8 quantization**, drastically cutting latency and RAM for CPU/edge inference (both embeddings and RapidOCR!).
4. ***"What are the three cascading re-index gates?"***
   - Gate 1 (Cheapest — Metadata `stat()`): Check `(mtime, file_size)` against SQLite index -> skip 99% of untouched files in microseconds!
   - Gate 2 (Byte-level — Fast Hash): If `mtime` changed (e.g., `touch` or re-save without edits), compute fast cryptographic/BLAKE3/SHA-256 hash -> skip if bytes identical!
   - Gate 3 (Chunk-level Diff): Extract text chunks and re-embed **only** modified chunks rather than the entire 200-page PDF!
5. ***"What role did Rust play alongside Python?"***
   - Be 100% honest and specific to your actual repo implementation (filesystem walking, hashing, chunking/indexing CLI or extension) — emphasize memory predictability, fast multithreaded directory traversal/hashing without Python's GIL bottleneck, and clean boundary design!

---

## SECTION 3: Project 2 — `DepAnalyzer` (Dependency Upgrade Risk Analyzer)
**Stack:** Python, AST Static Analysis, `importlib.metadata`, `packaging`, `pytest`

> **HUGE MATHWORKS CONNECTION:** MathWorks develops **Polyspace** (static code analyzer) and **MATLAB Code Compatibility Analyzer** (which scans user code for breaking API changes across MATLAB releases!). Mentioning this parallel in Tech/Managerial is an instant standout!

### Key Questions & Crisp Answers:
1. ***"How did you parse release wheels in memory without installing them?"***
   - A Python `.whl` is just a standard **ZIP archive**! Reading wheel bytes into `io.BytesIO` -> `zipfile.ZipFile` -> reading `.py` / `.pyi` stub files directly into `ast.parse()` avoids `pip install` dependency hell, virtual-env creation overhead, and arbitrary code execution risks!
2. ***"How did you reduce 31,725 raw API diffs across `numpy`, `pandas`, and `requests` down to 7 actionable findings?"***
   - Major releases rename/touch thousands of internal helpers (`_private`) or unused submodules.
   - Step 1: Filter strictly to **publicly exported API surfaces** (`__all__`, non-underscore symbols, re-exports in `__init__.py`).
   - Step 2: Walk the user project's AST (`ast.Import`, `ast.ImportFrom`, `ast.Call`, `ast.Attribute`) to resolve **actual imported symbol bindings** and inspect call-site positional argument counts & keyword argument names (`call.args`, `call.keywords`) against removed/renamed parameters or changed required defaults!
3. ***"What are the fundamental theoretical limits of static AST analysis in Python?"***
   - Rice's Theorem / dynamic features: `getattr(mod, dynamic_str)`, `**kwargs` unpacking of runtime dicts, monkey-patching, dynamic type dispatch (`obj.method()` where static type of `obj` is unknown without full type inference), and C-extension symbols without `.pyi` type stubs! Explaining this trade-off between **precision (low false positives)** and **soundness (catching dynamic calls)** shows true compiler-engineer maturity.

---

## SECTION 4: Project 3 — `Solar Wind & Space Weather Visual Analytics`
**Stack:** Python, Pandas, Flask, React, D3.js, HTML5 Canvas, Vite

### Key Questions & Crisp Answers:
1. ***"How did you clean and resample 16M one-minute NASA OMNI rows into 271,752 hourly records?"***
   - NASA OMNI scientific telemetry encodes missing sensor dropouts using fixed **sentinel fill values** (like `999.9`, `9999.99`, `99999.9` depending on column precision!).
   - **Critical Bug to Avoid:** If you run `.resample('1h').mean()` *before* replacing sentinels with `NaN`, a single `9999.99` dropout corrupts the entire hour's physical mean! Must mask exact column-specific sentinels to `NaN` first, validate physical bounds, compute derived **solar-wind dynamic pressure** ($P_{\text{dyn}} \propto n_p \cdot v_{sw}^2$ in nPa), and handle sustained **SYM-H** geomagnetic depression windows (similar to temporal threshold monitoring!).
2. ***"Why use HTML5 Canvas alongside D3.js SVG to hit 60 fps?"***
   - SVG creates a heavyweight DOM node per data point (>10,000 DOM nodes stalls browser layout/repaint below 10 fps!). Using **D3 scales/brushes** for axes and coordinated interaction state while rendering dense heatmaps and the orbital simulator onto an immediate-mode **HTML5 Canvas** bitmap keeps frame time under `16.67 ms` (60 fps)!
