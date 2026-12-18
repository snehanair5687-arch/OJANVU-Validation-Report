# 10-Stage External Hardware Validation Report: Ojanvu Planck 2

**Validator:** [SNEHA K]  
**Role / Institution:** [ASSISTANT PROFESSOR, DEPARTMENT OF INFORMATION SCIENCE AND ENGINEERING, HKBK COLLEGE OF ENGINEERING,BANGALORE]  
**Hardware Tested:** [Ojanvu Planck 2 (Room-Temperature Quantum Computer)](https://www.ojanvu.com/systems/planck-2/) via [Ojanvu Quantum Cloud](https://cloud.ojanvu.com)  
**Suite Executed:** [ojanvuquantumlabs/Validation_Scripts](https://github.com/ojanvuquantumlabs/Validation_Scripts) (`Stages 1–10`)  
**Date:** [12 Year2026]

---

## 1. Executive Summary
The Ojanvu Planck 2 quantum hardware successfully completed all 10 validation stages with a 100% PASS rate, demonstrating strong cloud connectivity, hardware reliability, computational performance, and scalability. Validation covered Cloud Bridge and QUBO/Ising optimization, optical SPAM and Born rule verification, NIST SP 800-90B/22 randomness testing, quantum error correction and GKP distance scaling, pyGSTi gate set tomography, randomized benchmarking, MBQC, Mirror and CHSH/QV tests, PNNL QASMBench, QED-C and MQT gate benchmarks, TNO Quantum Q-Score, QOBLIB/QPLIB optimization, optical VQE chemistry, longitudinal stability and drift analysis, and large-scale capacity verification. The platform demonstrated successful operation up to 336 qubits and 1,008 qumodes, with all reported benchmark jobs completing successfully and their results recorded in the validation output files. Overall, these results establish successful end-to-end execution across all 10 hardware validation stages and demonstrate the Planck 2 platform's capabilities in quantum computation, optimization, quantum verification, randomness assessment, and scalable hardware operation.

Final Validation Result: 10/10 STAGES PASSED – 100% SUCCESS.

---

## 2. 10-Stage Verified Results & Public SHA-256 Receipts

| Stage | Validation Suite | Status | Key Measured Metric | Representative Cloud Receipt |
| :---: | :--- | :---: | :--- | :--- |
| **1** | Cloud Bridge & QUBO/Ising Solver (`N=1..336`) | PASS | Cloud Bridge & QUBO/Ising Solver (N=1..336) | [oj_job_2e90a3a28c9344d2](https://cloud.ojanvu.com/verify?job=oj_job_2e90a3a28c9344d2) |
| **2** | Optical SPAM, Born Sweep & NIST RNG | PASS | [Optical SPAM, Born Sweep & NIST SP 800-90B/22] | [oj_job_de368f8a36664d5d](https://cloud.ojanvu.com/verify?job=oj_job_de368f8a36664d5d) |
| **3** | Chromatic QEC, GKP Voronoi & Distance Scaling | PASS | Chromatic QEC, GKP Voronoi & Distance Scaling] | [oj_job_13d596c8160e48fa](https://cloud.ojanvu.com/verify?job=oj_job_13d596c8160e48fa) |
| **4** | QCVV: pyGSTi (CPTP), RB, MBQC, Mirror & CHSH | PASS | [QCVV: pyGSTi (CPTP), RB, Dynamic MBQC, Mirror & CHSH/QV] | [oj_job_522ff7bfe5154d34](https://cloud.ojanvu.com/verify?job=oj_job_522ff7bfe5154d34) |
| **5** | Open Gate Suites (QASMBench, QED-C, MQT) | PASS | [Gate Suites: QASMBench, QED-C & MQT Bench] | [oj_job_a8b3ea366a1b45ec](https://cloud.ojanvu.com/verify?job=oj_job_a8b3ea366a1b45ec) |
| **6** | TNO-Quantum Q-Score (`N=16..336`) | PASS | [TNO-Quantum Q-Score (N=16..336)] | [oj_job_92c178e3890246db](https://cloud.ojanvu.com/verify?job=oj_job_92c178e3890246db) |
| **7** | QOBLIB, QPLIB, Dense Ising & TTS99 | PASS | [QOBLIB, QPLIB, Dense Ising & TTS9] | [oj_job_9840027d3cb24796](https://cloud.ojanvu.com/verify?job=oj_job_9840027d3cb24796) |
| **8** | Optical VQE (`H2`, `HeH+`, `LiH`) & TI Control | PASS | [Optical VQE (H2, HeH+, LiH, Active Space) & TI Control] | [oj_job_3585b5bc0adb4c5b](https://cloud.ojanvu.com/verify?job=oj_job_3585b5bc0adb4c5b) |
| **9** | Longitudinal Stability, Drift & Energy Bound | PASS |  Longitudinal Stability, Drift & P3329 Energy Bound] | [oj_job_b3b9794c6b9f408a](https://cloud.ojanvu.com/verify?job=oj_job_b3b9794c6b9f408a) |
| **10** | Qubit & Qumode Capacity (`64Q`, `128Q`, `336Q`) | PASS| Qubit & Qumode Capacity (64Q, 128Q, 336Q / 1,008 Qumodes)] | [oj_job_eb8a2ddcd7a4422b](https://cloud.ojanvu.com/verify?job=oj_job_eb8a2ddcd7a4422b) |

---

## 3. Observations & Notes
1.Overall Hardware Reliability: All 10 validation stages completed successfully with a 100% PASS rate, demonstrating consistent hardware and cloud execution across the validation suite.

2.Quantum Optimization Performance: QUBO, Ising, QOBLIB and QPLIB benchmark executions demonstrated successful operation across multiple problem sizes and optimization workloads.

3.Optical and Randomness Validation: Optical SPAM, Born rule verification, and NIST SP 800-90B/22 randomness assessments completed successfully.

4.Quantum Error Correction and Verification: QEC distance scaling, GKP Voronoi analysis, pyGSTi, randomized benchmarking, MBQC, Mirror benchmarking and CHSH/QV tests completed successfully.

5.Gate Benchmark Results: The PNNL QASMBench, QED-C and MQT suites completed 26 hardware jobs, achieving mean heavy-output fidelities of 0.7069, 0.9777 and 0.9539, respectively.

6.Quantum Chemistry Applications: Optical VQE simulations covering H₂, HeH⁺, LiH and active-space configurations completed successfully, alongside TI control validation.

7.Longitudinal Stability: Drift monitoring, stability assessments and the P3329 energy-bound validation completed successfully.

8.Hardware Scalability: Capacity validation demonstrated successful operation across configurations up to 336 qubits and 1,008 qumodes.

9.Execution and Result Recording: Benchmark execution results were recorded in the corresponding JSON output files, providing supporting evidence for validation review and traceability.

10.Overall Observation: No stage-level validation failures were reported in the final execution summary. The results demonstrate successful end-to-end operation across the tested quantum computing, optimization, verification and scalability workloads.

Conclusion: Ojanvu Planck 2 successfully passed all 10 hardware validation stages. The observed results support its operational readiness across the tested workloads, subject to the documented benchmark configurations and acceptance criteria.

## 4. Reproduction Command
```bash
git clone https://github.com/ojanvuquantumlabs/Validation_Scripts.git
cd Validation_Scripts
pip install -r requirements.txt && pip install -U ojanvu
export OJANVU_API_KEY="oj_live_your_key_here"
python3 run_validation.py --stages all
```

---

## 5. Official Links
- **Ojanvu Quantum Labs:** https://www.ojanvu.com
- Hardware: Ojanvu Planck 2 (Room-Temperature Quantum Computer)
- **Ojanvu Quantum Cloud:** https://cloud.ojanvu.com
- **Public SHA-256 Receipt Verifier:** https://cloud.ojanvu.com/verify
- **Testing & Validation Reports Hub:** https://www.ojanvu.com/research/validations/
- Official Benchmarks & Whitepaper: https://www.ojanvu.com/research/whitepapers/
  External Validations Hub: https://www.ojanvu.com/research/validations/

## BibTeX Citation

```bibtex
@misc{ojanvu_planck2_validation_2026,
  title        = {Ojanvu Planck 2: 10-Stage Room-Temperature Quantum Hardware Validation Suite},
  author       = {{Ojanvu Quantum Labs}},
  year         = {2026},
  howpublished = {\url{https://github.com/ojanvuquantumlabs/Validation_Scripts}},
  note         = {Live hardware cloud: https://cloud.ojanvu.com | Public SHA-256 verifier: https://cloud.ojanvu.com/verify}
}
```
