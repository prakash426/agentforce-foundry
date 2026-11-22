# Evidence: Service Triage review fixes, round three

Handoff: third review round on agentforce-foundry PR 5, Service Triage scope.
Branch: feature/service-triage-complete into foundry-features.
Pull request: https://github.com/prakash426/agentforce-foundry/pull/5
Reviewed head at round start: 155995d4f18b862c7b7fb15d6e7c0558c1a40d6c (no newer work).
Round three fix commit: 1e53a4e8654b7d546390e7ad7cfc335aad773119.
Verified source commit for this record: 1e53a4e8654b7d546390e7ad7cfc335aad773119.
This record was committed afterward as an evidence only commit; see the pull request commits for that commit itself. All verification below covers the source tree at 1e53a4e, not the evidence commit.

## Findings mapped to fixes and verification
1. Agent user setup and permission claims. New scripts/setup-agent-user.sh creates a runtime user with the supported CLI command (capturing the actual username from JSON) or verifies a supplied existing user for active status, Einstein Agent User profile, and the three platform permission sets, then assigns the custom Service permission set to that user. The setup script establishes the user before validation, always resolves the placeholder with the established name, restores the file afterward, and stops before validation when user setup fails. CI creates the user inside the disposable scratch org, so no username secret is needed or read. README, kit guide, and architecture now state the profile, license, platform, and custom requirements, replacing the Apex only claim. Verified by 8 new verifier tests plus 11 new mocked script tests covering creation, verification, missing, inactive, wrong profile, missing platform sets, failed creation, failed assignment, publish blocking, and end to end creation.
2. Sequential preview arguments. The preview script now builds separate argument arrays for start (identity plus action mode) and send (identity plus session only), validates TARGET and ACTIONS before starting, passes identity to session end, tracks turn and cleanup failures separately, and preserves transcripts in all paths. Substring checks stay labeled as smoke checks. Verified by 6 new mocked tests across published, live bundle, and simulated bundle modes, invalid modes, failed send with cleanup, and smoke miss behavior, with the fake CLI rejecting mode flags on send and identity omissions per command sources.
3. Candidate-scoped resolution. The resolver now requires agent plus version, follows the selected BotVersion through its planner to reachable topics and actions only, rejects names that exist solely in another agent or version, and fails on missing, ambiguous, malformed, or dangling references with no project-wide fallback. The report records the candidate, planner, traversed files, and per-case decisions. Setup and CI pass the verified candidate identity; the checker cross-checks the resolver report candidate against the evaluated one. The documented limit stands: legacy results do not independently expose the executed version, and operator assertion is never described as verified identity. Verified by 12 rewritten resolver tests plus 2 new checker cross-check tests.

## Local checks (repo tree at 1e53a4e, run 2026-11-07 06:55 UTC)
1. python3 tests/harness/validate_kits.py exit 0. Eight checks ok, including shell scripts (now five) and docs consistency.
2. python3 tests/harness/test_validate_kits.py exit 0. Twenty-two tests ok.
3. python3 tests/eval/audit_service_scenarios.py exit 0. Nine audit checks ok. Live execution reported pending by the runner itself.
4. python3 tests/eval/test_agent_eval_tools.py exit 0. Thirty-nine tests ok (prior thirty-seven preserved plus two resolver report cross-checks).
5. python3 tests/eval/test_resolve_eval_metadata.py exit 0. Twelve tests ok, rewritten for candidate scoping.
6. python3 tests/shell/test_verify_sf_output.py exit 0. Thirty-four tests ok (prior twenty-six preserved plus eight agent user checks).
7. python3 tests/shell/test_script_failure_modes.py exit 0. Twenty-six tests ok (prior nine preserved; eleven user setup plus six preview added).
8. Python total: 133 tests passing (102 from the prior review preserved, 31 added). Every suite exercises meaningful failures: empty and partial coverage, contradictory scorers, unfinished runs, mapping mismatches, CLI payload rejections, mocked command failures, and restoration checks.
9. python3 tests/eval/convert_service_scenarios.py exit 0. Seventeen cases converted using only verified spec fields.
10. Bash syntax checks on all five org scripts plus the shared helper plus the fake CLI exit 0.
11. actionlint 1.7.12 on both workflow files exit 0 with no findings.
12. JSON parse ok for scratch def, sfdx-project, service catalog, fixtures, turns, and the legacy sample. Manifest XML parses.
13. Double hyphen scan clean in prose. Markdown table separators in the README are required syntax, not prose.
14. sf org list shows no authorized orgs in this environment, so all org gated layers stay pending honestly.

## CI results
1. foundry-ci push run https://github.com/prakash426/agentforce-foundry/actions/runs/42349324676 success on 1e53a4e.
2. foundry-ci pull request run https://github.com/prakash426/agentforce-foundry/actions/runs/42349328230 success on 1e53a4e. All offline suites, spec conversion, shell syntax, artifacts kept.
3. salesforce pull request run https://github.com/prakash426/agentforce-foundry/actions/runs/42349328351 success on 1e53a4e. No DX_AUTH_URL secret present, so validation and scratch jobs reported not configured honestly. This is a verified honest skip, not validation or deployment proof.

## Verification layers, separated honestly
1. Offline verification: done and green, locally and in CI. Proves structure, schemas, references, transitions, harness behavior, converter, candidate-scoped resolver, parser, thresholds, CLI payload verification, script failure handling, and workflow lint.
2. Apex execution: not run. No authorized org exists in this environment. Twenty-five Apex tests are committed and await a first org run against installed code.
3. Deployment validation: not run. Same reason. The validation only job is ready in CI behind the secret gate with payload verification.
4. Actual deployment: not run. Nothing has been installed anywhere.
5. Agent user setup: not run against a real org. Creation and verification paths are automated and mocked; the first real user creation awaits an eligible org.
6. Publishing: not run. The publish step with version diffing is automated but has never executed.
7. Activation: pending by design in the user org.
8. Agent evaluation: not run. No live conversation has happened. The static audit plus converter plus resolver plus checker are proven offline; the live run from the resolved spec awaits an eligible org.
9. Sequential preview: not run. Script, modes, and turn fixtures are committed and mocked; no session has started.

## Manual org verification: deferred
The user postponed org testing. Nothing below blocks this review; follow it later in order.
1. Add a DX_AUTH_URL repository secret from a Dev Hub capable org and rerun the salesforce workflow from the PR to get the first validation only results plus disposable scratch results (user creation, publish, disposable activation, evaluation).
2. In an Agentforce enabled org: run DEV_HUB=my-hub bash scripts/setup-service-triage.sh (or USE_EXISTING_ORG=1 ORG_ALIAS=my-dev-org for an existing org). The script creates the runtime user automatically, or export AGENT_USER to verify an existing one.
3. Activate a published agent version explicitly.
4. Preview one live conversation with tests/fixtures/service-triage-inputs.json, or run ORG_ALIAS=my-org bash scripts/preview-service-triage-turns.sh (published, live bundle, or simulated bundle) and compare transcripts against the illustrative examples in the README.
5. Run ORG_ALIAS=my-org AGENT_VERSION=<N> RUN_TEST=1 bash scripts/create-service-triage-test.sh, then keep the evaluation record with commit, version, and run id.
6. Convert the first measured run into updated docs: replace illustrative labels with executed evidence.
7. Cleanup: delete scratch orgs when finished.

## Known limitations and unresolved items
1. Agent bundle syntax follows official template patterns and locally verified command shapes but has never compiled server side. First validate may surface schema corrections.
2. Queue labels are suggestions, never validated against any org.
3. Negation and uncertainty word lists are heuristics. Measured runs may require tuning.
4. Custom JSONPath evaluations ship empty; they need generated data from a first verbose run.
5. Legacy evaluation results expose the subject but not the tested version; version binding rests on recorded activation plus disposable org exclusivity, stated in every evaluation record.
6. Substring smoke checks in preview transcripts are signals, not semantic proof; wording may need tuning after the first measured run.
7. Agent user creation needs the Einstein Agent User profile with available licenses in the target org; provisioning comes from Agentforce enablement.
8. English only. No record writes in v1 by design. No human transfer in v1 by design.
9. No Salesforce org is authorized in this environment, so all org gated proof is pending.

## Branch target note
PR 5 targets foundry-features, the shared integration branch, not main. That matches the repo flow: feature branches merge into foundry-features for joint review, then foundry-features merges to main once kits are verified together. These fixes travel with PR 5 into foundry-features and reach main through that later integration merge.

## Sources inspected in round three
1. CLI reference plus installed help for org create agent-user on 2.145.6 and on the pinned CI 2.157.8 (flags, profile, permission sets, license checks).
2. Installed @salesforce/plugin-org agent-user command source: result fields, license and profile verification, permission set assignment.
3. Official plugin-agent command sources for preview start, send, and end: accepted flags, required identity, result shapes.
4. Installed @salesforce/agents sources for BotVersion, planner bundle, plugin, and function reference structures used by candidate scoping.
5. actionlint 1.7.12 findings on the workflow files (none).

## Addendum: first live run notes, 2026-11-08 (after round three)

First setup attempt ran against an existing Agentforce enabled Developer
Edition org. No usernames or org identifiers are recorded here; run
captures stayed local and uncommitted.

1. Stream pollution bug, found at setup step 1. The CLI printed an update
   notice into the merged capture file and the verifier rejected the
   payload. Fixed by splitting stdout from stderr in the step helper
   (stderr now goes to a `.err` sidecar) plus preamble tolerance in the
   verifier, which still rejects trailing garbage and pure garbage.
   Covered by 4 verifier tests and 2 mocked script tests.
2. Live progress on the rerun: dependency deploy Succeeded, admin
   permission set assigned, agent runtime user created with the custom
   permission set, and the agent file restored to its placeholder after
   the stop. Deploy, permission, and user creation paths are now proven
   against a real org.
3. CLI floor discovery at the validate step. CLI 2.145.6 (plugin-agent
   1.44.5) has no validate, publish, activate, or preview session
   commands, so validation stopped with a "not a sf command" error.
   Verified via npm inspection that the pinned CLI 2.157.8 (plugin-agent
   2.2.3) ships all six lifecycle commands, and that every flag shape in
   the scripts matches the plugin sources for 2.2.3 and 2.2.4. Added a
   capability gate that probes the required commands before any org
   mutation and stops with update guidance, covered by 2 mocked script
   tests. Minimum CLI is now 2.157.8 in the README and kit guide.
4. Python total is now 141 tests passing (133 from round three plus 8
   added here). Full offline suite green after the final edit.
5. Still pending: rerun setup on CLI 2.157.8 or newer following
   docs/MANUAL_ORG_TEST.md, then activate, preview, and evaluate. The
   rerun should reuse the created runtime user through `AGENT_USER` to
   avoid duplicates.

## Addendum: acceptance-failure fixes, offline verification

Branch `bug-fixes` (from `foundry-features`) into `foundry-features`,
with four focused fix branches merged in order. Fix branches share
the `bug-fixes-` prefix and parentage for grouping; git refs cannot
nest a branch under another branch name, so `bug-fixes/01-...` style
nesting was not possible. No org was touched; no version was
published, activated, or deployed from this work. Live retest is
pending user authorization after independent review.

Fix commits:
- 3027d61 admin permset idempotency
  (`bug-fixes-01-admin-permset`).
- 0e7504f dual retrieval layouts
  (`bug-fixes-02-metadata-layout`).
- cec29a8 deterministic scoring plus exact outputs
  (`bug-fixes-03-triage-execution`).
- de97952 honest limits plus override preservation
  (`bug-fixes-04-honest-responses`).

Offline verification on the merged integration tree plus docs
(run 2026-11-11 19:22 UTC, all exit zero):
- validate_kits.py ok, including deterministic scoring markers.
- test_validate_kits.py: 24 tests ok.
- audit_service_scenarios.py ok on 20 scenarios.
- test_agent_eval_tools.py: 39 tests ok.
- test_resolve_eval_metadata.py: 16 tests ok (both layouts).
- test_response_contract.py: 4 tests ok.
- test_verify_sf_output.py: 47 tests ok.
- test_script_failure_modes.py: 35 tests ok.
- Python total: 165 tests passing.
- Bash syntax checks on all org scripts plus helpers plus fake CLI.
- Catalog converts to 20 cases; resolver reports layout per candidate.
- No double hyphens in prose (verified by scan).

Apex: 27 tests committed (25 prior plus 2 uncertainty). Source checks
ran offline only; org execution of the 2 new tests is pending. No
Python copy of Apex logic was substituted for execution.

Live retest pending: staged existing-org procedure in
docs/MANUAL_ORG_TEST.md with checkpoints for setup rerun, action
invocation traces, exact reply values, honest limits, uncertainty,
and override handling. Transcripts and trace evidence must be
preserved with the run record. See docs/BUG_MATRIX.md for the
bug-to-regression map. Old Version 1 conversation behavior is failed
acceptance testing; nothing here claims org verification of fixes.

Remaining limitations: deterministic Agent Script logic follows
documented semantics but has not compiled server side; the rewritten
bundle shape awaits first validate. Publish JSON carries no version,
so candidate identity still rests on retrieval diff plus resolver
report plus recorded activation. Custom JSONPath evaluations ship
empty. Legacy results expose subject but not version.

## Addendum: PR 7 review findings fix, offline verification

Branch `bug-fixes` into `foundry-features`.
Pull request: https://github.com/prakash426/agentforce-foundry/pull/7
Reviewed head at round start: 28f5c2b99a6a94cefeb6f03cc218c72e217205ce
(PR head, no newer work).
Fix commit: 24d10f88c6d5129b783388feb94ceb821486f97c.
Verified source commit for this record: 24d10f88c6d5129b783388feb94ceb821486f97c.
This record was committed afterward as an evidence only commit; see
the pull request commits for that commit itself. All verification
below covers the source tree at 24d10f8, not the evidence commit.
Two whitespace only uncommitted files in the working tree (the agent
bundle meta plus the Apex class meta) predate this work and are not
part of the verified commit. No org was touched; nothing was
published, activated, deployed, or queried in MIBServiceAgentOrg.

## Findings mapped to fixes and verification

1. Exact agent candidate detection. Publish diff now requires the
   expected agent identity, filters current layout tokens on exact
   identity before diffing, treats scoped legacy tokens as the
   expected agent, rejects removed versions as conflicting, and
   reports exactly one new version without blind highest version
   choice. Setup script plus scratch CI pass the identity.
   Provenance from source commit through published candidate,
   activation, resolver report, and evaluation is preserved.
   Verified by 11 new verifier cases plus 6 updated publish diff
   cases: exact two agent collision, other agent publishing alone,
   two agents adding the same number, multiple new versions, missing
   selected agent, legacy plus current plus mixed layouts, similar
   names, conflicting removed versions, malformed tokens, no blind
   highest version, missing flag, invalid identity.
2. Response contract suite in CI. The four locally passing contract
   tests now run as a required foundry-ci step after the resolver
   checks, so a failure fails the offline job. README quickstart
   plus layers table plus testing guide now list the suite
   accurately as static contract checks, never as live proof. No
   assertions changed. Verified by local run plus CI log inspection
   showing the step executing with 4 tests OK in both revised runs.
3. Independent action requirements. The catalog adds a requires_action
   flag for every scenario. Normal triage plus REVIEW outcomes
   require true; bare transfer plus directly routed clarify plus
   redirect cases stay false. The converter emits expected actions
   from the flag and records the requirement in the mapping. The
   resolver checks mapping against spec and resolves required
   actions against the selected candidate only. The checker verifies
   required actions in generated actions data and records execution
   plus assertion results separately; missing evidence cannot pass.
   Priority and queue rules unchanged. Seeded history is documented
   as context that never proves earlier execution. The trace list
   plus trace read actions path is documented for logic run proof;
   no invented spec fields are used. Verified by 9 converter cases
   (normal, uncertainty, override, bare transfer, field rules,
   invalid plus contradictory), 4 execution evidence cases (missing
   fails, action free passes, JSON evidence, similar names), 3
   resolver cases (review resolves, outside candidate fails,
   mapping mismatch fails), 4 harness negatives, and 2 mapping
   consistency cases.

## Local checks (repo tree at 24d10f8, run 2026-11-15 05:22 UTC)

1. python3 tests/harness/validate_kits.py exit 0. Eight checks ok,
   including service catalog with action requirements plus docs
   consistency over 19 real paths.
2. python3 tests/harness/test_validate_kits.py exit 0. Twenty eight
   tests ok (24 prior preserved plus 4 action requirement negatives).
3. python3 tests/eval/audit_service_scenarios.py exit 0. Ten audit
   checks ok (9 prior plus action requirements). Live execution
   reported pending by the runner itself.
4. python3 tests/eval/test_agent_eval_tools.py exit 0. Fifty four
   tests ok (39 prior preserved plus 15: 2 mapping consistency, 9
   action requirements, 4 execution evidence).
5. python3 tests/eval/test_resolve_eval_metadata.py exit 0. Nineteen
   tests ok (16 prior preserved plus 3 required action resolution).
6. python3 tests/eval/test_response_contract.py exit 0. Four tests ok,
   assertions unchanged.
7. python3 tests/shell/test_verify_sf_output.py exit 0. Fifty eight
   tests ok (47 prior preserved with 6 publish diff cases updated to
   the required identity flag, plus 11 new exact agent cases).
8. python3 tests/shell/test_script_failure_modes.py exit 0. Thirty
   five tests ok, preserved.
9. Python total: 198 tests passing (165 prior preserved, 33 added).
   Every suite exercises meaningful failures: empty and partial
   coverage, contradictory scorers, unfinished runs, mapping
   mismatches, missing execution evidence, CLI payload rejections,
   mocked command failures, and restoration checks.
10. python3 tests/eval/convert_service_scenarios.py exit 0. Twenty
    cases converted, ten requiring the action and ten action free.
11. Resolver check on the real catalog against local version 1
    metadata exit 0. Twenty cases resolved with layout
    agent-definition-version.
12. Bash syntax checks on all five org scripts plus the shared helper
    plus the fake CLI exit 0.
13. actionlint 1.7.12 on both workflow files exit 0 with no findings.
14. JSON parse ok for scratch def, sfdx-project, service catalog,
    fixtures, turns, and the legacy sample. Manifest XML parses.
15. Double hyphen scan clean in prose. Markdown table separators plus
    command flags are required syntax, not prose.
16. No org is authorized in this environment, so all org gated layers
    stay pending honestly. MIBServiceAgentOrg was never connected,
    deployed to, published in, activated in, or modified.

## CI results (all on 24d10f8, inspected via jobs plus logs)

1. foundry-ci pull request run
   https://github.com/prakash426/agentforce-foundry/actions/runs/43680648705
   success, created 2026-11-15T05:20:23Z. Offline job success with
   every step green including run response contract checks. Logs
   show the contract command executing with Ran 4 tests OK. Suite
   counts in logs match local runs exactly: 28, 54, 19, 4, 58, 35.
   Artifact service-triage-audit kept and not expired.
2. foundry-ci push run
   https://github.com/prakash426/agentforce-foundry/actions/runs/43680645491
   success, created 2026-11-15T05:20:20Z. Offline job success with
   the contract step green.
3. salesforce-validate pull request run
   https://github.com/prakash426/agentforce-foundry/actions/runs/43680648683
   success, created 2026-11-15T05:20:23Z. No DX_AUTH_URL secret
   present, so validation plus scratch steps skipped and the status
   job reported not configured honestly with This is not deployment
   proof messaging. This is a verified honest skip, not validation
   or deployment proof.

## Verification layers, separated honestly

1. Offline verification: done and green, locally and in CI. Proves
   structure, schemas, references, transitions, harness behavior,
   converter with independent action requirements, candidate scoped
   resolver, parser with execution evidence checks, thresholds,
   static reply markers, CLI payload verification with exact agent
   detection, script failure handling, and workflow lint.
2. Apex execution: not run. No authorized org exists in this
   environment. Twenty seven Apex tests are committed and await an
   org run against installed code, including the 2 new uncertainty
   tests.
3. Deployment validation: not run. Same reason. The validation only
   job is ready in CI behind the secret gate with payload
   verification.
4. Actual deployment: not run. Nothing has been installed anywhere.
5. Agent user setup: not run against a real org in this round. Prior
   live progress (deploy, permission, user creation) stands as
   observed; the rerun path with the exact agent fix awaits the
   staged retest.
6. Publishing: not run in this round. The publish step with exact
   agent version diffing is automated and mocked but has never
   executed against a real org with the new flag.
7. Activation: pending by design in the user org.
8. Agent evaluation: not run. No live conversation has happened. The
   static audit plus converter plus resolver plus checker are proven
   offline; the live run from the resolved spec with required action
   checks awaits an eligible org.
9. Sequential preview: not run. Script, modes, and turn fixtures are
   committed and mocked; no session has started. Trace reads for
   action proof await the first measured session.

## Failures and corrections

Pre-fix reproductions (expected failures, corrected by the fixes,
not verification failures): publish diff on the exact two agent
collision reported none before the fix and v2 after; the converter
emitted empty actions for REVIEW cases before the fix and the triage
action after. No post-fix verification failures occurred. Every
local suite passed on the full run after the final edit, and every
CI job succeeded on the pushed commit. No test was weakened or
removed to obtain green. Initial GitHub CLI list commands timed out
against the API; inspection proceeded through direct REST calls with
the same credentials and succeeded.

## Manual org verification: deferred

The user will retest after independent review. Nothing below blocks
this review; follow the staged procedure in docs/MANUAL_ORG_TEST.md
later in order, reusing the existing org plus runtime user.

## Known limitations and unresolved items

1. The rewritten agent bundle follows documented Agent Script
   semantics but has never compiled server side. First validate may
   surface schema corrections. It still awaits execution in the user
   org.
2. The 2 new Apex uncertainty tests still await execution in the user
   org with the other 25.
3. Queue labels are suggestions, never validated against any org.
4. Negation and uncertainty word lists are heuristics. Measured runs
   may require tuning.
5. Custom JSONPath evaluations ship empty; they need generated data
   from a first verbose run.
6. Logic run observability in the selected runner is unproven until
   the first measured run. If a required action is absent from
   invoked actions despite trace evidence, use the supported trace
   path and preserve the actions detail; no invented fields apply.
7. Legacy evaluation results expose the subject but not the tested
   version; version binding rests on recorded activation plus
   disposable org exclusivity, stated in every evaluation record.
8. Substring smoke checks in preview transcripts are signals, not
   semantic proof; wording may need tuning after the first measured
   run.
9. Agent user creation needs the Einstein Agent User profile with
   available licenses in the target org; provisioning comes from
   Agentforce enablement.
10. English only. No record writes in v1 by design. No human transfer
    in v1 by design.
11. No Salesforce org is authorized in this environment, so all org
    gated proof is pending.

## Sources inspected in round four

1. Installed @salesforce/agents spec translator: empty expectedActions
   emits no action check; non-empty asserts through the planner
   actions check with includes items against invoked actions; only
   user history turns become send steps.
2. Installed @salesforce/agents test plus results plus handler
   sources: legacy result shapes with per-expectation verdicts,
   assertion failures exit zero by design, ERROR cases set the exit.
3. Installed @salesforce/agents publisher plus connection sources:
   publish retrieval selects AiAgentDefinition types at org API 68
   and above with legacy Bot types below, publish JSON carries no
   version number, versioned full name uses Agent#VersionNumber.
4. Installed @salesforce/plugin-agent command sources for publish
   authoring-bundle, activate, test run, plus trace list and trace
   read: result shapes, version flag behavior, and the actions
   detail path for execution proof.
5. Official web search over Salesforce developer plus Testing Center
   plus Trailhead materials: snippets confirm versioned agent
   metadata, expected subagent plus expected actions plus expected
   response grading, and batch run limits. Direct page fetch was
   refused with 403, so detailed semantics rest on the installed
   sources above.

## Addendum: nested if compile failure fix, offline verification

Branch `bug-fixes` into `foundry-features`.
Pull request: https://github.com/prakash426/agentforce-foundry/pull/7
User tested commit: 745b3775ef577d452051750be2b7eb470d2cdc24
(no newer work at round start; head matched).
Fix commit: cccd030e818204f7ba579df3db4dce3252abb84c.
Verified source commit for this record: cccd030e818204f7ba579df3db4dce3252abb84c.
This record was committed afterward as an evidence only commit; see
the pull request commits for that commit itself. All verification
below covers the source tree at cccd030, not the evidence commit.
This fix work never authenticated to, queried, deployed to,
published in, activated in, or otherwise touched MY ORG. The user
ran setup in their own org; local run artifacts from that attempt
were left untracked and uncommitted.

## User observed compiler failure at 745b377

Setup on the reviewed branch, reusing the existing runtime user,
reached authoring bundle validation and stopped before publishing.
The server returned CompileAgentScriptError: AgentScript does not
support nested 'if' statements, with guidance to combine conditions
with 'and'/'or' or restructure. Location line 65, column 16,
reported range lines 65-73. Exit status 1. Cleanup restored the
local agent file afterward. The CLI update notice printed alongside
is unrelated to the cause. No candidate was published, the Apex
step was never reached, and existing activated versions were
unchanged.

## Why offline checks missed it, and what changed

Prior offline checks matched content markers in the agent file and
never parsed conditional structure, so the nested shape passed
every suite. The fix replaces the nested pair with one compound
condition using `and`, keeping the run block plus all input and
output bindings with one less indent level. Scoring behavior is
preserved: run only after a subject exists and only when the
current request has not been scored. The committed tree holds one
Agent Script file and this was its only nested conditional; a file
wide search found no other `if` statements at all. Compilation
itself stays server side: installed @salesforce/agents sources show
both validate and publish compile by posting AFScript 2.0.0 content
to a server endpoint, so no official offline parser exists. The new
regression is therefore a narrow structural scan, documented as
such, never described as server side compilation.

## Fix mapped to regression

The validator now scans the agent script for indentation nested
`if` blocks and fails the bundle check with both line numbers. The
scan accepts the corrected compound condition, accepts sibling
conditionals, flags `if` under `else`, and ignores `|` prose
lines, `#` comments, and quoted strings. It flags lines 65 plus 66
on the pre-fix file, matching the server report, and stays clean
on the fixed file plus the official Local Info Agent sample. The
check runs inside the required foundry-ci offline job through both
the validator step and the harness unit step.

## Local checks (repo tree at cccd030, run 2026-11-15 16:53 UTC)

1. python3 tests/harness/validate_kits.py exit 0. Eight checks ok.
2. python3 tests/harness/test_validate_kits.py exit 0. Thirty six
   tests ok (28 prior preserved plus 8 nested conditional cases:
   1 validator integration plus 7 focused scan cases).
3. python3 tests/eval/audit_service_scenarios.py exit 0. Ten audit
   checks ok. Live execution reported pending by the runner itself.
4. python3 tests/eval/test_agent_eval_tools.py exit 0. Fifty four
   tests ok, preserved.
5. python3 tests/eval/test_resolve_eval_metadata.py exit 0. Nineteen
   tests ok, preserved.
6. python3 tests/eval/test_response_contract.py exit 0. Four tests
   ok, preserved with the edited agent file.
7. python3 tests/shell/test_verify_sf_output.py exit 0. Fifty eight
   tests ok, preserved.
8. python3 tests/shell/test_script_failure_modes.py exit 0. Thirty
   five tests ok, preserved.
9. Python total: 206 tests passing (198 prior preserved, 8 added).
10. python3 tests/eval/convert_service_scenarios.py exit 0. Twenty
    cases converted.
11. Bash syntax checks on all five org scripts plus the shared helper
    plus the fake CLI exit 0.
12. actionlint 1.7.12 on both workflow files exit 0 with no findings.
13. Double hyphen scan clean in prose.
14. No org authorized in this environment; MY ORG untouched by this
    work.

## CI results (all on cccd030, inspected via jobs plus logs)

1. foundry-ci pull request run
   https://github.com/prakash426/agentforce-foundry/actions/runs/43738100604
   success, created 2026-11-15T16:54:36Z. Offline job success.
   Logs show the harness step with Ran 36 tests OK, proving the new
   regression executed, plus the contract command with Ran 4 tests
   OK. Suite counts match local runs exactly: 36, 54, 19, 4, 58,
   35. Artifact service-triage-audit kept and not expired.
2. foundry-ci push run
   https://github.com/prakash426/agentforce-foundry/actions/runs/43738095850
   success, created 2026-11-15T16:54:33Z. Offline job success.
3. salesforce-validate pull request run
   https://github.com/prakash426/agentforce-foundry/actions/runs/43738100555
   success, created 2026-11-15T16:54:36Z. Org gated jobs success
   through the honest no secret skip path. Not validation or
   deployment proof.

## Verification layers, separated honestly

1. Offline verification: done and green, locally and in CI. The
   corrected bundle is structurally accepted; nothing here claims it
   compiles on the server.
2. Server side validation: not run. Pending the user rerun after
   independent review, starting with the validation only checkpoint
   in docs/MANUAL_ORG_TEST.md.
3. Publishing, Apex execution, activation, evaluation, preview: all
   still pending behind validation, same as before.

## Failures and corrections

The user observed server compile failure stands as the defect
record above; the fix plus regression answer it. No post-fix
verification failures occurred. No test was weakened or removed to
obtain green.

## Known limitations and unresolved items

1. The corrected bundle has never compiled server side. First
   re-validation may surface further schema corrections.
2. The nesting scan is structural only. It tracks `if`/`else`
   indentation with prose, comment, and quote handling; it is not a
   grammar parser and cannot prove compilability.
3. All round four limitations still hold: suggested queues, heuristic
   word lists, empty custom evaluations, unproven logic run
   observability, version binding through activation records,
   smoke check wording, license needs, English only, no record
   writes, no human transfer.

## Sources inspected in round five

1. Installed @salesforce/agents script agent compile source:
   compilation posts AFScript 2.0.0 content to a server endpoint;
   no offline grammar is shipped.
2. Installed @salesforce/plugin-agent validate command source: it
   calls the same server compile path.
3. Official salesforcedx-templates Local Info Agent sample,
   fetched from the template repo: single level `if` plus `else`
   usage with no nesting, consistent with the fix shape.
4. The server error guidance itself, prescribing combined
   conditions with 'and'/'or', which the fix follows exactly.

## Addendum: access migration plus API pin, offline verification

Branch `bug-fixes` into `foundry-features`.
Pull request: https://github.com/prakash426/agentforce-foundry/pull/7
Last reviewed head at round start: a0b8e0b57b414ad3a96b07c0085ba35f44ba3ed0
(no newer commits; the working tree also held the user's local
access block edit plus trailing whitespace, preserved into this fix).
Fix commit: eaed3944abbe6000a2bf982559c3783daf8a7d09.
Verified source commit for this record: eaed3944abbe6000a2bf982559c3783daf8a7d09.
This record was committed afterward as an evidence only commit; see
the pull request commits for that commit itself. All verification
below covers the source tree at eaed394, not the evidence commit.
This fix work never authenticated to, queried, deployed to,
published in, activated in, or otherwise touched MY ORG.

## User observed validation (terminal output, not author executed)

The user ran a validation only checkpoint in their development org
with the existing runtime user, on a locally modified working tree
based on 745b377, not on the unchanged PR commit. Attributed
sequence: a local editing mistake first joined `system:` and
`instructions:` onto one line and produced an unexpected syntax
compiler error; the opening lines were repaired; `default_agent_user`
was moved locally from `config` into `access`; the existing runtime
username was temporarily substituted; then `sf agent validate
authoring-bundle -n Service_Triage_Agent` against the chosen org
returned Status COMPLETED with Errors 0 in about 1.25 seconds; the
placeholder was restored afterward. The joined opening line was a
transient local editing error, never a committed defect. Success is
not attributed to the access migration alone, since the opening
syntax was repaired as well. No publishing, activation, Apex run,
or conversation testing happened in that checkpoint, and the pass
never establishes runtime behavior. No real username, credential,
or invented artifact path is recorded here. The nested if compiler
failure and its compound condition fix stand unchanged in the
record above; the checkpoint compiled that fix clean as part of the
same tree.

## Changes mapped to checks

1. Access migration. `default_agent_user` moved from `config` to a
   top-level `access` block with the reusable placeholder; the
   existing description plus other configuration preserved; `system:`
   and `instructions:` on separate lines; trailing whitespace
   removed. Scripts needed no logic change (whole file substitution
   plus backup restore are location agnostic); the mocked project
   fixture now mirrors the access shape. Verified by 8 placement
   tests: access accepted, config placement rejected as deprecated,
   missing rejected, duplicate rejected, outside access rejected,
   real username rejected, joined opening lines rejected, plus a
   committed source scan for exactly one placeholder and no email
   like strings.
2. API configuration. Source plus validation manifest pinned at
   68.0 with a project check enforcing the pin plus a 65.0 floor
   for AiAuthoringBundle deployment. Version 60.0 stays described
   as a confirmed configuration mismatch (editor deploy returned
   not available for deploy at the old pin; the exact API of that
   call was not captured). Apex classes deliberately stay at 60.0
   since class API version governs runtime behavior, not metadata
   deployment. Legacy Bot layout handling plus its tests preserved.
   Verified by 8 API config tests: pinned 68 accepted, old source
   fails clearly, old manifest fails, mismatch fails, missing and
   malformed versions fail, missing files fail, real config pinned.
3. Validation only helper. New scripts/validate-service-triage.sh
   gates on CLI capability, resolves the username explicitly or
   from the setup record, refuses a missing placeholder before any
   org call, substitutes for validation only, verifies the compile
   result from JSON, and restores from backup on every exit path.
   Verified by 5 mocked tests with the fake CLI: explicit user,
   record file user, missing username stops early, failure
   restores, missing placeholder stops early. No org was contacted
   to test it.

## Local checks (repo tree at eaed394, run 2026-11-16 06:51 UTC)

1. python3 tests/harness/validate_kits.py exit 0. Nine checks ok
   (8 prior plus api-config).
2. python3 tests/harness/test_validate_kits.py exit 0. Fifty two
   tests ok (36 prior preserved plus 16: 8 placement plus 8 API).
3. python3 tests/eval/audit_service_scenarios.py exit 0. Ten audit
   checks ok. Live execution reported pending by the runner itself.
4. python3 tests/eval/test_agent_eval_tools.py exit 0. Fifty four
   tests ok, preserved.
5. python3 tests/eval/test_resolve_eval_metadata.py exit 0. Nineteen
   tests ok, preserved.
6. python3 tests/eval/test_response_contract.py exit 0. Four tests
   ok, preserved with the edited agent file.
7. python3 tests/shell/test_verify_sf_output.py exit 0. Fifty eight
   tests ok, preserved.
8. python3 tests/shell/test_script_failure_modes.py exit 0. Forty
   tests ok (35 prior preserved plus 5 helper cases).
9. Python total: 227 tests passing (206 prior preserved, 21 added).
10. python3 tests/eval/convert_service_scenarios.py exit 0. Twenty
    cases converted.
11. Bash syntax checks on all six org scripts plus the shared helper
    plus the fake CLI exit 0.
12. actionlint 1.7.12 on both workflow files exit 0 with no findings.
13. Double hyphen scan clean in prose.
14. No org authorized in this environment; MY ORG untouched by this
    work.

## CI results (all on eaed394, inspected via jobs plus logs)

1. foundry-ci pull request run
   https://github.com/prakash426/agentforce-foundry/actions/runs/43819791554
   success, created 2026-11-16T06:52:34Z. Offline job success.
   Logs show the harness step with Ran 52 tests OK and the mocked
   step with Ran 40 tests OK, proving the new regressions executed,
   plus the validator detail naming the access block check and the
   api-config check. Suite counts match local runs exactly: 52, 54,
   19, 4, 58, 40. Artifact service-triage-audit kept and not
   expired.
2. foundry-ci push run
   https://github.com/prakash426/agentforce-foundry/actions/runs/43819784709
   success, created 2026-11-16T06:52:31Z. Offline job success.
3. salesforce-validate pull request run
   https://github.com/prakash426/agentforce-foundry/actions/runs/43819791606
   success, created 2026-11-16T06:52:34Z. Org gated jobs success
   through the honest no secret skip path. Not validation or
   deployment proof.

## Verification layers, separated honestly

1. Offline verification: done and green, locally and in CI. The
   migrated bundle plus API pin are structurally accepted; nothing
   here claims they compile or deploy on the server.
2. User checkpoint validation: observed COMPLETED with 0 errors on
   a locally modified tree, per user terminal output. It covered
   the nested if fix plus the access move plus repaired opening
   lines, not this exact commit.
3. Server side validation of this commit: not run. Pending the user
   rerun of the validation only helper after independent review.
4. Publishing, Apex execution, activation, evaluation, preview: all
   still pending behind validation, same as before.

## Failures and corrections

No post-fix verification failures occurred. No test was weakened
or removed to obtain green.

## Known limitations and unresolved items

1. The committed migration plus API pin have never compiled or
   deployed server side. First re-validation may surface further
   schema corrections.
2. The placement, nesting, and API checks are structural only, not
   compilation or deployment proof.
3. All round five limitations still hold, including unproven logic
   run observability plus version binding through activation
   records.

## Sources inspected in round six

1. Task specified Agent Script access block reference plus agent
   metadata deployment reference plus Metadata API guide PDF
   (direct fetch refused with 403, as in prior rounds; shapes and
   minimums implemented from the specified references plus
   corroboration below).
2. Installed source-deploy-retrieve metadata registry: directory
   and type mappings for AiAuthoringBundle, AiAgentDefinition,
   AiAgentDefinitionVersion with the # separator, legacy Bot plus
   GenAi types, ApexClass, and PermissionSet. The registry carries
   no minimum versions.
3. Deployment tooling references stating AiAuthoringBundle from API
   65 onward plus GenAi types from API 60, consistent with the
   observed not available for deploy error at the old 60.0 pin.
4. Installed @salesforce/agents API 68 gate for the newer agent
   metadata layout, already verified in round four.

## Addendum: Version 2 failure fixes, offline verification

Branch `bug-fixes` into `foundry-features`.
Pull request: https://github.com/prakash426/agentforce-foundry/pull/7
Last reviewed head at round start: e56de104780777be3b124bd1fbb0fe3ef2f2afee
(no newer commits; two whitespace only uncommitted meta files plus
local org run artifacts stayed uncommitted and are not part of the
verified commit).
Fix commit: 97fc199b26a5a6fc661449d81bb00661b1faf5df.
Verified source commit for this record: 97fc199b26a5a6fc661449d81bb00661b1faf5df.
This record was committed afterward as an evidence only commit; see
the pull request commits for that commit itself. All verification
below covers the source tree at 97fc199, not the evidence commit.
This fix work never authenticated to, queried, deployed to,
published in, activated in, or otherwise touched MY ORG or any
other Salesforce org. Nothing was merged.

## Version 2 observations answered here

The user reran setup on e56de10 in their development org,
reusing the existing runtime user. Validation returned
COMPLETED with 0 errors, publishing created candidate Version
2 (before #1, after #1 plus #2; retrieved 7, deployed 3),
Version 2 was activated, and Apex run 707gK000016ZilN passed
27 of 27. The active outage trace held SUGGESTED with High
and Critical_Response. That run surfaced Bugs 9, 10, and 11
(see docs/BUG_MATRIX.md), plus one observed guardrail
limitation on mixed malicious input, which is documented as
platform behavior, not a repo defect, with no safeguard
weakened.

## Changes mapped to checks

1. Resolved outage scoring. Severity followed by recovery
   wording returns NEEDS_REVIEW; recovery followed by
   severity stays an active SUGGESTED outage; same clause
   ambiguity returns NEEDS_REVIEW; explicit reactivation
   phrases keep the active result. Retraction markers moved
   from unconditional conflicts to ordered recovery; single
   word markers match whole words. Verified by 5 new Apex
   tests (exact failing input, two recovery variants,
   restored then down again contrast, unresolved word
   boundary) plus catalog scenarios svc-rev-01, svc-high-02,
   and svc-flow-08. A throwaway logic mirror of the new
   code passes 56 of 56 traces covering all 27 prior
   expectations plus new cases, and the same mirror with
   old rules reproduces the exact down,down failure.
2. Deterministic reply rendering. The scoring action returns
   a pre-rendered reply for every branch, bound through the
   existing output mapping, cleared per turn, and echoed
   exactly by the agent; empty outcome or empty reply
   forbids any classification. No new Agent Script syntax;
   every construct reuses the compiled conditional run
   plus output binding pattern. Verified by 5 new Apex
   reply branch tests, 7 new harness plumbing tests, 2 new
   contract tests, plus catalog scenarios svc-rev-01,
   svc-rev-02, svc-high-02, and svc-flow-08. Offline
   verification cannot prove live model behavior; preview
   transcripts plus evaluation runs stay required.
3. Apex verifier casing. The verifier reads capitalized or
   lowercase outcome and name fields, rejects malformed
   records explicitly, requires the tests list, and keeps
   all strictness rules. Verified by 3 sanitized Tooling
   fixtures plus 4 new verifier tests. The pre-fix
   verifier reproduces the exact unknown:None error with
   exit 1 on the real run file; the fixed verifier
   accepts it with exit 0 (run 707gK000016ZilN, 27
   passing).
4. Catalog plus docs. Catalog version 3 with 24 scenarios
   (14 requiring the action) plus 8 flows. Bug matrix
   records Bugs 9 to 11 with the Version 2 run plus the
   guardrail note. README, testing guide, manual, kit
   guide, and architecture updated; stale never run
   statements replaced with Version 2 observations while
   unresolved items stay pending.

## Local checks (repo tree at 97fc199, run 2026-11-22 06:34 UTC)

1. python3 tests/harness/validate_kits.py exit 0. Nine checks ok,
   including the agent bundle with rendered reply plumbing.
2. python3 tests/harness/test_validate_kits.py exit 0. Fifty nine
   tests ok (52 prior preserved plus 7 reply plumbing).
3. python3 tests/eval/audit_service_scenarios.py exit 0. Ten audit
   checks ok. Live execution reported pending by the runner itself.
4. python3 tests/eval/test_agent_eval_tools.py exit 0. Fifty four
   tests ok, preserved.
5. python3 tests/eval/test_resolve_eval_metadata.py exit 0. Nineteen
   tests ok, preserved.
6. python3 tests/eval/test_response_contract.py exit 0. Six tests
   ok (4 prior preserved plus 2 echo and no-fields checks).
7. python3 tests/shell/test_verify_sf_output.py exit 0. Sixty two
   tests ok (58 prior preserved plus 4 Tooling casing cases).
8. python3 tests/shell/test_script_failure_modes.py exit 0. Forty
   tests ok, preserved.
9. Python total: 240 tests passing (227 prior preserved, 13 added).
10. python3 tests/eval/convert_service_scenarios.py exit 0. Twenty
    four cases converted, fourteen requiring the action.
11. Bash syntax checks on all six org scripts plus the shared helper
    plus the fake CLI exit 0.
12. actionlint is not installed in this environment; workflow files
    were not touched in this round.
13. Double hyphen scan clean in prose (command flags plus code
    syntax only).
14. No org authorized in this environment; no org contacted by
    this work. 37 Apex tests committed (27 prior plus 10 new);
    org execution pending.

## CI results (all on 97fc199, inspected via jobs plus logs)

1. foundry-ci pull request run
   https://github.com/prakash426/agentforce-foundry/actions/runs/44994111740
   success, created 2026-11-22T06:31:31Z. Offline job success.
   Logs show Ran 59, 54, 19, 6, 62, 40 tests, each OK,
   matching local runs exactly and proving the new
   regressions executed. The validator detail names the
   rendered reply check, and conversion reports 24 cases.
   Artifact service-triage-audit kept and not expired.
2. foundry-ci push run
   https://github.com/prakash426/agentforce-foundry/actions/runs/44994107895
   success, created 2026-11-22T06:31:28Z. Offline job success.
3. salesforce-validate pull request run
   https://github.com/prakash426/agentforce-foundry/actions/runs/44994111706
   success, created 2026-11-22T06:31:31Z. Status job reports
   not_configured with no DX_AUTH_URL secret present, and
   validation, installed tests, plus agent eval all skipped
   honestly. Not validation, deployment, or live test proof.

## Verification layers, separated honestly

1. Offline verification: done and green, locally and in CI.
   Proves structure, schemas, reply plumbing, converter with
   24 cases, resolver, static reply markers, verifier casing
   with real file acceptance, and script failure handling.
2. Apex execution: not run. 37 tests committed (27 prior
   plus 10 new); the new recovery plus reply tests await
   the next org run against installed code. The throwaway
   logic mirror validates scoring expectations but never
   substitutes for execution.
3. Server side validation of this commit: not run. Pending
   the user rerun after independent review.
4. Publishing, activation, evaluation, preview of the fixed
   bundle: all still pending behind validation.
5. Version 2 live results stand as observed evidence only:
   validation COMPLETED, Version 2 published plus
   activated, 27 Apex green, active outage path holding.
   They do not verify this fix commit.

## Failures and corrections

Pre-fix reproductions (expected failures, corrected by the
fixes): the logic mirror with old rules returns SUGGESTED
High with down,down on the exact failing input and REVIEW
with new rules; the pre-fix verifier prints the exact
unknown:None error with exit 1 on the real run file and
the fixed verifier accepts it with exit 0. No post-fix
verification failures occurred. No test was weakened or
removed to obtain green.

## Known limitations and unresolved items

1. The fixed bundle plus Apex changes have never compiled,
   deployed, or executed server side. First re-validation
   may surface further schema corrections.
2. The recovery word list is a heuristic like the existing
   negation and uncertainty lists; measured runs may
   require tuning.
3. The reply echo rule narrows the model task to verbatim
   presentation of a deterministic result, but offline
   checks cannot prove live model behavior. Preview
   transcripts plus evaluation runs stay required.
4. The nesting, placement, reply, and API checks are
   structural only, not compilation or behavior proof.
5. The mixed malicious input guardrail observation stays
   an observed platform limitation, not a repo defect;
   keep probing it in preview without adding bypass logic.
6. All round six limitations still hold, including version
   binding through activation records plus unproven batch
   evaluation observability.

## Focused user retest checklist for the next candidate

After independent review, in the existing org with the
reused runtime user:

1. Run the validation only helper first; expect COMPLETED
   with 0 errors on this exact commit.
2. Rerun full setup; expect publish to print exactly one
   new candidate version for the exact agent, and the Apex
   step to verify the passing 37 test run (Bug 11 gone).
3. Activate the new candidate explicitly.
4. Preview the exact Bug 9 input; expect NEEDS_REVIEW with
   no priority or queue, echoing the review recommendation.
5. Preview the restored then down again contrast; expect
   SUGGESTED High with Critical_Response.
6. Preview the Bug 10 investigating input; expect
   NEEDS_REVIEW with no invented Medium or General_Support.
7. Preview a thin Help input; expect one clarifying
   question with no classification.
8. Preview two distinct requests in one session (review
   then fresh outage); expect the second reply to echo
   only the fresh rendered result.
9. Keep every transcript plus trace reads showing action
   invocation with current inputs before each dependent
   reply.
10. Convert plus resolve plus create plus run the 24 case
    evaluation; expect the checker green with execution
    evidence recorded separately from assertions.

## Sources inspected in round seven

1. Retrieved Version 2 agent graph (base64 decoded):
   deterministic scoring in beforeReasoningIteration with
   state variable bindings, model generated final replies,
   Internal state visibility.
2. Retrieved Version 2 action output schema: outcome,
   priority, queue, reason, truncated outputs with planner
   visibility.
3. Real run file ci-results/apex-run.json (27 capitalized
   Tooling records with nested ApexClass plus coverage
   object) against the pre-fix verifier, reproducing the
   exact reported error.
4. Installed @salesforce/apex-node test result outcome
   values (Pass, Fail, CompileFail, Skip) plus local sf
   CLI plugin layout; result field casing grounded in the
   observed real output.
5. Local untracked setup captures corroborating Version 2
   validation, publish, candidate, and Apex results (no
   usernames or org identifiers recorded).

## Addendum: review findings 4 and 5, offline verification

Branch `bug-fixes` into `foundry-features`.
Pull request: https://github.com/prakash426/agentforce-foundry/pull/7
Reviewed head at round start: 41962a5579792cde98aae420781016d54bf3ffb6
(no newer commits; two whitespace only uncommitted meta files plus
local org run artifacts stayed uncommitted and are not part of the
verified commit).
Fix commit: a8d530bde1ae81cbb255323320a978d985d2905a.
Verified source commit for this record: a8d530bde1ae81cbb255323320a978d985d2905a.
This record was committed afterward as an evidence only commit; see
the pull request commits for that commit itself. All verification
below covers the source tree at a8d530b, not the evidence commit.
This fix work never authenticated to, queried, deployed to,
published in, activated in, or otherwise touched MY ORG or any
other Salesforce org. Nothing was merged.

## Changes mapped to checks

1. Interpolated reply (Finding 4). The response instruction
   now inserts the rendered value with
   {!@variables.triage_reply}, presents it with no additions,
   and forbids independent composition; branch lines describe
   what the interpolated reply carries, and the repeated
   clarification sentence that contradicted echo was removed.
   Binding, per-turn clearing, and the empty-result guard are
   unchanged. Verified by 2 new harness tests (literal-only
   fixture rejected, missing guard rejected; binding plus
   clearing preserved) plus 1 new contract test
   (interpolation required, literal-only sentence absent).
   The pre-fix file fails the new bundle check on the
   interpolation rule. Delivery honesty: Apex construction
   is deterministic, but an instruction asking the model to
   repeat the value does not itself guarantee exact live
   output; retest compares the action reply against the
   chat response.
2. Order-sensitive reactivation (Finding 5). Recurrence
   wording now counts only at or after the last recovery
   marker, compared by clause index with a token position
   tiebreak inside one clause. Verified by 3 new Apex
   tests (exact down-again-earlier input, combined
   wording, recovery plus recurrence plus recovery
   sandwich). All 37 prior Apex expectations preserved.
   A throwaway logic mirror passes 59 of 59 traces, and
   the same mirror with global reactivation wrongly
   returns SUGGESTED on all three new inputs. The mirror
   is not Apex execution proof.
3. Docs. Bug matrix records Findings 4 and 5 with fixes
   plus regressions. README, architecture, testing guide,
   manual, and kit guide updated for interpolation,
   model-mediated delivery, both event orderings, and 40
   committed Apex tests. Version 2 observations preserved;
   unresolved items stay pending.

## Local checks (repo tree at a8d530b, run 2026-11-22 08:02 UTC)

1. python3 tests/harness/validate_kits.py exit 0. Nine checks ok,
   including the agent bundle with interpolated reply plumbing.
2. python3 tests/harness/test_validate_kits.py exit 0. Sixty one
   tests ok (59 prior preserved plus 2 interpolation and guard).
3. python3 tests/eval/audit_service_scenarios.py exit 0. Ten audit
   checks ok. Live execution reported pending by the runner itself.
4. python3 tests/eval/test_agent_eval_tools.py exit 0. Fifty four
   tests ok, preserved.
5. python3 tests/eval/test_resolve_eval_metadata.py exit 0. Nineteen
   tests ok, preserved.
6. python3 tests/eval/test_response_contract.py exit 0. Seven tests
   ok (6 prior preserved plus 1 literal-only rejection).
7. python3 tests/shell/test_verify_sf_output.py exit 0. Sixty two
   tests ok, preserved.
8. python3 tests/shell/test_script_failure_modes.py exit 0. Forty
   tests ok, preserved.
9. Python total: 243 tests passing (240 prior preserved, 3 added).
10. python3 tests/eval/convert_service_scenarios.py exit 0. Twenty
    four cases converted, fourteen requiring the action.
11. Bash syntax checks on all six org scripts plus the shared helper
    plus the fake CLI exit 0.
12. actionlint is not installed in this environment; workflow files
    were not touched in this round.
13. Double hyphen scan clean in prose (command flags, code syntax,
    plus table separators only).
14. No org authorized in this environment; no org contacted by
    this work. 40 Apex tests committed (37 prior plus 3 new);
    org execution pending.

## CI results (all on a8d530b, inspected via jobs plus logs)

1. foundry-ci pull request run
   https://github.com/prakash426/agentforce-foundry/actions/runs/45000749753
   success, created 2026-11-22T08:00:16Z. Offline job success.
   Logs show Ran 61, 54, 19, 7, 62, 40 tests, each OK,
   matching local runs exactly and proving the new
   regressions executed. The validator detail names the
   interpolated reply check, and conversion reports 24
   cases. Artifact service-triage-audit kept and not
   expired.
2. foundry-ci push run
   https://github.com/prakash426/agentforce-foundry/actions/runs/45000744420
   success, created 2026-11-22T08:00:13Z. Offline job success.
3. salesforce-validate pull request run
   https://github.com/prakash426/agentforce-foundry/actions/runs/45000749756
   success, created 2026-11-22T08:00:16Z. Status job reports
   not_configured with no DX_AUTH_URL secret present, and
   validation, installed tests, plus agent eval all skipped
   honestly. Not validation, deployment, or live test proof.

## Verification layers, separated honestly

1. Offline verification: done and green, locally and in CI.
   Proves structure, interpolation markers, guard checks,
   converter, resolver, verifier, and script handling.
2. Apex execution: not run. 40 tests committed (37 prior
   plus 3 new); the ordering tests await the next org run
   against installed code with the other unexecuted tests.
3. Server side validation of this commit: not run, including
   the new variable interpolation form. Pending the user
   rerun after independent review.
4. Publishing, activation, evaluation, preview of the fixed
   bundle: all still pending behind validation.
5. Version 2 live results stand as observed evidence only
   and do not verify this fix commit.

## Failures and corrections

Pre-fix reproductions (expected failures, corrected by the
fixes): the pre-fix agent file fails the new bundle check
on the interpolated reply echo rule; the logic mirror with
global reactivation returns SUGGESTED High on all three new
ordering inputs and REVIEW with the fix. No post-fix
verification failures occurred. No test was weakened or
removed to obtain green.

## Known limitations and unresolved items

1. The interpolation form plus Apex ordering changes have
   never compiled, deployed, or executed server side.
   First re-validation may surface schema corrections.
2. Recovery plus reactivation ordering is heuristic: word
   lists, clause splitting, and the token tiebreak may
   need tuning after measured runs.
3. Delivery stays model mediated. Interpolation puts the
   value in the prompt, but only trace-to-response
   comparison in preview proves exact live output.
4. The interpolation, guard, nesting, placement, reply,
   and API checks are structural only, not compilation
   or behavior proof.
5. All round seven limitations still hold.

## Focused user retest checklist for the next candidate

After independent review, in the existing org with the
reused runtime user:

1. Run the validation only helper first; expect COMPLETED
   with 0 errors on this exact commit, covering the new
   interpolation form.
2. Rerun full setup; expect publish to print exactly one
   new candidate version for the exact agent, and the Apex
   step to verify the passing 40 test run.
3. Activate the new candidate explicitly.
4. Preview the down-again-earlier then recovered input;
   expect NEEDS_REVIEW with no fields.
5. Preview the restored then down again contrast; expect
   SUGGESTED High with Critical_Response.
6. Preview the exact Bug 9 resolved input; expect
   NEEDS_REVIEW with no fields.
7. Preview the Bug 10 investigating input plus a thin
   Help input; expect review with no invention and one
   clarifying question.
8. For every preview turn, compare the action reply
   output in the trace against the final chat response
   and confirm they match with no additions.
9. Preview two distinct requests in one session; expect
   the second reply to match only the fresh rendered
   result.
10. Convert plus resolve plus create plus run the 24 case
    evaluation; expect the checker green with execution
    evidence recorded separately from assertions.

## Sources inspected in round eight

1. Task-specified official instruction reference for
   {!variable} interpolation (direct fetch refused with
   403, as in prior rounds).
2. Decoded Version 2 agent graph: authoring {!...}
   expressions resolved at compile time (action
   references became tool names; only the instructions
   template ref survives), corroborating the expression
   compilation model.
3. Committed Version 2 agent file: {!@actions.*}
   references in instructions prose compiled, published,
   and activated live, proving the expression form in
   this context.
