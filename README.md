## Bader Alissaei · VaultBytes

I build open-source tools for computing on encrypted data. Most of them use fully homomorphic encryption (FHE).
They check that the FHE code gives the correct answer. They calculate fairness metrics and explanations on encrypted
data. They sign audit evidence for a reviewer to check. I also publish post-quantum side-channel research. The company
behind this work is [VaultBytes Innovations Ltd](https://vaultbytes.com).

### Projects

Each project has its own README, licence and releases. Pick by the job you have.

**Test FHE code**

| Project | What it does | First run |
|---|---|---|
| [FHE Oracle](https://github.com/BAder82t/fhe-oracle-oss) | Searches for inputs where an encrypted program diverges from its plaintext reference, and turns them into reproducible tests. | `pip install fhe-oracle` |
| [fhe-attack-replay](https://github.com/BAder82t/fhe-attack-replay) | Replays published FHE attacks against your library and parameters, as a CI gate. Alpha. | `pip install fhe-attack-replay`, or the [GitHub Action](https://github.com/marketplace/actions/fhe-attack-replay) |
| [VaultBytes Verify](https://github.com/BAder82t/verify-action) | A GitHub Action that checks an FHE library computes the right answer, on every push. | Private pilot: a token is needed |

**Measure and explain models on encrypted data**

| Project | What it does | First run |
|---|---|---|
| [fairlearn-fhe](https://github.com/BAder82t/fairlearn-fhe) | Fairlearn metrics on encrypted predictions: swap the import, encrypt the predictions, keep the same metric calls. | `pip install fairlearn-fhe` |
| [regaudit-fhe](https://github.com/BAder82t/regaudit-fhe) | Signed, checkable evidence for AI audits, verified against keys the reviewer chose. | `pip install regaudit-fhe` |
| [BHDR](https://github.com/BAder82t/bhdr-encrypted-shap) | Kernel SHAP regression under CKKS: the reference kernel and its paper. | [paper](https://doi.org/10.5281/zenodo.19791788) |

**Run computations across organisations without sharing the data**

| Project | What it does | Status |
|---|---|---|
| [Encompute](https://github.com/BAder82t/Encompute) | A compiler and trust runtime for confidential AI: mark values secret in Python, run the program encrypted on a machine that never holds the key, and check the answer against plain Python. | Pre-1.0 |

**Security analysis anyone can recompute**

| Project | What it does | First run |
|---|---|---|
| [CyberMesh](https://github.com/BAder82t/CyberMesh) | Organisations verify each other's phishing and Certificate Transparency analysis by recomputing it. Research MVP in Rust. | one `cargo run`, no network or keys |

**Post-quantum side channels**

| Project | What it does | First run |
|---|---|---|
| [kem-cct-matrix](https://github.com/BAder82t/kem-cct-matrix) | Shows how clang's x86 cmov-converter turns PQClean's constant-time HQC-128 code into secret-dependent branches, with the evidence, dudect harnesses and a CI gate. | two `clang -S` commands |
| [PermNet-RM](https://github.com/BAder82t/PermNet-RM) | A branch-free Reed-Muller encoder for HQC. | [preprint](https://doi.org/10.5281/zenodo.19556200) |

The full list, with each licence, is in the [VaultBytes open-source index](https://github.com/BAder82t/vaultbytes-oss).

### Upstream

Merged:
[OpenFHE #1179](https://github.com/openfheorg/openfhe-development/pull/1179) (release CKKS scheme caches) and
[#1215](https://github.com/openfheorg/openfhe-development/pull/1215) (Emscripten out-of-memory in the CKKS tests);
[Microsoft SEAL #738](https://github.com/microsoft/SEAL/pull/738) (out-of-bounds read in C API header validation) and
[#741](https://github.com/microsoft/SEAL/pull/741) (benchmark warm-up);
[Fairlearn #1640](https://github.com/fairlearn/fairlearn/pull/1640) (version notes in `fairlearn.metrics`);
[Responsible AI Toolbox #2623](https://github.com/microsoft/responsible-ai-toolbox/pull/2623) (an encrypted
fairness-metrics notebook that uses fairlearn-fhe).

Reported:
[OpenFHE #1339](https://github.com/openfheorg/openfhe-development/issues/1339), `EvalMultMutable(a, a)` rescales
twice in CKKS, fixed in OpenFHE 1.6.0;
[liboqs #2402](https://github.com/open-quantum-safe/liboqs/issues/2402), the HQC-128 branch chain, gone after liboqs
moved to the newer HQC code;
[Lattigo #581](https://github.com/tuneinsight/lattigo/issues/581), scalar `AddNew`/`SubNew` return the default scale,
open and not yet confirmed by the maintainers.

### Papers

- *BHDR: BSGS-Hoisted Diagonal Regression for Non-Interactive Single-Server Kernel SHAP under CKKS.* Zenodo, 2026.
  [doi:10.5281/zenodo.19791788](https://doi.org/10.5281/zenodo.19791788)
- *PermNet-RM: Eliminating Side-Channel Leakage in HQC Reed-Muller Encoding via the GF(2) Zeta Transform.* Zenodo,
  2026. [doi:10.5281/zenodo.19556200](https://doi.org/10.5281/zenodo.19556200)
- ORCID [0009-0003-5312-383X](https://orcid.org/0009-0003-5312-383X)

### Working with VaultBytes

- Commercial licences where the AGPL does not fit: regaudit-fhe, BHDR.
- FHE precision assessments, integration and support.
- [CipherExplain](https://vaultbytes.com/cipherexplain.html): encrypted Kernel SHAP as a product; BHDR is one of its parts.

[vaultbytes.com](https://vaultbytes.com) · b@vaultbytes.com
