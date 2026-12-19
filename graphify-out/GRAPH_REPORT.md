# Graph Report - prismrr.github.io  (2026-12-18)

## Corpus Check
- Corpus is ~12,784 words - fits in a single context window. You may not need a graph.

## Summary
- 250 nodes · 492 edges · 16 communities (14 shown, 2 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 35 edges (avg confidence: 0.8)
- Token cost: 318,224 input · 0 output

## Community Hubs (Navigation)
- Formal Verification Toolchain
- Publications Page & Papers
- Site Config & i18n
- Research Areas & Home Page
- IoT Indoor Localization (INEXT)
- Gesture & Prosthesis ML
- AGE-GAN Face Aging
- Pneumonia X-ray CNN
- YOLO Fall Detection
- html5shiv Polyfill
- Lightbox Gallery JS
- USB Bootable Post

## God Nodes (most connected - your core abstractions)
1. `team.html (Team page)` - 36 edges
2. `docs.html (Publications page)` - 28 edges
3. `Herbert Oliveira Rocha` - 28 edges
4. `TCC: Geração de Invariantes de Programas Baseada em Templates para Verificação Eficiente de Programas C (2019)` - 22 edges
5. `TCC: Verificação de Propriedades de Gerenciamento de Memória de Programas C Baseado em Transformações de Código (2017)` - 22 edges
6. `TCC: AGE-GAN: Geração de imagens por previsão temporal para pessoas desaparecidas (2021)` - 21 edges
7. `TCC: Sistema Integrado de Monitoramento Climático na Amazônia com Tecnologias Abertas (2022)` - 19 edges
8. `TCC: Software de Apoio ao Diagnóstico de Pneumonia na Infância com CNN Profunda em Raio X (2021)` - 18 edges
9. `default layout` - 16 edges
10. `TCC: INEXT: Localização Indoor de Objetos com RFID (2019)` - 16 edges

## Surprising Connections (you probably didn't know these)
- `TCC: AGE-GAN: Geração de imagens por previsão temporal para pessoas desaparecidas (2021)` --references--> `Prof. Dr. Leandro Nelinho Balico (examiner)`  [EXTRACTED]
  docs.html → papers/tccs/TCC_2_Jo_Pinto.pdf
- `Map2Check (project)` --references--> `Bounded Model Checking (BMC)`  [EXTRACTED]
  index.html → papers/tccs/TCC_2_Rafael.pdf
- `Map2Check v7 (LLVM-based: Clang front-end, LLVM IR instrumentation, KLEE symbolic execution, memory-check library)` --implements--> `Map2Check (project)`  [EXTRACTED]
  papers/tccs/TCC_2_Rafael.pdf → index.html
- `Hand.io (project)` --references--> `MPU-6050 accelerometer/gyroscope (GY-521)`  [EXTRACTED]
  index.html → papers/tccs/TCC_2_Jo_Pinto.pdf
- `TCC: Detecção Inteligente de Quedas em Idosos: Abordagem Comparativa com Modelos YOLO (2023)` --references--> `Computer vision`  [EXTRACTED]
  docs.html → papers/tccs/tcc_2_Natalia_Almada.pdf

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Per-page pt-BR/en data binding via site.data[key][lang]** — claude_jekyll_polyglot_i18n, config, index, data_index, docs, data_docspage, team, data_team, plataformas, data_plataformas, structure_group, data_infra, includes_nav, data_menu [EXTRACTED 1.00]
- **Map2Check / k-induction C-program verification work** — map2check, docs_map2check_symbolic_execution_fuzzing, docs_map2check_llvm_klee, docs_depthk, docs_verification_refutation_k_induction, papers_tccs_tcc_2_rafael, papers_tccs_tcc_2_deluca [INFERRED 0.85]
- **Default layout shell: nav include + Turing quote + footer from menu.yml** — layouts_default, includes_nav, data_menu, license_linear_template [EXTRACTED 1.00]
- **Deluca invariant generation + verification pipeline** — crab_llvm, klee, map2check, papers_tccs_tcc_2_deluca_sat_program, z3_smt_solver, esbmc, papers_tccs_tcc_2_deluca_assume_instrumentation [EXTRACTED 1.00]
- **Hand.io sensing-to-action stack** — mpu_6050, esp8266, raspberry_pi_3, scikit_learn, gaussian_naive_bayes, papers_tccs_tcc_2_jo_pinto_finite_state_machine [EXTRACTED 1.00]
- **AGE-GAN face aging stack** — stylegan, interfacegan, ffhq, tensorflow, papers_tccs_tcc_2_joao_paulo_age_progression [INFERRED 0.85]
- **UFRR theses advised by Herbert Oliveira Rocha** — team_herbert_oliveira_rocha, papers_tccs_tcc_2_larissa, papers_tccs_tcc_2_rafael, papers_tccs_tcc_2_kevin [EXTRACTED 1.00]
- **Map2Check v7 LLVM verification toolchain** — papers_tccs_tcc_2_rafael_map2check_v7, clang, llvm, klee, papers_tccs_tcc_2_rafael_heaplog_tracker [EXTRACTED 1.00]
- **VHDL-to-C formal verification pipeline** — vhdl, vhd2vl, v2c, papers_tccs_tcc_2_kevin_assertion_instrumentation, esbmc, k_induction [EXTRACTED 1.00]
- **INEXT RFID tracking pipeline (tag -> RC522 -> Arduino/NodeMCU -> Node.js -> MongoDB)** — papers_tccs_tcc_2_luarkian_passive_rfid_tags, papers_tccs_tcc_2_luarkian_rc522_rfid_reader, arduino_nano, papers_tccs_tcc_2_luarkian_nodemcu, nodejs, mongodb [EXTRACTED 1.00]
- **Weather dashboard quality evaluation toolset** — papers_tccs_tcc_2_pedro_aleph_heurix, papers_tccs_tcc_2_pedro_aleph_apache_jmeter, papers_tccs_tcc_2_pedro_aleph_google_lighthouse, papers_tccs_tcc_2_pedro_aleph_sonarqube [EXTRACTED 1.00]
- **PRISM/UFRR theses advised by Herbert Oliveira Rocha** — team_herbert_oliveira_rocha, papers_tccs_tcc_2_luarkian, papers_tccs_tcc_2_pedro_aleph, papers_tccs_tcc_2_rodrigotavares, papers_tccs_tcc_2_natalia_almada [EXTRACTED 1.00]

## Communities (16 total, 2 thin omitted)

### Community 0 - "Formal Verification Toolchain"
Cohesion: 0.08
Nodes (45): Bounded Model Checking (BMC), CBMC, Clang C front-end, Crab-LLVM (abstract interpretation static analyzer), ESBMC (bounded model checker), InvGen invariant generator, k-induction, KLEE symbolic execution engine (+37 more)

### Community 1 - "Publications Page & Papers"
Cohesion: 0.09
Nodes (34): Automated Verification and Testing, docs.html (Publications page), DepthK: A k-Induction Verifier Based on Invariant Inference for C Programs (TACAS 2017), Liquid counter numbering of TCC entries, Map2Check using LLVM and KLEE (TACAS 2018), Map2Check: Using Symbolic Execution and Fuzzing (TACAS 2020), Question recommender for Online Judges with NLP/ML (PIC 2020), TCC: Plan-Prev - stock buy/sell recommendation system (2019, no PDF) (+26 more)

### Community 2 - "Site Config & i18n"
Cohesion: 0.08
Nodes (22): Blog index page, Gallery/thumbnail pairing convention, jekyll-polyglot i18n (pt-BR + en), Rule: never cite the assistant / no AI attribution, Subagent policy (scout / reviewer / builder), Laboratório Maloca das iCoisas (CIT/UFRR), Jekyll CI workflow (jekyll.yml), Build in jekyll/builder Docker and force-push _site to gh-pages (+14 more)

### Community 3 - "Research Areas & Home Page"
Cohesion: 0.11
Nodes (31): PRISM research group (Optimized and Safe Embedded Systems), Cyber-Physical Systems (CPS, Digital Twins), Decision Systems in Applied Engineering, Smart Embedded Systems (TinyML, Edge AI), Kraken Tracker - autonomous fish tracking robot (PIC 2019), ESP8266 Wi-Fi module, Inception pretrained CNN (ImageNet), index.html (Home page) (+23 more)

### Community 4 - "IoT Indoor Localization (INEXT)"
Cohesion: 0.12
Nodes (29): Arduino Nano, MongoDB, Node.js, TCC: INEXT: Localização Indoor de Objetos com RFID (2019), Indoor localization, INEXT system (RFID asset tracking web system), Room inventory generation, LANDMARC algorithm (+21 more)

### Community 5 - "Gesture & Prosthesis ML"
Cohesion: 0.25
Nodes (15): Gaussian Naive Bayes classifier (81.1% CV accuracy, best of KNN/CART/SVM/AdaBoost/RF/ExtraTrees), AutomailX (project), MPU-6050 accelerometer/gyroscope (GY-521), TCC: AUTOMAIL-X: Simulador de Prótese Robótica Autônoma Baseado em Previsão de Movimentos (2019), Extra-Trees classifier, SparkFun 2.2 flex sensor (Spectra Symbol), Knee brace prototype with Arduino Nano + sensors (serial over USB), Linear Discriminant Analysis (LDA) (+7 more)

### Community 6 - "AGE-GAN Face Aging"
Cohesion: 0.21
Nodes (14): CelebA-HQ dataset, FFHQ face dataset, FID (Frechet Inception Distance), Generative Adversarial Networks (GANs), IMDB-Wiki dataset, InterFaceGAN (latent-space attribute editing), Slides: AGE-GAN, TCC: AGE-GAN: Geração de imagens por previsão temporal para pessoas desaparecidas (2021) (+6 more)

### Community 7 - "Pneumonia X-ray CNN"
Cohesion: 0.24
Nodes (14): Chest X-Ray Images (Pneumonia) dataset - Mooney 2018, Kaggle (5,863 images, NORMAL/PNEUMONIA), Convolutional Neural Network (CNN), Flask web framework, Google Colab, Keras, Slides: Software de Apoio ao Diagnóstico de Pneumonia na Infância co, TCC: Software de Apoio ao Diagnóstico de Pneumonia na Infância com CNN Profunda em Raio X (2021), Pneumonia classifier results: precision 75%, accuracy 79%, recall 99% (+6 more)

### Community 8 - "YOLO Fall Detection"
Cohesion: 0.25
Nodes (14): Computer vision, Object restriction violation e-mail notification, TCC: Detecção Inteligente de Quedas em Idosos: Abordagem Comparativa com Modelos YOLO (2023), Authored fall dataset (frames from public videos of elderly), Defense committee: Marcelle Urquiza, Thais Oliveira Almeida, Marcelo Henklain, Fall Detection - Eldercare Robot dataset (Elwaly & Ibrahim, 2023), Video-based elderly fall detection with Telegram alert, Grad-CAM interpretability (+6 more)

### Community 9 - "html5shiv Polyfill"
Cohesion: 0.67
Nodes (5): i(), m(), p(), q(), t()

## Knowledge Gaps
- **37 isolated node(s):** `Jekyll CI workflow (jekyll.yml)`, `post layout`, `Post: USB bootable (empty)`, `Bruno César Barreto de Figueirêdo`, `Francisco Diego Martins Nobre` (+32 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `docs.html (Publications page)` connect `Publications Page & Papers` to `Formal Verification Toolchain`, `Site Config & i18n`, `Research Areas & Home Page`, `IoT Indoor Localization (INEXT)`, `Gesture & Prosthesis ML`, `AGE-GAN Face Aging`, `Pneumonia X-ray CNN`, `YOLO Fall Detection`?**
  _High betweenness centrality (0.249) - this node is a cross-community bridge._
- **Why does `Herbert Oliveira Rocha` connect `Publications Page & Papers` to `Formal Verification Toolchain`, `Research Areas & Home Page`, `IoT Indoor Localization (INEXT)`, `Gesture & Prosthesis ML`, `AGE-GAN Face Aging`, `Pneumonia X-ray CNN`, `YOLO Fall Detection`?**
  _High betweenness centrality (0.210) - this node is a cross-community bridge._
- **Why does `team.html (Team page)` connect `Publications Page & Papers` to `Formal Verification Toolchain`, `Site Config & i18n`, `Research Areas & Home Page`, `IoT Indoor Localization (INEXT)`, `Gesture & Prosthesis ML`, `AGE-GAN Face Aging`, `Pneumonia X-ray CNN`, `YOLO Fall Detection`?**
  _High betweenness centrality (0.154) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `TCC: Geração de Invariantes de Programas Baseada em Templates para Verificação Eficiente de Programas C (2019)` (e.g. with `Slides: Geração de Invariantes de Programas Baseada em Templates par` and `DepthK: A k-Induction Verifier Based on Invariant Inference for C Programs (TACAS 2017)`) actually correct?**
  _`TCC: Geração de Invariantes de Programas Baseada em Templates para Verificação Eficiente de Programas C (2019)` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Are the 2 inferred relationships involving `TCC: Verificação de Propriedades de Gerenciamento de Memória de Programas C Baseado em Transformações de Código (2017)` (e.g. with `Map2Check (project)` and `TCC: Verificação Formal de Circuitos Lógicos Baseados em Transformação de Código com BMC (2019)`) actually correct?**
  _`TCC: Verificação de Propriedades de Gerenciamento de Memória de Programas C Baseado em Transformações de Código (2017)` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Jekyll CI workflow (jekyll.yml)`, `post layout`, `Post: USB bootable (empty)` to the rest of the system?**
  _37 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Formal Verification Toolchain` be split into smaller, more focused modules?**
  _Cohesion score 0.07575757575757576 - nodes in this community are weakly interconnected._