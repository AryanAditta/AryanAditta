# Arian Rahman Aditta

**Electronics & Communication Engineering Graduate · RF/mmWave & Analog IC Design · VLSI/EDA · Machine Learning for Design Automation**  
Khulna University of Engineering & Technology (KUET) · Dhaka, Bangladesh

[Academic Website](https://aryanaditta.github.io/academic/) · [Research](https://aryanaditta.github.io/academic/research.html) · [Publications](https://aryanaditta.github.io/academic/publications.html) · [Projects](https://aryanaditta.github.io/academic/projects.html) · [CV](https://aryanaditta.github.io/academic/Arian_Rahman_Aditta_CV.pdf) · [Google Scholar](https://scholar.google.com/citations?user=Id4ByyUAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/arian-rahman-aditta/) · [ResearchGate](https://www.researchgate.net/profile/Arian-Aditta?ev=hdr_xprf)  


I am an ECE graduate working across two complementary hardware-design directions: **RF/mmWave integrated-circuit design** and **VLSI/EDA**. My research focuses on physically meaningful design, verification and design automation, with machine learning used where it adds measurable value rather than replacing circuit, geometric or EDA verification.

I am currently preparing for **Fall 2027 graduate research opportunities** in RF/mmWave IC design, analog/RF IC design, physical design automation and ML-assisted EDA.

## Current Research

### RF/mmWave IC Design

**Open-Source RFIC Design, Physical Verification and AI-Assisted Optimization of a 28-GHz Two-Stage Class-A SiGe Power Amplifier**  
Undergraduate thesis and continuing research · Supervisor: [Aysha Tabassum](https://kuet.ac.bd/ece/tabassum) · First-author manuscript submitted to ICCIT 2026

[![28 GHz PA research workflow](https://raw.githubusercontent.com/AryanAditta/AryanAditta.github.io/main/assets/research/pa28-workflow.webp)](https://raw.githubusercontent.com/AryanAditta/AryanAditta.github.io/main/assets/research/pa28-workflow.webp)

- Developed an open-source RFIC flow using IHP SG13G2 130-nm SiGe BiCMOS, Qucs-S, ngspice/Xyce, openEMS and KLayout.
- Re-verification of the saved process-aware thesis schematic yielded **15.94 dB gain at 28 GHz**, superseding the earlier reported 17.40 dB.
- Full-chip GDSII: zero violations across the full 871-rule IHP DRC set (including density and antenna checks) and successful PA-core LVS. Post-layout EM-aware simulation yielded **17.67 dB S21**, S11/S22 of −16.4 dB and a 23.4–31.0 GHz 3-dB bandwidth.
- Stable across 36 evaluated PVT corners; all 1,000 small-signal Monte Carlo samples met specifications (reported S21: 17.63 ± 0.29 dB, mean ± SD). Stability at the PVT corners does not establish that all performance specifications passed at every corner. HBT stress analysis and Palace FEM cross-check were also performed.
- Uncertainty-aware optimization on ~2,500 simulator-cross-checked runs achieved 19.8 dB gain, 11.7 dBm Psat and 15.7% PAE at schematic level. **6/6 corner-robust conformal-search designs** met all design rules across three process corners, versus 0/4 mean-only search designs.
- All reported RF performance is simulation-based; no fabricated or measured silicon is claimed.

[Research details →](https://aryanaditta.github.io/academic/research.html#pa28)

**27-GHz SiGe RF Front-End Design-Space Generation and AI Design Assistant**  
Mentored research with [Sultan Muhammad Ikram](https://bd.linkedin.com/in/sultan-muhammad-ikram-15096b182), RF/mmWave MMIC Designer, Neural Semiconductor Limited

[![27 GHz RF front-end research workflow](https://raw.githubusercontent.com/AryanAditta/AryanAditta.github.io/main/assets/research/rf27-workflow.webp)](https://raw.githubusercontent.com/AryanAditta/AryanAditta.github.io/main/assets/research/rf27-workflow.webp)

- Built ~2,200 simulation-verified design records across ideal and PDK-based passives for common-emitter and cascode PA/LNA topologies, seeded by 57 hand-designed reference circuits.
- Re-simulated 500+ designs inside Qucs-S, with small-signal numerical agreement to the scripted flow and minimum passive-value constraints of L ≥ 35 pH and C ≥ 35 fF.
- Simulation-in-the-loop assistant uses GP/ensemble surrogates (cross-validated R² up to 0.999) and active learning, searching up to 400,000 candidates per specification; 24/24 evaluated proposals met their specifications in full circuit simulation.
- All results are schematic-level circuit simulations; layout parasitics, EM modeling and measured silicon are outside the current validation scope. Numerical datasets, trained models and generation/verification code remain private.

[Public research repository →](https://github.com/AryanAditta/27GHz-RF-Front-End-Design-Space) · [Research details →](https://aryanaditta.github.io/academic/research.html#rf27)

### VLSI / EDA

**GRACE: GNN-Guided Relational Decoding with Convex Shaping and Exact Repair for Constraint-Rich Floorplanning**  
Supervisor: [Prof. Sheikh Md. Rabiul Islam](https://www.kuet.ac.bd/ece/robi), Department of ECE, KUET · First-author manuscript submitted to ICEEICT 2027  
Collaborators: Mashrafi Zaman and M. S. U. Alam

[![GRACE floorplanning workflow](https://raw.githubusercontent.com/AryanAditta/AryanAditta.github.io/main/assets/research/grace-workflow.webp)](https://raw.githubusercontent.com/AryanAditta/AryanAditta.github.io/main/assets/research/grace-workflow.webp)

- GRACE predicts pairwise relations, ordering keys and soft-block shapes rather than final coordinates, then uses deterministic hard-legal decoding, convex shaping, compact and packed exact-repair routes and leakage-free portfolio selection.
- On 100 unseen FloorSet-Lite confirmation layouts, GRACE produced 100/100 hard-legal outputs and outperformed the matched-time single-worker PARSAC CA-SA baseline on all 100 layouts.
- Mean evaluation cost: 1.501 versus 7.353 (79.6% lower); normalized HPWL/GT: 1.177 versus 1.895 (37.9% lower), at essentially equal mean runtime (56.6 s versus 56.7 s).
- Controlled ablation shows that replacing learned relations with random relations loses about 85% of the wirelength advantage after repair. Boundary, grouping and MIB constraints remain soft-scored in the reported formulation.

[Research details →](https://aryanaditta.github.io/academic/research.html#floorplanning)

**Source-Aware RTL-to-PPA Prediction and Verification-Gated LLM Agent for RTL Optimization**  
Research collaboration with [Zakia Sultana](https://www.linkedin.com/in/zakia-sultana-9bb7311a5), Ph.D. Candidate, MSCAD Laboratory, University of Arkansas · Manuscript in preparation

[![Current source-aware RTL-to-PPA and verification-gated LLM optimization workflow](https://raw.githubusercontent.com/AryanAditta/AryanAditta.github.io/main/assets/research/rtl-ppa-workflow.webp)](https://raw.githubusercontent.com/AryanAditta/AryanAditta.github.io/main/assets/research/rtl-ppa-workflow.webp)

- Post-route PPA benchmark: 1,102 RTL designs at 45 nm, with additional characterization of 287 at 130 nm (SKY130) and 293 at 7 nm (ASAP7), using Yosys/ABC, OpenSTA and OpenROAD.
- Development cross-validation: median relative errors of 7.9% for area and 10.9% for power; ~30× faster than the full flow including feature extraction, with 90% conformal prediction intervals. Separate prospective evaluation on 83 blind external designs, with predictions frozen before labeling.
- RTL-and-testbench activity-conditioned power prediction reduced median workload-power error from 29.9% to 19.4%.
- The verification-gated LLM agent measures and diagnoses the baseline, proposes RTL edits, checks compilation, interface consistency and functional behavior, runs formal equivalence checks where applicable, screens surviving candidates with the trained predictor and evaluates selected candidates through physical implementation. It met PPA targets on 4 of 9 public designs, accepting only verification-passing changes. Formal equivalence checks were subject to timeouts on some multiplier-heavy designs. The expanded manuscript is in preparation and its dataset is not yet publicly released.

The earlier frozen mapped-area/pre-layout timing study remains separate: 681 labelled configurations in 498 source-connected components, with paired prospective area MAE of 8,382 → 3,015 µm² and timing MAE of 0.167 → 0.136 ns on separate 39-design cohorts. Its public repository is not a release of the expanded post-route study.

[Current research details →](https://aryanaditta.github.io/academic/research.html#rtl-qor) · [Earlier area/timing reproducibility repository →](https://github.com/AryanAditta/Rtl-Qor-Source-Aware-Evaluation)

## Peer-Reviewed Publications

1. **A. R. Aditta**, P. K. Das, U. R. Arshee and A. B. M. Aowlad Hossain, “SenseStick: A Bangla-English Edge-AI Cane for Road-Safety and Biomedical Reliability Monitoring,” **IEEE BECITHCON 2026**. *(First Author)* [Author copy](https://drive.google.com/file/d/1JmnCS7p8Dzb2zTmdsTr73tODk1t7eSe9/view?usp=sharing)
2. P. K. Das, S. M. R. Islam and **A. R. Aditta**, “LMatchNet-V: Physics-Seeded Learning for Vendor-Aware RF L-Section Matching with Adaptive Safe-Library Search,” **IEEE MARSCON 2026**. [Author copy](https://drive.google.com/file/d/1YZfiHtkOM38T6gcpFzBMdiZNl4VL89nJ/view?usp=sharing)
3. M. A. Jahin, S. Soudeep, **A. R. Aditta**, M. F. Mridha, N. Fahad and M. J. Hossen, “Vision Transformers for End-to-End Quark-Gluon Jet Classification from Calorimeter Images,” **Communications in Computer and Information Science**, vol. 2640, Springer, pp. 135–150, 2025. [DOI](https://doi.org/10.1007/978-981-95-0988-1_10) · [Author copy](https://drive.google.com/file/d/1oBs38yfG7WvZUGNwRM8XndiOgWDq2sgg/view?usp=sharing).

## Current Manuscripts

- **Progressive PDK-to-EM Realization of a 28 GHz Two-Stage Class-A SiGe Power Amplifier in an Open-Source RFIC Flow** — submitted to ICCIT 2026. *(First Author)*
- **GNN-Guided Relational Decoding with Convex Shaping and Exact Repair for Constraint-Rich Floorplanning** — submitted to ICEEICT 2027. *(First Author)*
- **Benchmark Audit and Model Evaluation for Enhancer Prediction: Data Overlap, Training Adequacy and Assay Transfer** — under peer review at BMC Bioinformatics. *(First Author)*
- **Source-Aware RTL-to-PPA Prediction and Verification-Gated LLM Agent for RTL Optimization** — [manuscript in preparation](https://aryanaditta.github.io/academic/publications.html#rtl-ppa-manuscript).

A separate broader ML-evaluation project on enhancer-prediction benchmark auditing is also maintained publicly as supporting methodological work: [Enhancer Benchmark Audit](https://github.com/AryanAditta/Enhancer-Benchmark-Audit).

## Research Repositories

| Repository | Scope |
|---|---|
| [27GHz-RF-Front-End-Design-Space](https://github.com/AryanAditta/27GHz-RF-Front-End-Design-Space) | Four-topology SiGe PA/LNA design-space generation and simulation-verified AI design assistant |
| [Rtl-Qor-Source-Aware-Evaluation](https://github.com/AryanAditta/Rtl-Qor-Source-Aware-Evaluation) | Frozen earlier mapped-area/pre-layout timing study; distinct from current post-route PPA research |
| [Enhancer-Benchmark-Audit](https://github.com/AryanAditta/Enhancer-Benchmark-Audit) | Broader ML-evaluation research on benchmark overlap, grouped evaluation and assay transfer |
| [SenseStick-Navigation-Aid](https://github.com/AryanAditta/SenseStick-Navigation-Aid) | Prototype code and project materials associated with the published SenseStick assistive-system work |
| [Dual-Band-Patch-Antenna](https://github.com/AryanAditta/Dual-Band-Patch-Antenna) | CST-based dual-band antenna design and full-wave EM analysis |

## Selected Engineering Projects

[Dual-band patch antenna](https://github.com/AryanAditta/Dual-Band-Patch-Antenna) · [DC variable voltage source](https://github.com/AryanAditta/DC-Variable-Voltage-Source) · [Rechargeable power bank](https://github.com/AryanAditta/Rechargeable-Power-Bank-Circuit) · [FIR filter design](https://github.com/AryanAditta/FIR-Filter-Design) · [8086 calculator](https://github.com/AryanAditta/8086-Microprocessor-Calculator) · [Cricket ball tracking prototype](https://github.com/AryanAditta/Cricket-ball-tracker) · [Movie recommendation app](https://github.com/AryanAditta/Movie-Recommendation-App)

## Technical Toolkit

**RFIC / Circuit / EM**  
IHP SG13G2 · Qucs-S · ngspice · Xyce · KLayout · openEMS · Palace · CST Studio Suite · LTspice · Cadence Virtuoso · S-parameters · impedance matching · stability · noise analysis

**VLSI / EDA / RTL**  
Verilog · Yosys · ABC · OpenSTA · Nangate45 · SKY130 · ASAP7 · OpenROAD · Verilator · floorplanning · constraint handling · CP-SAT · simulated annealing

**Machine Learning / Scientific Computing**  
Python · C · C++ · MATLAB · NumPy · Pandas · Matplotlib · Streamlit · PyTorch · TensorFlow/Keras · scikit-learn · XGBoost · OpenCV · GNNs · CNNs · conformal prediction · Bayesian optimization · LLM agents

**Embedded Systems**  
Raspberry Pi · ESP32 · Arduino · emu8086

**Research Workflow**  
Git · LaTeX · Zotero · source/provenance tracking · grouped evaluation · prospective prediction freezes · reproducible experimentation

## Academic Snapshot

- **B.Sc. Engineering in Electronics and Communication Engineering**, KUET, 2022–2026 · 163 earned credits over eight terms
- **CGPA:** 3.71 / 4.00
- **Class Rank:** 5 / 60 *(Top 8.3%)*
- **Final four term GPAs:** 3.89, 4.00, 4.00, 3.88
- **Dean’s Awards:** 3rd and 4th Year
- **Technical Scholarship:** KUET, first three undergraduate years
- **President:** KUET Research Society, ECE, 2025–2026
- **General Secretary:** KUET Debating Society, 2023–2026
- **Organizing Secretary:** KUET Business and Entrepreneurship Club, 2024–2026
- **Professional experience:** Ulkasemi Campus Ambassador (Aug 2024–Sep 2025); WEGRO Data Analyst Intern (Mar–Jul 2025)

[Full academic profile and certifications](https://aryanaditta.github.io/academic/profile.html) · [Publications and manuscripts](https://aryanaditta.github.io/academic/publications.html) · [Research motivation and academic journey](https://aryanaditta.github.io/academic/about.html)

## Research Direction

My long-term interest is in research where **physical hardware understanding and computational design methods reinforce each other**: RF/mmWave IC realization, analog/RF design, physical design automation, early hardware-quality prediction and learning-assisted optimization with explicit engineering verification. I aim to contribute to semiconductor research in academia and to the development of semiconductor design and research capabilities in Bangladesh.
