---
name: admiralty-code
description: "Grade each claim in a report with the Admiralty Code: source reliability A to F and information credibility 1 to 6, so the reader sees what was observed, what was inferred and what nobody checked. Use when you report research, survey findings, verification results or a done claim that someone will act on. Triggers on 'admiralty code', 'grade the sources', 'how sure are you', 'source reliability', 'confidence level', '可信度', '來源可靠度', '評等'."
---

# admiralty-code

The reader acts on your claims and does not check them again. Give each claim a grade of 2 characters. The grade tells the reader how much weight the claim can carry.

The British Admiralty used this scheme for naval intelligence. NATO and Five Eyes services use it today. The definitions below are the ones in US Army FM 2-22.3, with a column added for agent work.

## The grade

A grade is 1 letter and 1 digit, for example `B2`.

- The letter grades the source: how much its record earns trust.
- The digit grades the claim: how well other evidence confirms it.

Grade the 2 parts separately. A good source can pass on a weak claim (`A4`). An unknown source can give a claim that you confirmed (`F1`).

### Letter: source reliability

| Grade | Meaning | Sources in agent work |
|---|---|---|
| A | Completely reliable | Your own observation in this session: the output of a command that you ran, a file that you read, a response that you fetched |
| B | Usually reliable | A primary source that you did not observe live: official docs for the exact version, source code at the pinned version, a screenshot or log from the user |
| C | Fairly reliable | A secondary source: a memory note, a repository doc that can drift, an issue thread, docs for a different version |
| D | Not usually reliable | A source that can invent or distort: an LLM summary of a page, a search snippet, your own recall, an agent report with no evidence |
| E | Unreliable | A source that gave wrong information on this topic before |
| F | Cannot be judged | No basis to judge: an unknown site, a paste with no origin |

### Digit: information credibility

A higher digit is weaker.

| Grade | Meaning | Test in agent work |
|---|---|---|
| 1 | Confirmed | 2 independent checks agree, for example the test passes and the live page shows the change |
| 2 | Probably true | You observed the claim itself once, and nothing contradicts it |
| 3 | Possibly true | You inferred the claim from related evidence, but you did not observe it |
| 4 | Doubtful | The claim is possible, but no evidence supports it |
| 5 | Improbable | Other evidence contradicts the claim |
| 6 | Cannot be judged | Nobody checked the claim, and there is no basis to judge it |

Independent means a different route: a different tool, a different layer or a different source. A command that you run 2 times is 1 route. 2 pages that copy the same press release are 1 source.

## Rules

1. Grade only the claims that the reader will act on: done claims, causes, numbers, versions and system states. Do not grade plans, opinions or plain context.
2. Put the grade after the claim and before the source: `claim [B2] (source: URL)`.
3. Write `A` only for an observation in this session. Write `1` only when 2 independent checks agree.
4. Silence is not evidence. An empty output, a timeout or a missing error does not prove a pass. A claim that rests on silence gets `4` or weaker.
5. A relayed claim keeps its digit, but its letter cannot be `A`. You did not observe it.
6. Do not grade your own conclusion. Name the weakest grade that it rests on: `Use option X (rests on B2 at worst)`.
7. For a grade of `3` or weaker, name the 1 check that would make it stronger.
8. When sources disagree, report each side with its grade. Do not pick one in silence.
9. Change a grade only with new evidence. When a check fails, say so and grade again.

## Examples

```
The fix works in production [A1] (sandbox test passes; live URL returns the new header)
Option `stream` exists in v7.0 [B2] (official docs for v7.0, the pinned version)
VM 105 was deleted on 2026-10-11 [C2] (memory note; not checked on the host)
The paper reports 23% fewer errors [D3] (WebFetch summary; read the PDF to confirm)
`gh pr checks` printed nothing [A2] (terminal output)
So all checks passed [A4] (rests on silence; run `gh pr view --json statusCheckRollup`)
```

The last 2 lines grade the same observation 2 ways. The output is certain. The conclusion drawn from it is not.

## For a human reader

The first time grades appear in a conversation with a person, add this legend once:

```
Grades: letter = source (A seen here, B primary, C secondary, D can distort, E wrong before, F unknown). Digit = confirmation (1 two checks, 2 seen once, 3 inferred, 4 no evidence, 5 contradicted, 6 unchecked).
```
