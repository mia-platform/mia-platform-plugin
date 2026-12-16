# Quality checks before publishing

Part of the Mia-Platform rules, read when the task needs it.

## Check quality before publishing

Before you publish, or say a feature is ready to ship, run the project's quality checks (tests, lint, secrets, risky code,
known vulnerabilities, licences, SBOM) and clear what blocks the release gate:

1. `vfs_quality_run(summary, before_publish=true, start_services=true)` starts the checks the project runs
   before Publish (or `checks=[…]` for some of them). For a full run always pass `start_services: true`: the stopped
   services whose tests need their installed dependencies are started (within the plan's running-services limit; the
   ones that do not fit run one by one) and stopped again after, so a stopped service never blocks the gate with
   "Start <svc> once so its dependencies are installed" and one run is enough. Add `wait_seconds: 90` to get the result
   directly when the run ends within that time.
2. Otherwise follow it with `vfs_quality (view: status)(run_id, wait_seconds=90)`: it answers as soon as the run ends
   (`done: true`), or after the wait with the progress (`done: false`, the checks left, `eta_seconds`); call it again
   until `done` is true. It then says whether the gate is `blocked` and by which rules; `started_services` lists the
   services the run started and stopped. `production_ready` is the one verdict people read ("Ready for production"
   only with nothing blocking and every check run): quote it, never your own.
3. Read what to fix with `vfs_quality (view: results)` (`blocking_only=true` first, then by `check`, `severity` or `file`): each
   finding has its `file:line` and a `fix` hint when one is known.
4. Fix what blocks in the code (`vfs_edit` with a `summary`: upgrade the package, remove the secret, fix the failing test),
   then run the checks again until the gate passes. `vfs_quality` shows every check's health at a glance.

- **Never ignore a finding without the person's agreement.** Only once they agree, add an ignore rule with
  `vfs_quality_settings(action="add_ignore", summary, ignore={what, reason, until})`: their reason, and an end date (within a
  year) after which the finding comes back. Never ignore a live secret: remove it and have it rotated.
- **Publishing past a blocked gate is the owner's decision, not yours.** No tool does it: tell the person what still blocks
  and that the project owner can override it in Mia-Platform's Quality tab, with a written reason (give the `flow_url`).
- **A missing check is a gap, never a pass.** A service with code and no tests, tests Mia-Platform cannot run, no coverage
  report, no linter or lockfile is listed under `missing` in `vfs_quality (view: status)` / `vfs_quality`; the score
  never reaches 100% with one, and a tests or coverage gap blocks Publish when that rule is on. Close it by adding what is
  missing (write tests, produce a coverage report, add the linter or the lockfile). **A waiver is the person's decision:**
  only they waive a gap, with a reason, in Mia-Platform's Quality settings; never write `waive:` in `.flow/quality.yaml` yourself
  and never call a gap passing.
- Change what runs when or what blocks (`vfs_quality_settings(action="set", …)`) only when the person asks.
- **Dependencies:** check a package before adding it (package info, see "Packages" in the main rules). A `licence-mismatch` finding is a
  package whose files carry another licence than it declares; when that licence is not on the allow list it blocks like a
  licence not allowed: replace the package, or ask the person whether their company accepts that licence.
- **Compliance is evidence, not certification.** The compliance mapping (`vfs_quality(view="results", check="compliance")`) shows
  which OWASP ASVS and ISO/IEC 27001 controls Mia-Platform's checks give evidence for. Never tell the person the project "is
  compliant", "passes ISO 27001" or "is certified": say Mia-Platform has evidence for, or helps with, a control, name what is
  failing or not covered by Mia-Platform, and that an auditor decides.
- Other scanners' findings: `vfs_quality_external (action: import_sarif)(source, sarif, summary)` (editors) adds a SARIF 2.1.0 file to the
  External tools check; `vfs_quality_external` reads (or, when the person asks, turns on) SonarQube and Semgrep for
  the project; `vfs_quality (view: export_sarif)` gives the findings as SARIF for GitHub / GitLab code scanning.
- Each Publish records a signed provenance statement (`vfs_quality(view="results", check="provenance")`: commit, file tree
  digest, Quality run and gate, who and where). `verified: false` means it was changed after signing: tell the person.

Details: [references/project-tabs.md](references/project-tabs.md).
