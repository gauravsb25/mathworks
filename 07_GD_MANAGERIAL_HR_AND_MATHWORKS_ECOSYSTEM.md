# GD, Managerial, HR Scripts & MathWorks Ecosystem Primer
**Candidate:** Gaurav Singh Bora (M.Tech CSE, IIT Kanpur)  
**Target:** MathWorks EDG (Dual/Masters/PhD) — Embedded Systems  
**Study Time:** Day 4 (3–4 Hours + Out-Loud Rehearsal)

---

## PART 1: 10-Minute Primer on MathWorks & Model-Based Design (MBD)
*(Dropping 2–3 accurate concepts from here in GD, Tech, and Managerial separates you from 95% of campus candidates!)*

### 1.1 How MathWorks Products Fit Together (And Match Your Resume!)
```text
[1. Requirements Toolbox]  ---> Formal specs & traceability (Connects to your STL specs!)
          |
          v
[2. Simulink + Stateflow]  ---> Executable block-diagram control & state-machine simulation
          |                     (Plant + Controller closed-loop, just like CARLA + Controller!)
          v
[3. Simulink Design Verifier / Simulink Test] ---> Formal property proving & MIL/SIL testing
          |
          v
[4. Embedded Coder]        ---> Auto-generates readable, deterministic, MISRA-C/C++ for ARM/AURIX/DSP
          |
          v
[5. Polyspace Bug Finder & Code Prover] ---> Static analysis & abstract interpretation proving
                                             ZERO overflows/div-by-zero (Connects to DepAnalyzer!)
```
- **Core Company Values (Often Mentioned in PPT!):**
  1. **Rational Workplace:** Decisions are made based on data, best technical reasoning, and what's right — **not** hierarchy or politics!
  2. **Continuous Improvement**, **Collaboration**, **Integrity & Credibility**, **Respect & Investing in People**.
- **India Footprint:** Two major engineering & R&D centers — **Hyderabad** and **Bengaluru** — building core toolboxes, Embedded Coder targets, Autonomous Driving, AI/ONNX import-export, and wireless/DSP systems.

---

## PART 2: Word-for-Word Customizable Scripts for the 5 Make-or-Break Questions

### Q1: *"Tell me about yourself."* (90 Seconds — Crisp & Tailored!)
> *"Hi, I'm Gaurav Singh Bora, currently pursuing my M.Tech in Computer Science and Engineering at IIT Kanpur. My work sits right at the intersection of **cyber-physical systems, formal verification, and systems programming**.*
>
> *For my M.Tech thesis under Prof. Indranil Saha, I'm building an assistive hands-free driving controller in the CARLA simulator that decodes head gestures from EEG signals using **Signal Temporal Logic** — mining interpretable temporal specifications offline with TeLEx and running real-time quantitative robustness monitoring online with RTAMT.*
>
> *Alongside my thesis, I enjoy building low-level and developer-facing software tools — such as **Mnemo**, a local semantic search engine combining Python, Rust, and ONNX Runtime, and **DepAnalyzer**, an AST-based static code analyzer that detects breaking API upgrades. Outside coursework and research, I also mentor GATE CSE aspirants one-on-one, which taught me how much I enjoy breaking down tough engineering problems with clarity. That blend of cyber-physical systems, static/runtime verification, and collaborative problem-solving is exactly why I'm excited about the MathWorks EDG Embedded Systems track."*

---

### Q2: *"Why MathWorks, and why the EDG program specifically?"*
> *"Two main reasons. First, **the domain**: my thesis on Signal Temporal Logic monitoring for autonomous driving in CARLA and my AST static analysis project align directly with what MathWorks pioneers globally through Model-Based Design, Simulink Design Verifier, Embedded Coder, and Polyspace — turning mathematical specifications into reliable, safety-critical embedded software.*
>
> *Second, **why EDG specifically**: coming out of an M.Tech, EDG gives me the best possible engineering foundation. Working on real, complex customer issues across automotive, aerospace, and robotics exposes me to how engineers actually use the toolchain at scale and sharpens my debugging speed across products, while rotational development projects let me contribute code directly with R&D teams and discover where I can make the strongest long-term impact — whether in Embedded Coder, verification tools, or autonomous systems."*

---

### Q3: *"Your B.Tech and M.Tech are both in CSE. Why apply for the Embedded Systems track?"*
> *"While my degree title is CSE, my core focus at IIT Kanpur is **Cyber-Physical Systems and Systems Software**. Under Prof. Indranil Saha, my thesis tackles real-time signal preprocessing, formal temporal monitoring, and closed-loop vehicle actuation — problems governed by sampling rates, latency bounds, noise margins, and safety guarantees.*
>
> *On the software side, I work comfortably in **C and Rust**, care deeply about memory determinism, edge inference with **ONNX Runtime**, and compiler/AST static analysis. Modern embedded engineering — especially at MathWorks — lives right at that boundary between C code generation, RTOS/hardware constraints, formal verification, and control software, which is exactly where my strengths lie."*

---

### Q4: *"You're doing strong research at IIT Kanpur. Why not pursue a PhD instead of joining industry?"*
> *"My M.Tech research gave me strong rigor in framing open-ended problems mathematically, but what energizes me most is **turning algorithms into robust, production-grade tools that thousands of engineers actually rely on** — which is also why I built tools like `DepAnalyzer` and `Mnemo` in my own time. At MathWorks, I don't have to choose between mathematical depth and shipping real engineering software; I get to build production tools used in real vehicles, aircraft, and medical devices today."*

---

### Q5: *"In EDG, roughly half your time initially goes into technical customer support. Are you genuinely comfortable with that?"*
> **CRITICAL:** Never sound hesitant!  
> *"Yes, genuinely — for two reasons. First, MathWorks customers aren't asking trivial password resets; they are R&D engineers at automotive and aerospace companies hitting nuanced edge cases in code generation, real-time targets, or solver behavior. Reproducing and isolating minimal root causes across unfamiliar codebases is one of the highest-leverage skills a software engineer can build. Second, through mentoring GATE CSE students one-on-one over the past year, I've learned that listening empathetically, diagnosing where someone is stuck, and communicating a clear solution is something I genuinely enjoy and do well."*

---

## PART 3: 6 Tailored STAR Stories From YOUR Resume (Managerial Round Gold!)
*(Keep each story to ~90–120 seconds: **S**ituation -> **T**ask -> **A**ction -> **R**esult!)*

1. **Handling Ambiguity / Research Roadblock (Thesis — Black-Box vs Interpretable STL):**
   - *S/T:* Raw EEG signals have low SNR and physiological variability; black-box classifiers can hit decent accuracy offline yet trigger unpredictable steering spikes in closed-loop CARLA driving.
   - *A:* Framed gesture detection around parameterized **Signal Temporal Logic** templates over frontal/temporal electrode pairs, used TeLEx tightness optimization to mine auditable thresholds/time-windows, and wired RTAMT quantitative robustness into CARLA control.
   - *R:* Left and right gestures emerged as near-exact physiological mirrors, giving full rule auditability and smooth closed-loop control.

2. **Going Above & Beyond / Solving Signal Noise With Engineering Rigor (`Mnemo` Recall Jump):**
   - *S/T:* Pure 384-D vector search in `Mnemo` achieved only `0.538` recall@1 on code and technical screenshots because embeddings struggled with exact identifiers and OCR tokens.
   - *A:* Built a labeled benchmark first (data-driven!), diagnosed failure modes on exact tokens, integrated an ONNX RapidOCR pipeline + SQLite FTS5 BM25, and implemented Reciprocal Rank Fusion plus 3 cascading re-index gates.
   - *R:* Boosted recall@1 from `0.538` to `0.708` while avoiding redundant re-indexing on unchanged files.

3. **Cutting Through Massive Noise / Precision Engineering (`DepAnalyzer`):**
   - *S/T:* Diffing raw library wheels across `numpy`, `pandas`, and `requests` surfaced `31,725` raw API changes — completely unusable for a developer upgrading dependencies.
   - *A:* Designed in-memory wheel inspection without package installation and intersected public API surface diffs against AST-extracted caller import bindings and argument shapes.
   - *R:* Reduced `31,725` noisy diffs down to **7 exact file-and-line breaking findings**, verified with `pytest`.

4. **Handling Tight Deadlines & Multiple Priorities (Jun–Jul 2026 Crunch):**
   - *S/T:* Simultaneously kicking off M.Tech thesis research, delivering the CS661 Space Weather Visual Analytics pipeline over 16M NASA rows, and honoring scheduled GATE mentoring sessions.
   - *A:* Broke deliverables into weekly milestones, decoupled data ingestion (cleaning 16M rows -> 271k clean hourly records first) from frontend Canvas rendering, and time-boxed mentoring to fixed weekend slots.
   - *R:* Delivered 5 linked D3 panels + a 60 fps Canvas orbital simulator on schedule without dropping thesis velocity.

5. **Disagreement / Different Technical Viewpoint (Team/Advisor Discussion):**
   - *Framework:* Pick a real moment (e.g., SVG vs HTML5 Canvas in CS661 project, or filter window / STL template complexity in thesis). Show **Rational Workplace** behavior: instead of arguing opinions, built a quick benchmark comparing frame-rate / false-positive rate on real data, shared metrics openly, and converged on the hybrid design!

6. **Mistake / Bug & Process Improvement (Sentinel Values or Non-Causal Filtering):**
   - *Framework:* Mention catching how sentinel fill-values (`9999.99` in NASA OMNI data) or unfiltered edge artifacts silently skew downstream aggregations if not gated early -> wrote automated data-sanity assertions / `pytest` regression checks at pipeline entry so bad inputs fail fast!

---

## PART 4: Group Discussion (GD) Cheat Sheet
1. **During PPT:** Write down 3 exact facts (speaker's team, EDG structure quote, a product demo example).
2. **If Opening (First Speaker):** Define the prompt cleanly, split into 2 dimensions (e.g., *Technical Growth* vs *Collaborative/Customer Impact*), speak for **45 seconds**, and leave room for others.
3. **In Open Floor:** Enter **2–3 times**:
   - *"Building on [Name]'s point about cross-team rotations, what stood out in the PPT was..."*
   - Bring a concrete example from embedded/safety-critical engineering (e.g., why simulation before hardware saves cost and lives).
4. **Never:** Cut someone off, raise your voice, or speak for >60 seconds straight.

---

## PART 5: 3 Smart Questions to Ask Interviewers at the End
1. **For Technical Interviewer:**  
   *"For engineers joining EDG in the Embedded Systems track, what kinds of internal project collaborations do they typically pick up in their first year — for instance around Embedded Coder, hardware support packages, or verification tools?"*
2. **For Hiring Manager:**  
   *"What distinguishes engineers who thrive and transition most smoothly from EDG into permanent R&D teams at MathWorks India?"*
3. **If They Work on Verification / Autonomous / Codegen:**  
   *"In my thesis I use Signal Temporal Logic for runtime monitoring — how do teams here see formal specification tools evolving alongside AI-assisted workflows in Model-Based Design?"*
