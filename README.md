# GitHub Actions CI/CD Pipeline — React + Vite Application with CodeQL Security Scanning

## 1. Project Overview

**Project Name:** GitHub Actions CI/CD Pipeline — React + Vite Node.js Application with CodeQL Security Analysis

**Project Description:**
This project demonstrates a production-grade GitHub Actions CI/CD pipeline for a React 18 + Vite 3 single-page application. It implements three automated workflows covering standard CI builds on GitHub-hosted runners, parallel multi-runner builds on both self-hosted and cloud runners, and scheduled static application security testing (SAST) using GitHub's native CodeQL engine. The application itself is an interactive help documentation UI that serves as the test subject for all pipeline stages.

**Project Purpose:**
To showcase enterprise-ready GitHub Actions workflow design patterns including branch filtering, runner strategy (self-hosted vs. cloud), `continue-on-error` fault tolerance, and automated security scanning integrated directly into the repository without third-party tooling.

**Target Users:**
- DevOps engineers evaluating GitHub Actions for enterprise adoption
- Software engineering teams migrating from Jenkins or legacy CI platforms
- Security engineers implementing SAST in JavaScript/TypeScript repositories
- Full-stack developers seeking reproducible, automated build and test pipelines

**Business Value:**
Automated pipelines eliminate manual build and test cycles, reduce time-to-feedback on code changes, and enforce security scanning as a non-negotiable gate — all without requiring external CI infrastructure beyond GitHub itself.

---

## 2. Business Problem

### Existing Challenges

Modern front-end applications built with React require consistent, repeatable build environments. Teams relying on manual `npm install` and `npm run build` commands on developer machines face:

- **Environment drift** — inconsistent Node.js versions across developer machines produce unreproducible builds
- **Untested merges** — code integrated into the main branch without automated test execution increases regression risk
- **Security blind spots** — JavaScript applications accumulate dependency vulnerabilities and code-level security issues that go undetected without dedicated tooling
- **Infrastructure dependency** — CI/CD systems that require always-on self-hosted servers introduce maintenance overhead and single points of failure

### Business Impact

Without automated pipelines, a single bad merge can break production for all users. Security vulnerabilities in front-end JavaScript code can expose users to XSS, prototype pollution, and dependency-chain attacks. Manual builds cannot scale with team growth.

### Why This Solution Was Needed

GitHub Actions provides native CI/CD without infrastructure provisioning, integrates directly with pull request workflows, and supports CodeQL — a semantic code analysis engine — at no additional cost for public repositories. This project validates that a complete build, test, and security pipeline can be implemented using only GitHub-native tooling.

---

## 3. Objectives

### Primary Objectives
- Automate build, test, and artifact production on every push to the `master` branch
- Enforce automated unit tests as a required pipeline stage before build
- Integrate static application security testing (SAST) on a scheduled cadence and on every PR

### Technical Objectives
- Demonstrate branch filtering using `branches` and `branches_ignore` in workflow triggers
- Implement `continue-on-error: true` for fault-tolerant parallel job execution
- Run jobs across both self-hosted and GitHub-hosted (`ubuntu-latest`) runners in the same workflow
- Configure CodeQL matrix strategy scanning both `actions` and `javascript-typescript` languages
- Validate React components using Vitest and `@testing-library/react` in a jsdom environment

### Business Objectives
- Reduce time-to-feedback on code quality from hours (manual review) to minutes (automated pipeline)
- Eliminate security review delays by embedding SAST into the development workflow
- Provide a reproducible build process that any team member or runner can execute identically

### Expected Outcomes
- Zero manual steps required to build, test, or scan the application after a `git push`
- Immediate developer notification on test failure before code reaches production
- Scheduled weekly security scans maintaining a continuous security posture

---

## 4. Key Features

| Feature | Description | Business Benefit |
|---|---|---|
| Multi-trigger CI workflow | Activates on `push`, `pull_request`, and `workflow_dispatch` | Covers automated and manual execution scenarios |
| Branch filtering | `branches_ignore: [dev, test]` prevents unnecessary runs on feature branches | Reduces compute cost and noise |
| npm dependency caching | `cache: 'npm'` in `actions/setup-node@v4` restores `node_modules` from cache | Cuts install time from minutes to seconds on warm runs |
| `npm ci` for reproducible installs | Uses lockfile-based install instead of `npm install` | Guarantees identical dependency trees across all runner environments |
| Vitest unit testing | Executes component tests in jsdom environment before build | Catches regressions before artifacts are produced |
| Vite production build | Runs `vite build` to generate optimized static assets | Validates that the application compiles correctly end-to-end |
| Self-hosted + cloud runner support | `build.yml` targets both `self-hosted` and `ubuntu-latest` runners | Enables organizations to leverage private infrastructure alongside GitHub-hosted runners |
| `continue-on-error: true` | Job failures do not block sibling jobs | Ensures partial pipeline results are collected even when one runner environment is unavailable |
| CodeQL SAST scanning | Scans `javascript-typescript` and `actions` workflow files for vulnerabilities | Detects XSS, injection flaws, and workflow security issues automatically |
| Scheduled security scans | CodeQL runs on a weekly cron schedule (`17 23 * * 1`) | Maintains continuous security posture beyond just PR-triggered scans |
| Matrix-based CodeQL analysis | Each language scanned as an independent matrix job | Isolates scan failures per language; does not abort the entire analysis run |

---

## 5. Architecture Diagram

### Pipeline Architecture

```mermaid
flowchart TD
    Developer["Developer\npushes code"] --> GitHub["GitHub Repository\nbranch: master"]

    GitHub --> TriggerA["Trigger: push / PR / dispatch\nmain.yml"]
    GitHub --> TriggerB["Trigger: push (all branches)\nbuild.yml"]
    GitHub --> TriggerC["Trigger: push / PR / schedule\ncodeql.yml"]

    TriggerA --> MainJob["job1 — ubuntu-latest\nactions/checkout@v4\nactions/setup-node@v4 Node 18\nnpm ci\nnpm test\nnpm run build\necho Deploy"]

    TriggerB --> BuildJob1["job1 — self-hosted runner\ncontinue-on-error: true\ncheckout + setup-node Node 18"]
    TriggerB --> BuildJob2["job2 — ubuntu-latest\ncontinue-on-error: true\ncheckout + setup-node Node 18"]

    TriggerC --> Matrix["CodeQL matrix strategy\nfail-fast: false"]
    Matrix --> ScanJS["Analyze: javascript-typescript\nbuild-mode: none"]
    Matrix --> ScanAct["Analyze: actions\nbuild-mode: none"]

    ScanJS --> CodeQLResults["GitHub Security Tab\nVulnerability Alerts"]
    ScanAct --> CodeQLResults

    MainJob --> Result["Build Artifact\nOptimized static assets"]
```

### Request and Data Flow

```mermaid
flowchart LR
    subgraph Application
        Entry["index.html\nReact root mount"] --> AppComp["App.jsx\nLogo + Header"]
        AppComp --> MainContent["MainContent.jsx\nuseState: helpVisible\ntoggleHelp()"]
        MainContent --> HelpArea["HelpArea.jsx\ndata-testid=help-area\n3 HELP_ITEMS"]
        HelpArea --> HelpBox1["HelpBox — What is Git?"]
        HelpArea --> HelpBox2["HelpBox — What is GitHub?"]
        HelpArea --> HelpBox3["HelpBox — What is GitHub Actions?"]
    end

    subgraph Testing
        TestSuite["MainContent.test.jsx\nVitest + RTL"] --> RenderTest["Test 1: button renders"]
        TestSuite --> ClickTest["Test 2: click shows help-area"]
    end

    subgraph Build
        ViteConfig["vite.config.js\nReact plugin\njsdom test environment"] --> DevServer["vite dev"]
        ViteConfig --> ProdBuild["vite build\ndist/ output"]
    end
```

### Component Interaction

```mermaid
flowchart LR
    App --> MainContent
    MainContent -->|"helpVisible = false"| Button["button: Show Help"]
    Button -->|"onClick: toggleHelp()"| ToggleState["helpVisible = true"]
    ToggleState --> HelpArea
    HelpArea -->|"map HELP_ITEMS"| HelpBox
    HelpBox -->|"props: title + text"| Rendered["article.help-box\nh2 + p"]
```

---

## 6. Tech Stack

### Frontend

| Technology | Version | Purpose |
|---|---|---|
| React | 18.2.0 | UI component library — SPA rendering |
| React DOM | 18.2.0 | DOM rendering layer for React 18 |
| Vite | 3.0.7 | Build tool and dev server with HMR |
| `@vitejs/plugin-react` | 2.0.1 | Babel-based JSX transform for Vite |

### Testing

| Technology | Version | Purpose |
|---|---|---|
| Vitest | 0.22.1 | Unit test runner compatible with Vite config |
| `@testing-library/react` | 13.3.0 | Component rendering utilities for RTL-style tests |
| `@testing-library/user-event` | 14.4.3 | Simulates real user interactions (click, type) |
| `@testing-library/jest-dom` | 5.16.5 | Custom DOM matchers (`toBeInTheDocument`, etc.) |
| jsdom | 20.0.0 | Browser DOM simulation for Node.js test environment |

### DevOps / CI

| Technology | Purpose |
|---|---|
| GitHub Actions | CI/CD orchestration platform |
| `actions/checkout@v4` | Repository checkout in runner environment |
| `actions/setup-node@v4` | Node.js 18 installation with npm cache |
| `github/codeql-action/init@v3` | CodeQL database initialization |
| `github/codeql-action/analyze@v3` | CodeQL vulnerability analysis and result upload |

---

## 7. Folder Structure

```text
Project 4/
├── .github/
│   └── workflows/
│       ├── main.yml          # Primary CI — build, test, deploy on master
│       ├── build.yml         # Multi-runner build — self-hosted + ubuntu-latest
│       └── codeql.yml        # SAST — CodeQL matrix scan for JS/TS and Actions
├── public/
│   └── vite.svg              # Default Vite favicon
├── src/
│   ├── assets/
│   │   └── images/
│   │       └── logo.png      # Application header logo
│   ├── components/
│   │   ├── HelpArea.jsx      # Renders all help items; holds data-testid for tests
│   │   ├── HelpArea.css      # Flexbox layout for help section
│   │   ├── HelpBox.jsx       # Individual help card — title + text
│   │   ├── HelpBox.css       # Card padding, border-radius, heading color
│   │   ├── MainContent.jsx   # Toggle logic using useState; renders HelpArea
│   │   └── MainContent.test.jsx  # Vitest tests for button render and toggle
│   ├── test/
│   │   └── setup.js          # Global test setup — imports jest-dom matchers
│   ├── App.jsx               # Root component — logo, header, MainContent
│   ├── index.css             # Global styles — background, button, layout
│   └── main.jsx              # React 18 root mount with StrictMode
├── index.html                # SPA entry point — mounts #root
├── package.json              # Dependencies and npm scripts
├── package-lock.json         # Lockfile for reproducible installs
└── vite.config.js            # Vite + Vitest configuration
```

---

## 8. CI/CD Pipeline

### Workflow Overview

| Workflow File | Trigger | Runner | Purpose |
|---|---|---|---|
| `main.yml` | push/PR to `master`, `workflow_dispatch` | `ubuntu-latest` | Full CI — install, test, build, deploy stub |
| `build.yml` | push to any branch, `workflow_dispatch` | `self-hosted` + `ubuntu-latest` | Parallel multi-runner build validation |
| `codeql.yml` | push/PR to `master`, weekly cron | `ubuntu-latest` | SAST — CodeQL analysis for JS/TS and Actions |

### Pipeline Flow — main.yml

```mermaid
flowchart LR
    Push["git push\nbranch: master"] --> Checkout["actions/checkout@v4"]
    Checkout --> NodeSetup["actions/setup-node@v4\nNode 18 + npm cache"]
    NodeSetup --> Install["npm ci\nlockfile install"]
    Install --> Test["npm test\nVitest run"]
    Test --> Build["npm run build\nvite build → dist/"]
    Build --> Deploy["echo Deploy the code\n(stub — extend per target)"]
```

### Pipeline Flow — build.yml (Multi-Runner)

```mermaid
flowchart TD
    Push["git push\nany branch"] --> Parallel["Parallel execution\ncontinue-on-error: true"]
    Parallel --> Job1["job1 — self-hosted runner\ncheckout + Node 18 setup"]
    Parallel --> Job2["job2 — ubuntu-latest\ncheckout + Node 18 setup"]
    Job1 -->|"Runner unavailable — isolated failure"| Done["Pipeline completes\npartial results collected"]
    Job2 --> Done
```

### Pipeline Flow — codeql.yml (Security Scanning)

```mermaid
flowchart TD
    Event["push / PR / weekly cron\ncron: 17 23 every Monday"] --> MatrixSetup["CodeQL Matrix Strategy\nfail-fast: false"]
    MatrixSetup --> LangJS["javascript-typescript\nbuild-mode: none"]
    MatrixSetup --> LangAct["actions\nbuild-mode: none"]
    LangJS --> Init1["codeql-action/init@v3\nLanguage DB creation"]
    LangAct --> Init2["codeql-action/init@v3\nLanguage DB creation"]
    Init1 --> Analyze1["codeql-action/analyze@v3\nSecurity queries + alerts"]
    Init2 --> Analyze2["codeql-action/analyze@v3\nSecurity queries + alerts"]
    Analyze1 --> SecurityTab["GitHub Security Tab\nCode Scanning Alerts"]
    Analyze2 --> SecurityTab
```

### Branch Filtering Strategy

| Branch | `main.yml` | `build.yml` | `codeql.yml` |
|---|---|---|---|
| `master` | Runs on push and PR | Runs | Runs on push and PR |
| `dev` | Ignored (`branches_ignore`) | Runs | Not triggered |
| `test` | Ignored (`branches_ignore`) | Runs | Not triggered |
| Any other branch | Not triggered | Runs | Not triggered |

### Key Design Decisions

**`npm ci` over `npm install`:** `npm ci` reads `package-lock.json` exactly, deletes and reinstalls `node_modules`, and fails if the lockfile is out of sync. This guarantees identical installs on every runner, eliminating "works on my machine" dependency drift.

**`cache: 'npm'` in setup-node:** Caches the npm global cache directory and restores it on subsequent runs. On cache hit, `npm ci` skips re-downloading packages and only links them — reducing install time significantly on warm runner caches.

**`continue-on-error: true` in build.yml:** When organizations run jobs across both self-hosted and cloud runners, a self-hosted runner may be offline or resource-constrained. Marking jobs with `continue-on-error: true` ensures the pipeline completes and reports results for available runners without blocking on unavailable infrastructure.

**`fail-fast: false` in CodeQL matrix:** Prevents a scan failure in one language from canceling scans in other languages. Each language produces independent security findings; partial results are more valuable than no results.

**Scheduled CodeQL scan:** The weekly cron (`17 23 * * 1`) ensures new vulnerability signatures published by GitHub's security researchers are applied to the codebase even in periods of no active development. New CVEs in the CodeQL query database are picked up automatically.

---

## 9. Testing

### Test Strategy

The test suite validates the core interactive behavior of the `MainContent` component — the primary user-facing feature of the application.

| Test | Type | What It Verifies |
|---|---|---|
| `should render a button` | Unit | The toggle button is present in the DOM on initial render |
| `should show the help area after clicking the button` | Integration | Clicking the button causes the `HelpArea` section (`data-testid="help-area"`) to appear |

### Test Configuration

| Setting | Value | Purpose |
|---|---|---|
| Test runner | Vitest | Vite-native runner; shares `vite.config.js` with the build |
| DOM environment | jsdom 20 | Simulates browser DOM in Node.js for component rendering |
| Setup file | `src/test/setup.js` | Imports `@testing-library/jest-dom` matchers globally |
| Globals | `true` | Makes `describe`, `it`, `expect` available without imports |

### Test Execution

```bash
npm test          # Runs vitest run (single pass, exits with code)
```

Tests execute as part of every CI run in `main.yml` before the build step. A test failure stops the pipeline — the build artifact is never produced from broken code.

---

## 10. Installation & Setup

### Prerequisites

| Requirement | Version |
|---|---|
| Node.js | 18.x or later |
| npm | 8.x or later (bundled with Node 18) |
| Git | Any recent version |

### Clone Repository

```bash
git clone <repository-url>
cd "GitHub Action/Project 4"
```

### Install Dependencies

```bash
npm ci
```

> Use `npm ci` (not `npm install`) to match the CI pipeline exactly and ensure lockfile-consistent installs.

### Run Commands

```bash
# Start development server with hot module replacement
npm run dev

# Execute unit tests (single pass)
npm test

# Build optimized production assets to dist/
npm run build

# Preview the production build locally
npm run preview
```

### Verification Steps

After `npm run build`, verify the `dist/` directory is created with:

```
dist/
├── index.html
└── assets/
    ├── index-[hash].js
    └── index-[hash].css
```

After `npm test`, verify output shows:

```
✓ src/components/MainContent.test.jsx (2)
  ✓ MainContent > should render a button
  ✓ MainContent > should show the help area after clicking the button

Test Files  1 passed (1)
Tests       2 passed (2)
```

---

## 11. Security Implementation

### Static Application Security Testing (SAST) — CodeQL

GitHub CodeQL performs semantic code analysis — it does not just pattern-match strings; it builds a queryable model of program flow and data flow across the entire codebase.

| Scan Target | Language Identifier | What It Catches |
|---|---|---|
| Application source code | `javascript-typescript` | XSS, DOM injection, prototype pollution, insecure `eval`, path traversal in Node.js, regex DoS |
| CI workflow files | `actions` | Workflow injection attacks, secrets exposure in logs, unsafe use of `${{ github.event }}` in `run:` steps |

### Workflow Security Permissions

The CodeQL workflow declares explicit minimum permissions:

```yaml
permissions:
  security-events: write   # Upload SARIF results to GitHub Security tab
  packages: read           # Fetch CodeQL query packs
  actions: read            # Required for private repo workflow analysis
  contents: read           # Repository checkout
```

This follows the principle of least privilege — no write access to contents, no admin permissions.

### Dependency Security

- `npm ci` with a committed `package-lock.json` locks the entire dependency tree including transitive dependencies, preventing dependency confusion attacks where a higher-versioned malicious package could be resolved
- All GitHub Actions are pinned to major version tags (`@v4`, `@v3`) preventing supply chain attacks through compromised `@latest` resolutions

---

## 12. Challenges & Learnings

### Technical Challenges

**Challenge: Self-hosted runner availability in CI**
In `build.yml`, `job1` targets a `self-hosted` runner. If no self-hosted runner is registered or it is offline, the job waits indefinitely by default, blocking pipeline completion.
**Resolution:** `continue-on-error: true` at the job level ensures the pipeline does not stall. The job is marked as failed-but-non-blocking, and sibling jobs on `ubuntu-latest` complete normally.

**Challenge: jsdom environment for React testing**
React Testing Library requires a DOM environment. Node.js does not provide a browser DOM natively. Running tests without configuration would fail with errors like `document is not defined`.
**Resolution:** `vite.config.js` sets `environment: 'jsdom'` in the `test` block, and `setupFiles: './src/test/setup.js'` imports jest-dom matchers globally — providing a complete browser-like environment for component tests without a real browser.

**Challenge: CodeQL scanning workflow files as a language**
Scanning `actions` as a language is a less-known CodeQL capability that detects workflow injection vulnerabilities — a class of attack where untrusted input from `github.event` flows into `run:` steps.
**Resolution:** Including `- language: actions` in the matrix covers this attack surface without additional tooling or configuration beyond the built-in CodeQL query set.

### Key Learnings

- **`npm ci` vs `npm install`:** `npm ci` is strictly for CI — it enforces the lockfile, removes `node_modules` before install, and is deterministic. `npm install` is for local development where you may intentionally want the resolver to update versions.
- **Branch filtering granularity:** `branches_ignore` and `branches` in the same trigger are mutually exclusive. Using `branches_ignore` for noise-reduction on feature branches (`dev`, `test`) keeps CI runs focused on integration points.
- **CodeQL `fail-fast: false`:** In security scanning, partial results have value. Failing fast in a security matrix means a failing JS scan could hide unscanned workflow vulnerabilities. `fail-fast: false` treats each language as an independent concern.
- **`workflow_dispatch` for manual intervention:** Including `workflow_dispatch` as a trigger allows pipeline re-runs without a code push — useful for re-running after runner issues, dependency updates, or debugging pipeline failures.

### Improvements Made

- Separated build validation (`build.yml`) from full CI (`main.yml`) so that multi-runner availability testing does not block the critical test-and-build pipeline
- Used `@v4` action versions consistently across all workflows to avoid version drift between workflows

---

## 13. Future Enhancements

| Enhancement | Description | Business Impact |
|---|---|---|
| Artifact upload | Add `actions/upload-artifact@v4` to store `dist/` from `main.yml` | Enables deployment jobs to consume build output without rebuilding |
| Deployment stage | Replace `echo Deploy` with actual deployment to Vercel, Netlify, AWS S3, or GitHub Pages | Completes the CD half of the CI/CD pipeline |
| Test coverage reporting | Add `--coverage` to Vitest and upload to Codecov or GitHub Actions summary | Provides quantitative test quality metrics visible in every PR |
| Dependabot integration | Add `.github/dependabot.yml` for automated dependency PRs | Keeps React, Vite, and testing library versions current with security patches |
| PR status checks | Enforce `main.yml` as a required status check in branch protection rules | Prevents merging code that breaks the build or tests |
| Environment-specific deployments | Add `environment: production` with approval gates to the deploy step | Adds human-in-the-loop governance for production releases |
| Lighthouse CI | Add `treosh/lighthouse-ci-action` to measure performance on every build | Catches performance regressions before they reach users |
| SBOM generation | Add `anchore/sbom-action` to produce a Software Bill of Materials | Supports software supply chain compliance and audit requirements |

---

## 14. License

&copy; **Learnsyte Learning Private Limited (Skillfyme)**. All rights reserved.
