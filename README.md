# Zero-Knowledge Privacy-Preserving Consent Management

This repository implements a zero-knowledge approach for privacy-preserving consent management in blockchain healthcare systems, based on the referenced academic paper.

## Repository Structure

```
├── circuits/                   # Circom zero-knowledge circuits
│   ├── gadgets/               # Reusable circuit components
│   ├── interpreter/           # Policy interpretation circuits
│   └── *.circom              # Main circuits
├── contracts/                 # Solidity smart contracts
├── compiler/                  # Policy compilation utilities
├── scripts/                   # Build and setup scripts
├── test/                      # All tests (Mocha/Hardhat)
│   ├── data/                  # Test data files
│   ├── circuits/              # Circuit test files
│   ├── compiler/              # Compiler test files
│   └── *.js                   # Unit and integration tests
├── lib/                       # SDK Library (Compiler, Prover, Contracts)
├── tps/                       # Trusted Proof Service (proves and submits on behalf of requesters)
├── api/                       # REST API Server
├── protocol/                  # Protocol release manifests and trust records
│   ├── releases/              # v3.0.0-rc1, v3.0.0-rc2
│   └── trust/                 # Powers of Tau record
├── experiments/               # Capture, canonical data, analyses, and results
├── utils/                     # Utility scripts
│   ├── merkle/                # Ontology whitelist and requester allowlist trees
│   ├── policy/                # Random policy generation
│   └── validation/            # Validation and debugging tools
├── docs/                      # Documentation
│   └── analysis/              # Research and analysis documents
├── examples/                  # Usage examples
│   ├── diabetes_case/         # Healthcare consent example
│   └── icd10_case/            # Medical code verification example
├── paper_mdpi/                # MDPI Blockchains manuscript and revision rounds
├── cover_letter/              # Submission cover letter
└── Journals/                  # MDPI article template
```

Local build outputs are git-ignored and can be regenerated: `build/` (circuit
builds, zkeys, rapidsnark, cost-sweep intermediates), `dist/` (packaged
protocol releases), and Hardhat's `artifacts/` and `cache/`.

## Core Implementation

### PolicyPrivacyMain Circuit

The main zero-knowledge circuit that proves:

- `C(P,(a,p)) = 1` - Policy P is satisfied by requester attributes a and external predicates p
- `Com(P;r) = h` - Policy commitment is consistent with the on-chain commitment
- External predicate validity through zero-knowledge sub-proofs

**Technical Specifications (Production Instance):**

- Supports the production DUO V3 layout: N=13 requester attributes, M=11 fixed semantic predicate slots, DEPTH=64 policy tokens, and 8-level Merkle paths
- Optimized for Groth16 proof system
- Complete witness includes policy, profile-derived attributes, predicate evidence, commitment opening, and authorization context
- Public inputs bind policy/parameter commitments, external-verifier parameters, validity epochs, and the authorization-context digest

## Environment Setup

1. Install Node.js dependencies:

   ```bash
   npm install
   ```

2. Build the circuits before running tests:
   ```bash
   npm run build:circuit
   ```
   This generates the `build/` folder with circuit artifacts required for the test suite.

## Running Tests

Execute the Hardhat test suite with:

```bash
npx hardhat test
```

## Testing Phase 1 Implementation

Run the integrated circuit test:

```bash
npx mocha test/policy_privacy_phase1_integration.js --timeout 100000
```

## Validation Utilities

- `utils/validation/calc_commitment.js` - Calculate policy commitments
- `utils/validation/validate_extended.js` - Test extended policy interpreter
- `utils/validation/validate_legacy.js` - Test legacy policy interpreter

### Policy Generator

- `compiler/policy_generator.js` turns author-facing JSON policies into RPN tokens, policy commitments, and metadata aligned with `PolicyPrivacyMain`.
- Usage:
  ```bash
  node compiler/policy_generator.js \
    --in examples/policies/sample_policy.json \
    --out artifacts/policies/sample_policy.compiled.json \
    --depth 10 \
    --randomizer 0x12345 \
    --pretty
  ```
- Input JSON structure:
  ```json
  {
    "attributes": {
      "DS": true,
      "RS": true,
      "POA": false,
      "GS": false,
      "CC": false
    },
    "predicates": [
      { "slot": 0, "duo": "DS", "namespace": "ICD10", "root": "0x…" },
      { "slot": 1, "duo": "RS", "namespace": "OBI", "root": "0x…" }
    ],
    "logic": "DS | RS"
  }
  ```
  Attributes are auto-bound to their ontology predicates (e.g., `DS` ⟶ `ICD10`) and compiled into postfix tokens with operator codes matching the interpreter circuit.
  See [docs/POLICY_GENERATOR.md](docs/POLICY_GENERATOR.md) for full schema and integration notes.
- `utils/policy/random_human_policy.js` can synthesize author-style DUO policies; use it to bootstrap datasets or fuzz the compiler.

## Documentation

### Circuit Visualization
Interactive Mermaid-based visualizations for all Circom circuits:
```bash
npm run visualize-circuit
```
This generates comprehensive diagrams showing circuit architecture, data flow, and component relationships. See [docs/CIRCUIT_VISUALIZATION.md](docs/CIRCUIT_VISUALIZATION.md) for details.

### ICD-10 Set Builder

For comprehensive documentation on the ICD-10 Allowed-Set Builder tool, see [docs/ICD10_SET_BUILDER.md](docs/ICD10_SET_BUILDER.md).

The ICD-10 Set Builder creates Poseidon Merkle trees for medical codes to enable zero-knowledge proofs for medical verification without revealing specific conditions.

### Analysis Documents

- `/docs/analysis/` - Contains detailed analysis documents:
  - `PAPER_IMPLEMENTATION_GAP_ANALYSIS.md` - Gap analysis with the academic paper
  - `MISSING_FUNCTIONALITY_ANALYSIS.md` - Additional functionality analysis
  - `REPOSITORY_ANALYSIS_REPORT.md` - Technical analysis report

## Testing

### ICD-10 Set Builder Tests

```bash
npx mocha test/compiler/icd10_set_builder_test.js --timeout 100000
```

### All Tests

```bash
npm run test:all
```

## Building the Papers

The `paper/` (IEEEtran) and `paper_mdpi/` (MDPI) directories each contain a standalone LaTeX manuscript. Build either with [Tectonic](https://tectonic-typesetting.github.io/), which resolves packages and runs the bibliography/rerun passes in one command:

```bash
cd paper && tectonic main.tex
# or
cd paper_mdpi && tectonic main.tex
```

This produces `main.pdf` in the same directory. `pdflatex`/`latexmk`/`bibtex` are not required.

The two manuscript trees preserve different supervised-result provenance:

- `paper_mdpi/` is the active manuscript on this branch. Its supervised tables
  use the verdicts in `experiments/results/supervised/`; the JavaScript reports
  under `experiments/results/crosscheck/` are an independent cross-check.
- `paper/` is the earlier IEEE manuscript and retains its historical
  JavaScript-report provenance.

For the complete data flow, command map, and source-of-record rules, see
[docs/EXPERIMENT_PIPELINE.md](docs/EXPERIMENT_PIPELINE.md).

## Reproducing the Evaluation

The canonical Polygon Amoy capture (unpadded, B1) lives under
`experiments/data/polygonAmoy/`; the padded (B2) capture used by the gas-padding
ablation is `experiments/data/polygonAmoy-b2-padded/`. Both analysis implementations read that
capture directly; regenerable intermediates live under ignored
`experiments/.work/`.

```bash
# Read-only validation of committed datasets, verdicts, and provenance links
npm run evaluation:verify

# Rebuild MDPI analyses, JS cross-checks, and compare the verdicts
npm run evaluation:reproduce
```

Data generation is intentionally separate because an Amoy run submits new
transactions:

```bash
npm run data:generate:local
npm run data:generate:amoy
```

## Code Style

- Use **2 spaces** for indentation in JavaScript and Solidity files.
- Prefer **single quotes** for strings in JavaScript.
- Ensure files end with a newline.

## Implementation Status

✅ **Universal Policy Interpreter** - Complete  
✅ **Policy Compilation & Commitment** - Complete  
✅ **Integrated Main Circuit** - Complete (Production Ready)  
✅ **External Predicate ZK Verification** - Complete  
✅ **Enhanced Commitment Verification** - Complete  
✅ **Gas Padding Strategy** - Implemented (Randomized Execution & Calldata Padding)

The core zero-knowledge proving system is now functional, enabling privacy-preserving consent management with full cryptographic guarantees for healthcare applications.

## Library Usage (SDK)

This repository can be used as a submodule or npm dependency in other projects. A unified interface is provided via the `lib/` directory.

### Installation

If installed as a dependency:

```javascript
const PolicyPrivacy = require("policy-privacy");
```

### 1. Compiler

Compile human-readable policies into circuit-friendly artifacts.

```javascript
const { generatePolicyArtifacts } = require("policy-privacy");

const policy = {
  attributeOrder: ["GR", "DS"],
  logic: "(GR AND DS)",
  attributes: {
    DS: {
      comparison: "IN",
      value: "icd10:A00", // Disease Specific (ICD-10)
    },
  },
};

// Generate artifacts (tokens, commitment, metadata)
const artifacts = await generatePolicyArtifacts(policy, { depth: 20 });
console.log("Commitment:", artifacts.policyCommitment);
console.log("Tokens:", artifacts.tokens);
```

### 2. Prover

Generate ZK proofs for policy compliance. You must provide the paths to the compiled circuit files (`.wasm` and `.zkey`).

```javascript
const { createCircuitInput, generateProof } = require("policy-privacy");
const path = require("path");

// Prepare private/public inputs
const input = createCircuitInput(artifacts.policyCommitment, {
  policy: artifacts.tokens,
  requesterAttrs: [1, 1, 0, 0, 0, 0], // e.g. requester has GR and DS attributes
  // ... other protocol parameters
});

// Generate proof
const proof = await generateProof(input, {
  wasmPath: path.resolve("./circuits/policy_privacy_main.wasm"),
  zkeyPath: path.resolve("./circuits/policy_privacy_main.zkey"),
});
```

### 3. Contracts

Access compiled contract ABIs for blockchain interaction.

```javascript
const { Contracts } = require("policy-privacy");
const { ethers } = require("ethers");

// Deploy or connect to existing contract
const factory = new ethers.ContractFactory(
  Contracts.PolicyPrivacy.abi,
  Contracts.PolicyPrivacy.bytecode,
  signer
);
```
