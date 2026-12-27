# Establish a trustworthy starting point

Pick a maturity **and** a layout. A mature monorepo needs both rows.

| Situation | First useful work | Watch for |
|---|---|---|
| New project | Put a representative feature, build, focused test, lint, type checks and CI in the scaffold. Review the example before repeating it. | A bad first pattern gets copied throughout the repository. |
| Existing project | Reproduce the supported baseline in a clean, authorized environment. Identify risky areas and add characterization checks around the first narrow change when approved. | Stale instructions, implicit local state, unowned dependencies, pre-existing failures. |
| Monorepo | Keep shared facts at the root and package-specific exceptions, owners and test commands near their code. | A package passes independently while a consumer breaks. |
| Multi-repo | Map owning repositories, contract sources, version compatibility and deployment order. Keep local commands local. | A green service suite says little about a client still on the previous schema. |

## Feedback a person can reproduce

Check the supported tool versions, lockfile, environment-variable names without values, required services, fixture ownership and generated artifacts. A successful run on one developer's long-lived checkout is not proof of clean setup. Look for evidence that a fresh shell in the same environment can run the intended check or use the required service. Installation alone leaves usability unverified. If setup is not authorized, inspect configuration and label runtime behavior unverified.

Offer one reliable verification entry point plus a fast focused path. Document the required directory and prerequisites. Record the actual test names or counts, skips, retries, status and first actionable failure. When tests are expected, an empty selection must not masquerade as success. Compare with CI's versions, fixtures, flags and strictness. Inspect whether that job is required at merge; do not infer enforcement from the existence of YAML.

For an approved setup change, demonstrate a known failure in a disposable fixture, then a passing case. Avoid weakening assertions or excluding the measured workload. Assign owners to the bootstrap, examples and cross-repo contracts. Revisit them when a client, runtime or dependency changes.
