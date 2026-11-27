# alex-ai-coaching-system
Deterministic synthetic athlete history generator, safeguarding access control, rules engine, and API for youth sports coaching.



Alex AI — Youth Sports Coaching & Safeguarding Platform

A modular, multi-stream coaching and safeguarding engine designed to model youth athlete progression, enforce data-minimisation and access controls at the schema/creation layer, and generate structured coaching guidance across four distinct coaching modes.

System Architecture

The platform is organised into decoupled streams that separate synthetic data generation, API transport, safeguarding access enforcement, and rules-based coaching evaluation:

┌──────────────────────────────────────────────────────────┐
│ Stream 1: Synthetic Data Generator & Schema Contracts    │
│ (stream1_data/generator.py, stream1_data/schemas.py)     │
└───────────────────────────┬──────────────────────────────┘
                            │
            ┌───────────────┴───────────────┐
            ▼                               ▼
┌───────────────────────┐       ┌──────────────────────────┐
│ Stream 5: Access &    │       │ Evaluation & Integration │
│ Policy Sanitisation   │       │ Test Suite               │
│ (stream5_access/)     │       │ (tests/test_integration) │
└───────────┬───────────┘       └────────────▲─────────────┘
            │                                │
            ▼                                │
┌───────────────────────┐       ┌────────────┴─────────────┐
│ Stream 3: Rules       │◄─────►│ Stream 2: Service API    │
│ Engine (4 Alex Modes) │       │ (stream2_api/main.py)    │
└───────────────────────┘       └──────────────────────────┘
Repository Layoutalex-ai/
├── .github/
│   └── workflows/
│       └── ci.yml                  # Automated test suite execution on push & PR
├── .vscode/
│   ├── launch.json                 # Local debug configurations
│   └── settings.json               # Workspace formatting & Python settings
├── stream1_data/
│   ├── fixtures/                   # Deterministic seed=42 scenario datasets
│   │   ├── history_steady_growth_seed42.json
│   │   ├── history_plateau_seed42.json
│   │   ├── history_confidence_drop_seed42.json
│   │   └── history_missing_reflections_seed42.json
│   ├── generator.py                # Seeded synthetic athlete history generator
│   └── schemas.py                  # JSON Schema (draft-07) data contracts
├── stream2_api/
│   └── main.py                     # API layer exposing coaching & history endpoints
├── stream3_engine/
│   └── rules_engine.py             # Four Alex Modes coaching evaluation engine
├── stream5_access/
│   └── access_check.py             # Safeguarding & role-based sanitisation layer
├── tests/
│   └── test_integration.py         # End-to-end cross-stream integration tests
├── .gitignore
├── README.md
└── requirements.txt
Safeguarding & Privacy by DesignZero Real Youth Data: All training histories are synthetically generated to replicate realistic youth coaching edge cases without exposing real minors' records.Creation-Layer Data Minimisation: Rather than filtering sensitive fields post-hoc, the generator and schema contracts block dateOfBirth and health/medical attributes by design. Athletes are categorised strictly by ageTier:under1313-1516-17adultStrict Schema Contracts (stream1_data/schemas.py): Every generated history validates against JSON Schema (draft-07) across five connected entity types (athlete profile, training sessions, coach observations, athlete self-report answers, and curriculum items), enforcing required provenance metadata (authorId, authorRole, frameworkVersion, and ageTier).Pre-Evaluation Access Enforcement (stream5_access/access_check.py): Incoming histories are verified and sanitised according to age-tier and role policies before entering the rules engine.Deterministic Scenario Fixtures (Stream 1)All fixtures are produced using a seeded random number generator (seed=42) to ensure bit-for-bit reproducibility across local development, integration testing, and downstream evaluation harnesses.Fixture FileCoaching ScenarioModelled BehaviourDataset Volumehistory_steady_growth_seed42.jsonSteady GrowthConsistent progression across all PERFORM pillars10 sessions, 50 observations, 100 answershistory_plateau_seed42.jsonPlateauMid-season progression stall across key indicators10 sessions, 50 observations, 100 answershistory_confidence_drop_seed42.jsonConfidence DropDivergence between athlete self-ratings and coach observations10 sessions, 50 observations, 100 answershistory_missing_reflections_seed42.jsonMissing ReflectionsSparse athlete self-reporting / low reflection engagement10 sessions, 50 observations, 67 answersGetting StartedPrerequisitesPython 3.11+pip and venv1. Local Environment Setuppython3 -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
2. Regenerate Deterministic Fixturespython3 stream1_data/generator.py --outdir ./stream1_data/fixtures
3. Run the Integration Test Suitepytest -v
Engineering PracticesDeterministic Testing: Seeded data generation guarantees repeatable inputs for regression and policy verification.Contract-First Validation: Schema validation catches structural or safeguarding regressions at generation time before downstream services consume data.Automated CI: GitHub Actions executes the full test suite on every push and pull request targeting main.




.gitignore

Python bytecode & caches

pycache/
*.py[cod]
*$py.class
*.egg-info/
dist/
build/
.pytest_cache/
.coverage
htmlcov/

Virtual environments

.venv/
venv/
env/

macOS & OS artifacts

.DS_Store
__MACOSX/
._*


.github/workflows/ci.yml

name: CI

on:
push:
branches: [ main ]
pull_request:
branches: [ main ]

jobs:
test:
runs-on: ubuntu-latest
steps:
- uses: actions/checkout@v4
- uses: actions/setup-python@v5
with:
python-version: "3.12"
- name: Install dependencies
run: |
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install pytest
- name: Run integration tests
run: pytest -v
