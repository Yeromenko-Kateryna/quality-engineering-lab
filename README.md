<p align="center">
  <img src="./assets/project-banner.svg" width="100%" alt="Quality Engineering Lab — Non-Functional QA and Quality Gates">
</p>

<h3>Project Overview<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

How can a QA engineer turn performance, accessibility and security observations into meaningful quality decisions — without confusing missing evidence with a passing result?

Quality Engineering Lab (QEL) is a personal learning project built around a controlled TypeScript/Fastify catalogue and search application. It explores functional performance smoke checks, automated accessibility and keyboard checks, bounded passive security analysis, dependency advisories and evidence-aware CI gates.

Unlike a conventional UI automation suite, this lab emphasizes independent test oracles, controlled regression demonstrations and explicit result semantics across several quality dimensions.

**Showcase scope:** Code and historical CI evidence walkthrough only. Do not execute the archived Quickstart, provision services, run tests, scan targets or trigger workflows without separate authorization and environment admission. This portfolio does not demonstrate production capacity, WCAG conformance or penetration testing.

<h3>QA Engineering Focus<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

- **Performance smoke:** verify HTTP success and expected response content with k6; distinguish functional smoke from qualified latency comparison.
- **Accessibility:** inspect selected catalogue and search states with Playwright and axe-core; verify accessible names, tab order, visible focus and keyboard submission.
- **Scoped security:** independently assert expected HTTP headers and inspect selected owned HTML states with a bounded passive OWASP ZAP baseline.
- **Dependency checks:** assess the SUT lockfile against the npm advisory registry at execution time.
- **Regression sensitivity:** compare baseline, deliberate defect or incompatible content, and recovery with unchanged assertions.
- **Quality gates:** distinguish assertion failures, tool errors, inconclusive outcomes and skipped checks; require valid receipts and artifact publication before a workflow-level PASS.
- **Evidence integrity:** associate native artifacts and validated receipts with their source revision, run and attempt.

<h3>System Architecture<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

```text
Run-owned internal network (no published SUT ports)
  k6 / Playwright + axe / keyboard / HTTP checker
    └── Fastify catalogue and search SUT

Separate internal scanner network
  Passive ZAP → request guard → SUT

Default Docker bridge (separate advisory path)
  npm audit → npm advisory registry

GitHub Actions
  Native reports → validated receipts
    → artifact publication → CI-G01 decision
```

The diagram summarizes the allowed paths across separate run-owned Compose projects and the distinct npm audit path; it is not a single shared runtime environment. The ZAP guard joins the internal lab and scanner networks and limits the fixed SUT origin, allowed GET routes and request count. npm audit uses Docker's default bridge, separate from those internal networks, and the read-only SUT lockfile.

The [application](./sut/src/app.ts) exposes a synthetic catalogue and search states, including matching, empty and invalid input, as well as readiness and read-only JSON endpoints. The [server entry point](./sut/src/server.ts) starts the Fastify application. Startup switches support controlled defects. See the [Compose source](./docker-compose.yml), [scope guard](./security/scope.mjs) and [behavior contract](./docs/local-checks.md#sut-behavior).

#### CI/CD and Evidence Validation

The [scenario manifest](./ci/manifest.json) distinguishes required, absent and optional scenarios for the two CI profiles.

| Policy | Scenario | PR to main | Push to main |
| --- | --- | --- | --- |
| PERF-G01 | k6 search smoke | Required | Required |
| A11Y-G01 | axe baseline | Required | Required |
| A11Y-G02 | Keyboard baseline | Required | Required |
| SEC-G01 | CSP/header baseline | Required | Required |
| SEC-G01 | Passive ZAP baseline | Absent | Required |
| DEP-G01 | npm audit | Required | Required |
| PERF-G02 | Latency comparison | Optional | Optional |

Five scenarios are required on PRs and six on main pushes. ZAP is absent (`NOT_RUN`) from the PR profile. CI-G01 is the required final workflow-level decision, not an additional scenario or proof of required merge protection. No PR execution result is claimed here.

| Outcome | Meaning |
| --- | --- |
| `PASS` | Valid evidence satisfies the applicable assertions. |
| `FAIL` | A required assertion is violated. |
| `TOOL_ERROR` | Tool execution or mandatory evidence is invalid. |
| `INCONCLUSIVE` | Findings remain unresolved or the comparison is not qualified. |
| `NOT_RUN` | Execution was absent, skipped or not requested. |

Required outcomes, scoped cleanup evidence, validated receipts and successful artifact publication feed the final gate. Missing mandatory evidence is not a PASS. Optional outcomes remain distinct from the final required-gate decision.

[Workflow](./.github/workflows/quality.yml) · [Adapters](./ci/adapters.mjs) · [Evidence validator](./ci/evidence.mjs) · [Contract tests](./ci/contracts.test.mjs)

<h3>Verification Highlights<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

**Historical evidence — not a fresh run of this documentation revision.**

**Evidence access note (15 December 2026):** In authenticated browser checks after repository Actions disablement, the three historical run-summary pages displayed “Page not found”. The corresponding direct job pages remained accessible during those checks: [Baseline B](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/actions/runs/45071153324/job/137358156867), [QEL-7](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/actions/runs/45065795581/job/137341527613), and [earlier hosted baseline](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/actions/runs/45060111440/job/137323912870). Authenticated REST run and job metadata remained available. Artifact unavailability was observed before disablement, and full log availability remains unverified. All results remain specific to their historical execution revisions.

#### Hosted public baseline B

On 22 November 2026, [run 45071153324](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/actions/runs/45071153324), attempt 1, completed successfully on a push to `main` at [7c5e7d4](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/commit/7c5e7d46b712a7f52c4fc0e55b5d87d2475cff13). [Job 137358156867](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/actions/runs/45071153324/job/137358156867) recorded a successful strict CI-G01 final gate.

| Quality dimension | Recorded outcome at B |
| --- | --- |
| Performance smoke | PASS |
| Automated accessibility | PASS |
| Keyboard interaction | PASS |
| CSP/header assertions | PASS |
| Bounded passive ZAP | PASS |
| SUT dependency audit | PASS |
| Optional latency comparison | NOT_RUN |

The six required main scenarios are supported by accepted historical workflow metadata and source evidence. Native B bundle bytes were `NOT_INSPECTED` in R10; no raw counts, performance metrics or independent native receipt validation are attributed to B. See [public baseline B evidence](./evidence/README.md#public-baseline-b).

#### Hosted QEL-7 verification

A separate, earlier accepted QEL-7 run on 22 November 2026 at [9dfd27d](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/commit/9dfd27d30eb0834a3304a103768760e5426ad0f0) recorded six required scenarios PASS and optional latency NOT_RUN.

- [Run 45065795581](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/actions/runs/45065795581), attempt 1, push to main: success.
- CI-G01 PASS; seven receipts and all **49/49 referenced artifact hashes and byte sizes** were independently validated at that historical revision.
- [Artifact 14771526803](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/actions/runs/45065795581/artifacts/14771526803) had a listed expiry of 6 December 2026, 20:23 UTC. Current retrievability is unverified; access may require authentication.

The seven receipts include the optional scenario outcome; they are not seven passing scenarios. The native verification belongs to QEL-7, not B or a later README revision. [QEL-7 evidence index](./evidence/README.md#current-hosted-baseline)

#### Controlled Regression Demonstrations

Historical local evidence illustrates why the assertions matter. Generated reports remain local-only; the current review does not reproduce those runs.

| Experiment | Baseline | Deliberate change | Recovery |
| --- | --- | --- | --- |
| k6 content smoke | 70/70 checks passed | 50/70 passed with an incompatible valid query | 70/70 passed |
| Accessible search name (later wrapper transcript `qel3-46417977dfa743dc9fbe48e604f5e123`) | 6/6 tests passed | 2 passed, 4 failed after name removal | 6/6 passed |
| CSP header (controlled case `4ea8a3e2f1214b908a9a3c70111b12c0`) | HTTP assertions passed | Missing CSP detected on five HTML states | Restored CSP; assertions passed |

The k6 counts are checks, not distinct test cases. The `compass` query is a valid empty result that does not meet the notebook assertion; this is assertion sensitivity, not a product defect. Accessibility and CSP demonstrate actual injected defects. Wrapper exit zero for the accessibility sequence means the expected failure and recovery were observed, not that the defective application passed.

[Controlled cases](./docs/cases/controlled-regressions.md) · [Local evidence identities](./evidence/README.md#local-controlled-regressions)

<h3>Explore the Project<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

**Start with evidence and design**

- [Evidence Index](./evidence/README.md) — distinct hosted and local execution records, provenance and retention limits.
- [Project Brief](./PROJECT_BRIEF.md) and [Portfolio Definition of Done](./docs/portfolio-dod.md) — accepted scope and historical verification status.
- [Architecture plan](./docs/architecture/QEL_ARCHITECTURE_IMPLEMENTATION_PLAN_v0.2.md) — design decisions, intended controls and quality policies; not proof of execution by itself.

**Testing implementation**

- [k6 smoke](./performance/search-smoke.js) — HTTP success, JSON content and expected notebook IDs; presence only, not uniqueness, exact set or order.
- [Performance calibration](./docs/cases/performance-calibration.md) — workload, eligibility and limits of the latency comparison.
- [Accessibility and keyboard tests](./accessibility/tests/accessibility.spec.ts) — selected Chromium states and interaction assertions.
- [HTTP assertions and scope guard](./security/scope.mjs) and [security runner](./security/Invoke-SecurityChecks.ps1) — bounded lab checks, passive ZAP and lockfile advisory assessment.
- [Controlled regression harness](./regressions/controlled.mjs) — baseline, injected defects and recovery.

**Quality decisions and evidence**

- [CI runner](./ci/run.mjs) and [scenario manifest](./ci/manifest.json) — orchestration and policy selection.
- [Evidence contracts](./ci/contracts.test.mjs) and [validator](./ci/evidence.mjs) — receipt integrity, outcome semantics and evidence requirements.
- [Scoped cleanup source](./ci/docker-cleanup.mjs) — central cleanup implementation, not a universal ownership guarantee.

<h3>Technology Stack<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

`k6` `Playwright` `axe-core` `OWASP ZAP` `TypeScript` `Fastify` `Node.js` `PowerShell` `Docker Compose` `GitHub Actions` `npm audit`

<h3>Limitations and Scope<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

This is a non-executable code-and-evidence case study. Historical CI and local observations establish only the documented lab scenarios at their recorded revisions, not current all-suite execution or production readiness.

- **Performance:** PERF-G01 is a one-VU, ten-second HTTP/content smoke. Local calibration recorded three sets of 150 successful measurements on an unqualified host, with p95 of 2.870–3.091 ms. PERF-G02 remains `INCONCLUSIVE` locally with no approved numerical gate. Injected delay and hosted optional latency comparison were `NOT_RUN`. No SLA, production capacity or qualified latency threshold is established.
- **Accessibility:** selected Chromium states, accessible names, keyboard interaction and serious/critical axe policy only. WCAG conformance, manual assistive technology and other browsers remain unverified.
- **Security:** bounded passive ZAP against the owned synthetic lab and independent CSP/`nosniff` assertions. No pentest, external targets or universal vulnerability assurance. npm audit covers only the SUT lockfile at execution time; current vulnerability status and whole-stack coverage are not established.
- **Execution safety:** standalone accessibility/security teardown has narrower pre-delete ownership checks than central cleanup; later central cleanup cannot prove earlier deletions had equivalent controls. Standalone smoke and low-level guard use require independently established target, checkout and network ownership, a trusted controlled daemon and permitted operations. Labels or private IP addresses alone are insufficient. Shared-daemon protection remains unverified; historical audit established no unauthorized deletion.
- **Reproducibility:** the SUT image tag `node:24.15.0-bookworm-slim` is not digest-pinned; lockfiles and other tool pins do not establish bit-identical environments. No fresh standalone demo is admitted here.
- **Provenance:** QEL-1 through QEL-7 are accepted; formal independent acceptance and owner publication authorization for the historical QEL-8/QEL-8R remain `UNKNOWN`. The later documentation remediation at [C — b6d98fe](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/commit/b6d98fec81a84c8e4cf88824c3d957e8cc072ecf) was accepted as documentation-only; CI/runtime were NOT_RUN for that delta. This presentation does not establish a formal release or overall application readiness.

### Quickstart

**Historical reference only — do not execute.** The full [original Quickstart at C](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/blob/b6d98fec81a84c8e4cf88824c3d957e8cc072ecf/README.md#quickstart) preserves the actual PowerShell blocks, prerequisites and teardown contract. Its historical QEL-7 local execution does not authorize or verify a fresh run. The [local checks guide](./docs/local-checks.md) is likewise reference material, not execution authority.

<details>
<summary><strong>Technical controls, historical verification and original documentation</strong></summary>

### Actual Execution Evidence

The [complete previous README at C](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/blob/b6d98fec81a84c8e4cf88824c3d957e8cc072ecf/README.md) retains the full technical guide, repository structure, earlier cases, detailed historical results and limitations. The [earlier hosted baseline](./evidence/README.md#hosted-baseline) remains a separate record at `a18f6d6517235f5a89e8717f11ceb94165e51913`, run `45060111440`, attempt 1. Its artifact was independently retrieved on 22 November 2026; no fresh retrieval is claimed.

The local k6 sequence used project `qel2-94b0e5a46ffb445c97d6ad4745233458`: baseline 10 requests, 70 passing checks and zero HTTP failures; incompatible content 50 passing and 20 expected failed checks; recovery 70 passing. The later accessibility transcript `qel3-46417977dfa743dc9fbe48e604f5e123` tested `9dfd27d30eb0834a3304a103768760e5426ad0f0`. The earlier controlled accessibility/CSP case `4ea8a3e2f1214b908a9a3c70111b12c0` retains its own dirty-base revision and source fingerprint, receipts and native exits. The earlier missing searchbox name and critical axe `label` finding affected four search states; catalogue and keyboard checks still passed. Raw equivalence of the two accessibility records is `UNKNOWN`; primary native bytes were `NOT_INSPECTED` in R10. Neither local record is a B receipt.

The historical ZAP remediation records rule `10021` for missing `X-Content-Type-Options` on `/` and `/search`. [Commit 2d0ceec](https://github.com/Yeromenko-Kateryna/quality-engineering-lab/commit/2d0ceecdf24c0426a000920cd0e5dc8b694ff3ed) added the Fastify `nosniff` hook. The documented local rerun and earlier hosted baseline recorded no findings on those examined routes. This is a scoped historical remediation, not a claim that the application is vulnerability-free. [Triage history](./docs/cases/controlled-regressions.md#historical-zap-rule-10021-remediation)

All original execution boundaries and evidence limitations remain binding. The archived technical material is not a runnable showcase or authorization to perform any operation.

</details>

<h3>About This Portfolio<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

Personal learning project developed with substantial AI assistance, presented with revision-specific evidence and explicit limitations.

**Kateryna Yeromenko** · Junior QA Engineer / Test Automation

[Back to the QA portfolio](https://github.com/Yeromenko-Kateryna)
