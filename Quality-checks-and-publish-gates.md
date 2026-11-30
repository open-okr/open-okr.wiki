# Quality checks and publish gates

OpenOKR checks drafts against the method as you type. The checks run in the browser, on the server before a write, and inside the agents. They are plain code. AI is not needed.

## Quality checks

There are 26 checks in four groups. Each has a rule key.

| Group | Keys | Defaults worth knowing |
|---|---|---|
| Objective | OBJ-1 to OBJ-5 | Time bound (OBJ-3) and owned (OBJ-4) block. The rest warn. |
| Key result | KR-1 to KR-7 | KR-1 blocks when there are none. KR-3 blocks on a missing target, due date or owner. |
| Alignment | AL-1 to AL-6 | AL-2 blocks. AL-3 and AL-6 are off. |
| Cycle | CY-1 to CY-8 | Informational. |

Each check has a status (pass, warn, fail or todo) and an enforcement level (block, warn or off). A workspace can change enforcement. Strict mode, off by default, raises every check to block. Word-list checks work in English only. Other languages skip them and show a notice.

## Publish gates

Six gates run when OKRs go live.

1. Title, owner and reviewer where required (blocks by default).
2. Key results exist and pass the blocking checks (blocks by default).
3. Alignment is mapped (warns).
4. Dependencies are confirmed or logged (warns).
5. Capacity is checked (warns).
6. A publication date is set (off by default).

An administrator can override a blocking gate with a recorded reason.

## Rule keys

Every coaching message cites a key such as OBJ-1. The product page `/method/<id>` resolves a key to the rule text. METHOD.md is the only source of rules and thresholds. Change requests for the method go to the project owner, see [[Contributing]].

## Full details

- [docs/specification/METHOD.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/METHOD.md) (section 4)
- [docs/handbook/writing.md](https://github.com/open-okr/open-okr/blob/main/docs/handbook/writing.md)
- [docs/design/adaptable-practice.md](https://github.com/open-okr/open-okr/blob/main/docs/design/adaptable-practice.md)
