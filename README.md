<div align="center">

# HACKER HOUSE GOA '26

### OPEN TRIAL · TASK #3

# FACE IDENTIFICATION & BLOCKCHAIN VERIFICATION

**FACE → DISCOVERY → PROOF**

[![HH Goa](https://img.shields.io/badge/HACKER%20HOUSE-GOA%20'26-0B6B3A?style=for-the-badge&labelColor=FFE500)](https://hhgoa.com/)
[![Open Trial](https://img.shields.io/badge/OPEN%20TRIAL-TASK%20%233-FF2A8A?style=for-the-badge)](https://hhgoa.com/)
[![Python](https://img.shields.io/badge/PYTHON-3.10%2B-0B6B3A?style=for-the-badge&logo=python&logoColor=FFE500)](https://www.python.org/)
[![Blockchain](https://img.shields.io/badge/BLOCKCHAIN-ETHEREUM%20SEPOLIA-FF2A8A?style=for-the-badge&logo=ethereum&logoColor=F7F0D0)](https://sepolia.etherscan.io/)

</div>

---

> **HACKER HOUSE GOA 2026 · OPEN TRIAL**  
> Task #3 turns a face scan into a discoverable source and then anchors the discovered data into a verifiable blockchain record.

---

## 01 · THE BRIEF

Task #3 asks for an end-to-end pipeline that takes a face scan, finds matching content on the web/social media, creates a blockchain record, and demonstrates re-verification against that record.

### THE PIPELINE

```text
FACE SCAN
   ↓
FACE IDENTIFICATION
   ↓
REAL WEB / SOCIAL SEARCH
   ↓
MATCHING RESULT
   ↓
CANONICAL DATA
   ↓
SHA-256 FINGERPRINT
   ↓
ETHEREUM SEPOLIA
   ↓
READ-BACK VERIFICATION
   ↓
TAMPER TEST
```

---

## 02 · WHAT I BUILT

This repository implements the pipeline as a Python-based CLI workflow.

### PHASE 1 · FACE IDENTIFICATION

**DeepFace + FaceNet + RetinaFace**

- Loads and validates the input image.
- Detects a face with RetinaFace.
- Generates a FaceNet embedding.
- Saves a cropped face.
- Saves an annotated image.
- Generates a SHA-256 hash of the embedding.
- Handles missing, unreadable, and face-less images.

```text
INPUT IMAGE
    ↓
RETINAFACE
    ↓
FACE DETECTED
    ↓
FACENET EMBEDDING
    ↓
FACE HASH
```

---

### PHASE 2 · GENUINE REVERSE SEARCH

**SerpApi + Google Lens**

The cropped face is sent to a real runtime reverse-image search.

There is **no hardcoded matching URL**.

```text
FACE CROP
   ↓
SERPAPI
   ↓
GOOGLE LENS
   ↓
VISUAL MATCHES
   ↓
SOCIAL / WEB CLASSIFICATION
   ↓
BEST AVAILABLE RESULT
```

The implementation collects visual matches, classifies social-media domains, prefers a social result when available, and otherwise uses a valid web result.

A reverse-image match is treated as **visual/source evidence**, not as proof of a person's real-world identity.

---

### PHASE 3 · ON-CHAIN RECORD

**Ethereum Sepolia**

The selected result is reduced to canonical fields:

```json
{
  "url": "...",
  "title": "...",
  "source": "..."
}
```

The fields are serialized deterministically and hashed with **SHA-256**.

The fingerprint is then stored through the Solidity `Verifier` contract on Ethereum Sepolia.

The on-chain record contains:

- Identifier
- Source URL
- Data hash
- Timestamp
- Submitter address

The full image is **not** stored on-chain.

---

### PHASE 4 · READ-BACK + TAMPER TEST

The persisted canonical artifact is loaded and hashed again.

```text
LOCAL RECORD
     ↓
RECOMPUTE SHA-256
     ↓
READ ON-CHAIN HASH
     ↓
COMPARE
     ↓
VERIFIED / NOT VERIFIED
```

A separate in-memory copy is then modified by changing the title.

```text
ORIGINAL DATA
     ↓
HASH MATCHES CHAIN
     ↓
VERIFIED

TAMPERED COPY
     ↓
HASH CHANGES
     ↓
NOT VERIFIED

BLOCKCHAIN
     ↓
UNCHANGED
```

No tampered value is written to the blockchain.

---

## 03 · THE TRUST MODEL

The key design choice is separating **discovery** from **verification**.

| LAYER | PURPOSE | EVIDENCE |
|---|---|---|
| Face processing | Create a reproducible face representation | Embedding + face hash |
| Web search | Discover external matching content | Runtime Google Lens result |
| Canonicalization | Define the exact data being verified | URL + title + source |
| SHA-256 | Create deterministic fingerprint | Data hash |
| Blockchain | Anchor the fingerprint | Ethereum Sepolia record |
| Read-back | Re-check the original data | Hash comparison |
| Tamper test | Demonstrate integrity failure | Modified in-memory copy |

> **DISCOVERY ≠ PROOF**  
> The search step discovers a possible source. The blockchain step anchors a fingerprint of the canonical record so it can be checked later.

---

## 04 · ARCHITECTURE

```text
                    ┌──────────────────┐
                    │    INPUT IMAGE   │
                    └────────┬─────────┘
                             │
                             ▼
              ┌──────────────────────────┐
              │ DeepFace / FaceNet       │
              │ RetinaFace Detection     │
              └────────────┬─────────────┘
                           │
                    FACE EMBEDDING
                           │
                           ▼
              ┌──────────────────────────┐
              │ SerpApi / Google Lens    │
              │ Genuine Runtime Search   │
              └────────────┬─────────────┘
                           │
                     MATCHING RESULT
                           │
                           ▼
              ┌──────────────────────────┐
              │ Canonicalize             │
              │ URL / Title / Source     │
              └────────────┬─────────────┘
                           │
                         SHA-256
                           │
                           ▼
              ┌──────────────────────────┐
              │ Ethereum Sepolia         │
              │ Verifier.sol             │
              └────────────┬─────────────┘
                           │
                     READ-BACK RECORD
                           │
                           ▼
              ┌──────────────────────────┐
              │ VERIFY + TAMPER TEST     │
              └──────────────────────────┘
```

---

## 05 · TECH STACK

| TECHNOLOGY | ROLE |
|---|---|
| **Python 3.10+** | Pipeline and CLI |
| **DeepFace** | Face processing |
| **FaceNet** | Face embeddings |
| **RetinaFace** | Face detection |
| **OpenCV / Pillow** | Image processing |
| **SerpApi / Google Lens** | Genuine reverse-image search |
| **Web3.py** | Ethereum interaction |
| **Solidity 0.8.x** | Verification contract |
| **py-solc-x** | Contract compilation |
| **Ethereum Sepolia** | Public testnet record |

---

## 06 · PROJECT STRUCTURE

```text
task-3/
├── blockchain.py          # Hashing + Sepolia interaction
├── face_module.py         # Face detection + encoding
├── reverse_search.py      # Google Lens reverse search
├── run_phase3.py          # On-chain record creation
├── run_phase4.py          # Verification + tamper test
├── demo.py                # Judge-friendly integration entry point
│
├── contracts/
│   └── Verifier.sol       # Minimal verification contract
│
├── test_images/           # Demo / negative-test images
├── requirements.txt
├── .env.example
└── README.md
```

Runtime artifacts under `output/` are intentionally ignored by Git.

---

## 07 · RUN THE PIPELINE

### CLONE

```powershell
git clone https://github.com/codebynv/task-3.git
cd task-3
```

### ENVIRONMENT

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### CONFIGURE

Create `.env` from `.env.example`:

```text
SERPAPI_API_KEY=
SEPOLIA_RPC_URL=
PRIVATE_KEY=
CONTRACT_ADDRESS=
```

Keep credentials out of Git.

### LIVE RUN

```powershell
python demo.py test_images/einstein.jpg
```

This runs the reverse search and creates a real Sepolia transaction.

### READ-ONLY VERIFICATION

```powershell
python demo.py --verify-only test_images/einstein.jpg
```

This mode reads the saved record and performs verification/tamper testing without another search or blockchain transaction.

---

## 08 · DEMO OUTPUT

A successful verification stage follows this structure:

```text
PHASE 4 - BLOCKCHAIN VERIFICATION

Blockchain:
Ethereum Sepolia
Chain ID: 11155111

TEST 1 - ORIGINAL DATA
Result: VERIFIED

TEST 2 - TAMPERED DATA
Result: TAMPERED / NOT VERIFIED

Blockchain Modified During Phase 4: NO
Phase 4: PASS
```

Runtime URLs, hashes, transaction hashes, block numbers and contract addresses vary by run.

---

## 09 · HH GOA VISUAL LANGUAGE

The HH Goa treatment is carried through the entire README, not only the header.

### OPEN-TRIAL / EVENT-PASS LANGUAGE

- **Goa green** → structure
- **Electric yellow** → primary event accent
- **Hot pink** → task and contrast accents
- **Cream** → softer typography/surfaces
- Bold uppercase labels
- Numbered trial sections
- Compact metadata tables
- Task callouts
- Arrow-based pipeline diagrams
- Poster / event-pass hierarchy

### THE CORE IDEA

```text
FACE
 ↓
DISCOVER
 ↓
FINGERPRINT
 ↓
ANCHOR
 ↓
VERIFY
```

---

## 10 · SECURITY & LIMITATIONS

- Google Lens / SerpApi results are external and can change between searches.
- Visual similarity does not prove real-world identity, ownership, authorship, or authenticity.
- The contract stores a URL and fingerprint; it does not validate the external page itself.
- Ethereum Sepolia is a public testnet; transactions are publicly visible and irreversible.
- The complete source image is not written to the blockchain.
- API keys, private keys, RPC credentials and seed phrases must never be committed.
- Local artifacts and generated outputs are kept outside tracked source where configured.

---

## 11 · OPEN TRIAL SUBMISSION

**TASK #3 · FACE IDENTIFICATION & BLOCKCHAIN VERIFICATION**

| | |
|---|---|
| **STATUS** | SHIPPED |
| **REPOSITORY** | [github.com/codebynv/task-3](https://github.com/codebynv/task-3) |
| **STAGE** | Open Trials |
| **NETWORK** | Ethereum Sepolia |
| **PIPELINE** | Face → Search → Hash → Chain → Verify |

The selection framework describes **Proof of building**, **Task performance**, **Clear thinking**, and **Drive to be there** as selection signals. fileciteturn43file3

---

> ### BUILD · SHIP · LAUNCH
>
> **HACKER HOUSE GOA '26**  
> Goa, India · 28–31 October 2026
>
> [hhgoa.com](https://hhgoa.com/) · [@codebynv](https://github.com/codebynv)

<div align="center">

**TASK #3 · FACE → DISCOVERY → PROOF**

</div>

## Reproducibility and safe verification

For a repeatable verification run, preserve the boundary between discovery and integrity checking:

- Use the same canonical fields and deterministic serialization when calculating the SHA-256 fingerprint.
- Persist the canonical record used for the original hash so a later check can reproduce it.
- Read the stored fingerprint back from the test network and compare it with the locally recomputed value.
- Perform tamper tests on a copy of the record; do not overwrite the original evidence or submit the altered copy as a replacement.
- Treat reverse-image matches as candidate source references only. They do not establish a person's identity, ownership, or authorization.

## Reproducible verification run

A verification run should be repeatable from the persisted canonical record:

- Keep the canonical URL, title, and source fields consistent before serialization.
- Recompute the SHA-256 fingerprint from the stored record.
- Read the recorded fingerprint from the test network and compare the values.
- Run the tamper test against a separate copy so the original record remains unchanged.
- Describe reverse-image matches as candidate sources, not proof of identity or ownership.

## Evidence handling and credential hygiene

The pipeline processes face images and external search results, so keep demonstration evidence controlled:

- Use consented test images and avoid publishing identifiable images or generated face artifacts unnecessarily.
- Keep API keys, RPC endpoints containing credentials, private keys, and local environment files out of commits.
- Store only the minimum canonical metadata needed for the integrity demonstration.
- Verify that logs and screenshots do not expose secrets or unrelated personal information.
- When sharing a result, distinguish a matching search result from verified identity; the blockchain record proves integrity of the stored fingerprint, not the truth of the source claim.

## Face-processing test matrix

For a repeatable demonstration, cover more than one successful input:

- A clear image containing one face should follow the normal detection and embedding path.
- An image with no detectable face should stop before reverse search and blockchain submission.
- An unreadable or unsupported file should produce a controlled input error.
- Multiple detected faces should follow the documented selection rule rather than silently choosing an arbitrary result.
- Re-run verification against the saved canonical record without creating a new on-chain transaction.

Use only images that are appropriate and authorized for the demonstration.

## Image processing reproducibility

Record the input image dimensions, preprocessing steps, parameter values, and output dimensions for each experiment. Reuse the same sample inputs when comparing changes so visual differences can be attributed to the processing step being tested.

## Integrity verification checks

For a stored fingerprint, verify that the original file reproduces the same digest and that a modified file produces a different digest. Keep the canonicalization and hashing steps documented so verification is repeatable across runs.

## External service failure handling

Test the pipeline when an external lookup or RPC service is unavailable, slow, or returns malformed data. Preserve the local evidence already collected, return a clear failure state, and avoid recording an incomplete operation as verified.

## Face-match threshold evaluation notes

Evaluate matching behavior with a documented threshold rather than relying on a single example:

- Keep genuine-match and non-match examples separate during evaluation.
- Record the threshold used for each experiment.
- Inspect borderline scores instead of treating every score as equally certain.
- Track false acceptance and false rejection cases separately.
- Avoid presenting a similarity score as proof of identity by itself.
- Preserve enough evaluation context to reproduce comparisons without exposing unnecessary personal data.

## Verification record lifecycle

Treat a verification result as a record with a clear lifecycle:

- Store the reference to the evidence used for the verification attempt.
- Distinguish pending, completed, rejected, and unavailable outcomes.
- Preserve the time and method associated with a result.
- Make repeated checks traceable without overwriting earlier outcomes.
- Ensure a failed external confirmation is not displayed as a successful verification.
- Provide a clear reason when a reviewer must inspect the result manually.


## Image Input Normalization

Keep image preprocessing consistent between development, evaluation, and production paths. Validate file type and dimensions, normalize orientation, and handle unsupported or corrupted inputs with a clear error. Record the preprocessing assumptions alongside evaluation results so model behavior can be reproduced.


## Threshold Calibration Record

Evaluate the selected decision threshold against a held-out validation set rather than choosing it from training performance. Report the precision-recall trade-off and inspect false positives and false negatives at the chosen threshold. Keep the threshold selection rationale with the evaluation so later comparisons use the same basis.


## Reproducible Dataset Splits

Use a recorded random seed and a consistent split strategy so evaluation can be repeated. Keep related samples together when grouping matters, preserve class proportions when appropriate, and prevent records from appearing across training and validation partitions. Store split metadata with the experiment results.


## Inference Input Contract

Define the exact input fields, types, shapes, and preprocessing expectations accepted by the inference path. Reject malformed or unsupported inputs with actionable errors, and keep training-time and inference-time transformations aligned. Version the contract when a change could affect existing callers and test representative valid and invalid payloads.


## Confidence Calibration Review

Check whether predicted confidence values correspond to observed correctness on held-out data. Use a suitable calibration summary or plot, compare calibration before and after any adjustment, and keep the evaluation split separate from training. Document how confidence should be interpreted by downstream users.


## Evaluation Threshold Monitoring

Track the chosen decision threshold and the metrics that justified it across evaluation runs. Revisit the threshold when data characteristics or error costs change, and compare results on a suitable validation set. Keep threshold updates versioned so deployed behavior can be traced to the evaluation that supported it.


## Error Analysis by Input Segment

Review false positives and false negatives across meaningful input segments to identify where model behavior differs. Check sample sizes and label quality before drawing conclusions, and record the examples that explain the largest error patterns. Use the findings to guide targeted data improvements or further evaluation rather than assuming one global change will solve every issue.
