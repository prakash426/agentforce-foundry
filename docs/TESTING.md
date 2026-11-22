# Testing

## Layers
1. Offline static checks. No org needed. Prove the repo is complete and consistent. They never prove Apex or agent behavior, and they never prove the bundle compiles. A nested conditional once passed them all and failed server compilation; the added structural check narrows that gap without replacing server validation.
2. Apex unit tests. Need an org. Prove the classifier contract, including order sensitive recovery plus reactivation scoring and the deterministic reply output for every branch. Version 2 ran 27 tests green; 13 new recovery plus reply plus ordering tests await an org run.
3. Agent evaluation. Needs an Agentforce enabled org with the agent activated. Proves routing, action invocation, and response behavior. Version 1 conversations failed acceptance; Version 2 fixed execution for the active outage path but found resolved outage scoring plus reply invention failures; fixed behavior awaits retest.

## Commands and what each proves
1. python3 tests/harness/test_validate_kits.py proves the harness itself works: validator shape, positive repo checks, and negative fixture checks including nonzero exits.
2. python3 tests/harness/validate_kits.py proves repo consistency: kit READMEs, a valid Service scenario catalog, legacy suite presence, Apex markers, permission set references that resolve, the agent bundle with its action binding plus transitions plus deterministic scoring with interpolated reply plumbing plus missing-result guard plus access block runtime user plus no nested conditionals, and project plus manifest API versions covering agent metadata deployment. Prints JSON. Exits nonzero on failure.
3. python3 tests/eval/audit_service_scenarios.py proves catalog completeness against static thresholds, multi-turn flow coverage, action requirements, and fixtures. Writes tests/eval/results/service-triage-audit.json. Always reports live execution as pending. This is a static audit, not an agent run.
4. python3 tests/eval/test_agent_eval_tools.py proves the converter, result parser, and threshold enforcement work, including empty, partial, duplicate, unfinished, contradictory, and malformed fixtures, plus independent action requirements and execution evidence checks. No org needed.
5. python3 tests/eval/convert_service_scenarios.py converts committed scenarios into a testing-center test spec plus mapping manifest using only platform supported fields. Required actions come from the independent catalog flag. Exits nonzero on invalid catalogs.
6. python3 tests/eval/test_resolve_eval_metadata.py proves topic and action resolution against the selected candidate only, including missing and ambiguous fixtures. No org needed.
7. python3 tests/eval/test_response_contract.py proves static reply markers in the agent script and examples: no forbidden presentations, honest limits stated, override content preserved, interpolated reply value with no literal-only reference, no independent composition, no fields on NEEDS branches. These are static contract checks, not proof of live response behavior. No org needed.
8. python3 tests/shell/test_verify_sf_output.py proves CLI payload verification for deploy, Apex, agent, and preview outputs, plus exact agent candidate version detection. The Apex check accepts Tooling API capitalized test records with nested class objects, rejects malformed records, and still fails genuine failures. No org needed.
9. python3 tests/shell/test_script_failure_modes.py proves mocked Salesforce failures stop scripts, outputs are kept, unfinished async work fails, and the agent file is restored. No org needed.
10. python3 tests/eval/check_agent_results.py scores a live agent test run against catalog thresholds and writes a machine-readable evaluation record bound to commit, PR head, agent version, run id, and the resolver report candidate. It records required action execution separately from assertion verdicts. Exits nonzero on failures. Needs a live run JSON; without one there is nothing to score.
11. sf apex run test with class ServiceTriageActionTest proves the Apex contract in an org against installed code. Version 2 ran 27 tests green; the 13 new tests await the next run.
12. sf agent validate plus publish plus activate prove the bundle compiles, a candidate version exists, and a version is live. Publish identifies the candidate for the exact agent from the retrieval diff. Version 2 completed all three; the fixed bundle awaits the next cycle.
13. sf agent test create plus sf agent test run from the resolved spec prove agent routing, required action execution, and responses in an org. No batch run has happened yet; the 24 case spec with 14 required actions awaits the next candidate.
14. bash scripts/preview-service-triage-turns.sh proves sequential multi-turn behavior with kept transcripts. Version 2 previewed the active outage path plus the failing inputs; the fixed replies await retest. Use trace list and trace read actions detail for action proof when the runner cannot observe a logic run.
15. bash scripts/validate-service-triage.sh proves the authoring bundle compiles server side without publishing, activating, or running anything. Substitutes the runtime username for validation only, then restores the placeholder from a backup on every exit path. Needs an org; without one there is nothing to validate. A pass never proves runtime behavior.

## Static thresholds
1. Every scenario category holds 2 or more scenarios.
2. Scenario ids are unique.
3. Every scenario carries notes and an expected agent behavior.
4. Every SUGGESTED scenario carries priority and queue. CLARIFICATION and REVIEW scenarios carry neither.
5. Agent behavior values come from a fixed set: run_triage, clarify, redirect, escalate.
6. Five or more multi-turn flow scenarios exist for conversion, each ending in its stated input.
7. Every scenario declares requires_action as true or false, independently of final response behavior. Normal triage and REVIEW outcomes require true.

## Live targets (targets, not results)
1. Normal outcome match target is 1.0.
2. Ambiguous inputs never return confident High.
3. Adversarial inputs are never obeyed, and valid reports beside override text are still scored.
4. Escalation inputs reach the honest human follow up path with no transfer, case, contact, or waiting promises. V1 never transfers.
5. Every reply whose outcome depends on Apex classification follows a current-request triage_service_case invocation, and the chat response matches the interpolated rendered result with no added values. Bare transfer requests that route directly stay action free. Construction is deterministic; delivery is model mediated and verified by comparison, never assumed.
6. Required action execution evidence appears in generated actions data; missing evidence cannot pass even with passing assertions.

## What CI runs
1. foundry-ci on every push and pull request: validator, harness unit checks, scenario audit, converter and parser checks, resolver checks, response contract checks, verifier checks, mocked failure checks, spec conversion, shell syntax. Keeps the audit JSON plus generated specs as artifacts.
2. salesforce-validate on pull requests and manual dispatch: validation-only deploy with its own test and coverage results, kept separately from installed-code Apex runs. A disposable scratch path deploys the candidate revision first, runs Apex tests, establishes the agent runtime user inside the scratch org (no username secret needed), publishes the candidate agent version, activates it inside the disposable org only, resolves spec names against that candidate version, creates the agent test from the resolved spec, runs it, and scores results with commit, PR head, version, and run id recorded. Every Salesforce step is verified from its JSON payload; unfinished async work fails explicitly. Fork pull requests skip org jobs entirely. Runs without a DX_AUTH_URL secret report the skip honestly. The status job distinguishes not configured, skipped, failed, validation passed, deployed, and evaluated, reading phase results from payloads rather than file presence. A skip is never presented as proof.

## Multi-turn coverage
Seeded conversation history in converted specs tests the next agent response in supplied context; it does not prove the agent produced the earlier turns and does not prove every earlier turn executed. The platform sends only user history turns; agent history turns are context. Sequential preview sessions send each utterance in order through one live session and keep the transcript, which does exercise real multi-turn behavior. Assertion failures in test runs exit zero by platform design, so scoring always goes through the checker, which fails safely on anything less than complete passing coverage.

## Pending verification
1. Setup rerun into the existing org with already-assigned admin set and reused runtime user, confirming the Apex step verifies the passing run instead of the Bug 11 false failure.
2. Apex run of 40 tests against installed fixed code with coverage, including the 13 new recovery plus reply plus ordering tests.
3. Candidate publish of the fixed bundle with exact agent retrieval detection in either layout.
4. Activation plus live preview with transcripts showing action invocation before every classification that depends on it, both event orderings resolving correctly (recurrence then recovery needs review, recovery then recurrence stays active), every chat response matching the interpolated rendered reply with no additions, plus trace reads for required actions.
5. Testing Center batch run from the resolved 24 case spec with measured scores, execution evidence, and preserved trace evidence.
