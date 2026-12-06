# Rename note

The project was originally named **AgentRecall**. It is now **AgentAgreements** ("agreements between agents").
This note exists so that the audit, which was performed on the earlier name, stays verifiable.

## What changed (names only)

| Kind | Before | After |
|------|--------|-------|
| Product / title | AgentRecall | AgentAgreements |
| Contract class | `AgentRecall` | `AgentAgreements` |
| Smoke-test class | `AgentRecallSmoke` | `AgentAgreementsSmoke` |
| Contract file | `contracts/agent_recall.py` | `contracts/agent_agreements.py` |
| Test files | `test_agent_recall.py`, `test_agent_recall_studio.py` | `test_agent_agreements.py`, `test_agent_agreements_studio.py` |
| Audit files | `AGENTRECALL_*.md` | `AGENTAGREEMENTS_*.md` |
| Hash domain prefix (constant, line 56) | `"AGENTRECALL/V1/"` | `"AGENTAGREEMENTS/V1/"` |
| Comments, docs, CI, scripts | mentions of the old name | mentions of the new name |

## What did not change

The logic, the public interface (method names, argument names and types), the storage layout, the
runner header (lines 1-2), the tests' logic, the line count and the position of every line. Every
line number cited by the audit is still correct.

## The one value-affecting detail

The hash domain prefix is a string constant that is part of every derived id and hash. Renaming it
means **ids and hashes differ from any computed with the old prefix** (for example the id returned by
`compute_commitment_id`). Nothing was deployed and no data was stored, so there is nothing to migrate;
ids written down during earlier local test runs are no longer valid.

## Verification (executed)

1. The audited contract (commit `4c50da7`) with only the name mapping applied equals the renamed contract
   **byte for byte** (same for the smoke test). Mapping: `AGENTRECALL -> AGENTAGREEMENTS`,
   `AgentRecall -> AgentAgreements`, `agentrecall -> agentagreements`, `agent_recall -> agent_agreements`.
2. The renamed contract differs from the audited one in exactly **3 lines** (1197 lines in both):

   | Line | Change |
   |------|--------|
   | 21 | comment: project name |
   | 56 | `HASH_DOMAIN_PREFIX` string |
   | 797 | class name |

   The smoke test differs in 4 comment/class-name lines.
3. SHA-256: audited contract `64575c67...b5e9d`; renamed contract `f7544c48ad555a80e14ed74a536a9b29a9155dea55a1fc19fa43344e9c4fb8d4`.
4. All quality gates were re-run on the renamed project: logic harness 94/94, mutation check 19/19 detected,
   independent audit harness 34/34, audit fault-detection check 15 of 16 detected (the one survivor is the
   documented equivalent mutant, AR-09).
5. No occurrence of the old name remains in tracked files except in this note.

## Git history

The history is preserved. Commits made before the rename, including the audited commit `4c50da7` and its
message, carry the old name. `git log --follow contracts/agent_agreements.py` follows the file across the rename.
`audit/evidence/` holds raw outputs captured at the audited commit; they do not contain the project name.
