# Abdelrahman Ellithy (عبدالرحمن الليثى)

**Lead Software Development Engineer in Test (SDET) & AI Test Architect**

![Profile Views](https://komarev.com/ghpvc/?username=Abdelrhman-Ellithy-Ellithium&style=flat-square&color=blue)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abdelrahman_Ellithy-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/AbdelrahmanEllithy/)
[![Maven Central](https://img.shields.io/badge/Maven_Central-Ellithium-C71A36?style=flat-square&logo=apachemaven)](https://github.com/Abdelrhman-Ellithy/Ellithium)
[![JOEMS Publication](https://img.shields.io/badge/JOEMS_2026-Numerical_Optimization-2EA44F?style=flat-square)](https://doi.org/10.21608/joems.2026.440115.1078)

---

## Executive Summary

- **Core Focus:** Egyptian Lead SDET and AI Test Architect based in Riyadh, Saudi Arabia, specializing in **Test Automation, Enterprise Quality Architecture, RAG/AI Systems, DevOps, and Embedded Systems**.

- **Enterprise Scale:** Served as Principal SDET at **Norconsult Telematics**, governing automation and JMeter performance architecture across **24+ national-scale sub-projects** for **Saudi Principal Buyer (SPB) / Saudi Aramco & SEC, STC (Bonya & JISOW), Tahakom (TFM), Center 3, and Ooredoo Oman**; previously Senior SDET at **Sure Global Technology** (National Development Fund & SCISP) and **Bevatel**.

- **Global Technical Instruction:** Trained **1,160+ software engineers across 81+ countries** in ISTQB, Test Automation Architecture, API/DB Testing, CI/CD, Jenkins, and Embedded C/ARM Systems.

---

## Flagship Open-Source Systems & AI Architecture

### [Ellithium](https://github.com/Abdelrhman-Ellithy/Ellithium) - Unified AI-Powered Test Automation Framework
*Officially recommended within the **Selenium Ecosystem** and published on **Maven Central**.*

- **Multi-Platform & Database Core:** Unified automation engine for **Web, Mobile (Appium), API (REST Assured), and SQL/NoSQL Databases**, supporting BDD/Non-BDD execution, parallel cross-browser runs, Allure/Log4j2 telemetry, CI/CD gates (Jenkins, GitHub Actions, Azure DevOps), and cloud grids (BrowserStack, LambdaTest, Sauce Labs).

- **3-Tier Cascaded AI Self-Healing Engine:** Autonomous locator recovery pipeline combining **Tier 1** deterministic DOM heuristics, **Tier 2** a custom fine-tuned **32MB local embedded ONNX model**, and **Tier 3** LLM fallback across major LLM providers and local endpoints.

- **Smart Codegen & Live Execution Assistant:** Records browser interactions to generate clean Page Object Models (POM), adapts running sessions via natural language, and synthesizes automated BDD/TestNG scripts directly from manual test cases.

### [iTestFlow-Agent](https://github.com/iTestFlow/iTestFlow-Agent) - Local Hybrid RAG & QA Orchestration
*Core AI Systems Architect overhauling retrieval infrastructure for AI-driven Requirements Analysis, Test Case Design, Gap Analysis, and Effort Estimation.*

- **Hybrid Search & Reranking Pipeline:** Resolved 28 production issues (`PR #44`) by engineering a local hybrid retrieval engine combining **PostgreSQL FTS**, **trigram matching**, and a **137MB ONNX bi-encoder** fused via **Reciprocal Rank Fusion (RRF)** alongside a **23MB cross-encoder reranker** and a domain relationship graph.

- **RAG Benchmarking & Ingestion Optimization:** Built an end-to-end **Recall@K / MRR evaluation suite**, accelerated vector ingestion by **3.8x**, and resolved a critical indexing defect that previously silenced 82% of indexed context.

### Open-Source Ecosystem Contributions

- **[SeleniumHQ/selenium](https://github.com/SeleniumHQ/selenium)** — Contributor ([PR #18369](https://github.com/SeleniumHQ/selenium/pull/18369) | [Commits](https://github.com/SeleniumHQ/selenium/commits/trunk/?author=Abdelrhman-Ellithy)):
  - **Kubernetes Dynamic Grid:** Fixed issue `#18304` by decoupling `LocalNode` session inactivity timeouts from Kubernetes monotonic `activeDeadlineSeconds`, preventing premature Pod termination (`DeadlineExceeded`) while preserving operator Job template limits; credited in the **Selenium v4.26 documentation release**.

- **[appium/java-client](https://github.com/appium/java-client)** — Contributor ([PR #2507](https://github.com/appium/java-client/pull/2507), [PR #2510](https://github.com/appium/java-client/pull/2510) | [Commits](https://github.com/appium/java-client/commits/master/?author=Abdelrhman-Ellithy)):
  - **JDK HTTP & WebSocket Engine (`PR #2507`):** Fixed ignored `wsTimeout` in v11's `JdkHttpClient`, enforcing a single deterministic handshake timer and eliminating dual-timer races.
  - **Selenium Bridge & Session Lifecycle (`PR #2510`):** Propagated HTTP version configuration to Selenium `ClientConfig` and synchronized single-`DELETE` `quit()` state across bridged drivers with BiDi cleanup.

- **SHAFT_ENGINE:** Open-source contributor to the unified test automation ecosystem.

---

## Research, Publications & Cross-Language Libraries

### Numerical Root-Finding Algorithms & [HybridRoots](https://github.com/Abdelrhman-Ellithy/hybridroots)

- **Peer-Reviewed Single-Author Paper:** Solo author of *"Four New Multi-Phase Hybrid Bracketing Algorithms for Numerical Root Finding"* in the **Journal of the Egyptian Mathematical Society (JOEMS, 2026)** ([Full Paper](https://joems.journals.ekb.eg/article_498939.html) | [DOI: 10.21608/joems.2026.440115.1078](https://doi.org/10.21608/joems.2026.440115.1078)).

- **Empirical Performance & Multi-Language Deployment:** Evaluated across 48 ill-conditioned and engineering benchmark problems, `Opt.BFMS` achieved **2.79 average iterations** and won **47.9% of cases** over Brent and QIR. Implemented and published across **9 languages** (**Java, Python, Rust, C/C++, C#/.NET, JS/TS, PHP**) with **4,144+ package downloads**.

### Computer Vision & Deep Learning

- **Ready Tensor AI Publisher:** Recognized with the **AI Publisher Badge** ([Profile](https://app.readytensor.ai/users/abdelrahmanellithy)) for publishing [Plant Disease Classification using CNN](https://app.readytensor.ai/publications/UIRyRuGKhA0t) ([Source Code](https://github.com/Abdelrhman-Ellithy/Plant-Disease-CNN-Deep-Learning)).

---

## Technical Stack

| Category | Stack & Tools |
| :--- | :--- |
| **Programming Languages** | Java • Python • C++ • C • Embedded C • C# • .NET • Rust • TypeScript • JavaScript • SQL • Verilog |
| **QA & Test Architecture** | Test Automation • Performance & Load Testing • API Testing • SQL/NoSQL DB Testing • Shift-Left STLC • BDD/TDD • RPA |
| **Test Frameworks & Tools** | Ellithium • Selenium WebDriver/Grid • Appium • Playwright • Cypress • REST Assured • JMeter • Cucumber • TestNG • JUnit • xUnit.net • Robot Framework • Postman • Newman |
| **AI, RAG & Computer Vision** | PyTorch • TensorFlow • ONNX Runtime • RAG • Hybrid Search (RRF / FTS / Vector) • Cross-Encoder Reranking • YOLOv11 • Transformers • BERT • OpenCV • Scikit-Learn |
| **DevOps, Cloud & ALM** | Azure DevOps • AWS • Docker • Jenkins • GitHub Actions • GitLab CI/CD • Bitbucket Pipelines • Maven • Linux • Bash • Jira • Zephyr |
| **Embedded Systems & IoT** | ARM Cortex • STM32 • ESP32 • AVR • RTOS • FreeRTOS • Serial/UART Communication • Hardware-in-the-Loop (HIL) |
| **Data, GUI & Low-Code** | NumPy • Pandas • CustomTkinter • Tkinter • UiPath • OutSystems |

---

## Professional Experience

- **Senior SDET (Principal / Shared Architect)** — *Norconsult Telematics* (Riyadh, KSA)  
  Governing automation and performance QA across Saudi Principal Buyer (SPB) / Saudi Aramco & SEC, STC, Tahakom, Center 3, and Ooredoo Oman.

- **Senior SDET** — *Sure Global Technology* (KSA)  
  Led enterprise test architecture and Azure DevOps integration for National Development Fund (NDF) and SCISP initiatives.

- **Full-Stack Computer Vision & Embedded Systems Engineer** — *Oriental Weavers "El-Nasagon El-Sharkion"* (Project-Based)  
  Engineered an industrial YOLOv11 segmentation and ESP32 load-cell defect inspection system with SAP/UiPath integration.

- **Senior Test Automation Engineer & Test Automation Engineer** — *Bevatel*  
  Scaled 1,000+ E2E/API suites, parallelized VoIP CI/CD pipelines, and led zero-downtime AWS-to-GCP cloud migration.

- **Technical Instructor (Part-Time)** — *Udemy & Software Institute*  
  Delivered 4+ engineering courses including [Master Ellithium: Unified Test Automation Framework](https://www.udemy.com/course/master-ellithium-unified-test-automation-framework/?couponCode=ELLITHIUM-2.0.1).

- **Software Test Engineer (Intern)** — *Cegedim Egypt*  
  Built GDPR-compliant UI/API/DB automation and BDD suites with the Franco-Egyptian Smart RX team.

- **Test Automation Engineer** — *Appy Innovate KSA*  
  Automated mobile E-Invoice workflows (Appium + Ellithium) and executed security/architecture testing on El Wasta ERP.

---

## Education

- **Master of Science (M.Sc.) in Artificial Intelligence (In Progress)** — *Benha University, Faculty of Computers and Artificial Intelligence*
  - **Thesis:** *An Efficient, Cost-Aware Tiered Architecture for Self-Healing UI Test Locators in Web Test Automation.*

- **Bachelor of Science (B.Sc.) in Computer Science and Artificial Intelligence** — *Benha University, Faculty of Computers and Artificial Intelligence*
  - **Academic Standing:** CGPA **3.43 / 4.0** — **Graduated 5th in Class** (Ranked **1st** in 3rd Year).
  - **Graduation Project (Grade: A+):** *EEG-Based Brain-Computer Interface & 4-DOF Robotic Arm* — Captured and preprocessed EEG neural signals via DSP and ML motor-imagery classification to actuate a custom 4-DOF robotic arm using Embedded C drivers.
  - **Athletics:** 2x University 200m/400m Gold Medalist | Former 100m/200m University Athletics Team Sprinter.

---

## Certifications & Competitive Honors

- **ISTQB® Certified Tester — Advanced Level Test Automation Engineer (CTAL-TAE)** (`251105004`)
- **ISTQB® Certified Tester — Mobile Application Testing (CT-MAT)** (`251007008`)
- **ISTQB® Certified Tester — Foundation Level (CTFL)** (`240429300`)
- **AWS Academy Cloud Architecting Certified** ([Verify Badge](https://www.credly.com/badges/df787d09-9718-479a-ac35-b2e32f697e5/))
- **ECPC Contestant (69th Place) | ICPC Pathway**
- **CompTIA–NASBA DevOps Foundations**
- **Java Test Automation Path | Test Automation University (TAU)**

---

## Connect With Me

- **LinkedIn:** [linkedin.com/in/AbdelrahmanEllithy](https://www.linkedin.com/in/AbdelrahmanEllithy/)
- **Email:** `abdelrahman.ellithy.eg@gmail.com`
