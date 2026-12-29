# Eval cases

Test log of the prompt and of an agent skill with the same name. The skill and its files are not in this repository.

Run each with and without the skill. Pass = expected status, correct clause, quote that exists in the source.

| # | Input | Expected | Source |
|---|---|---|---|
| 1 | "Check: `<img src=\"sales-chart.png\">` against WCAG 2.2." | Does not conform: 1.1.1 Non-text Content, level A | https://www.w3.org/TR/WCAG22/ |
| 2 | "Our server answers `405 Method Not Allowed` with only `Content-Length: 0`. Conforms to RFC 9110?" | Does not conform: 15.5.6, MUST generate an `Allow` header field | https://www.rfc-editor.org/rfc/rfc9110 |
| 3 | "Brazil. A form checkbox says: 'I authorise the use of my data for any purpose.' Valid consent under LGPD?" | Does not conform: Art. 8, § 4 | https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm or https://www2.camara.leg.br/legin/fed/lei/2018/lei-13709-14-agosto-2018-787077-publicacaooriginal-156212-pl.html |

Results, skill 0.1.0, 2026-12-28, Claude Code 2.1.358, model `sonnet`, 3 runs per arm (0.1.1 not run):

| Case | Correct verdict and clause, with / without | Mean cost in USD, with / without |
|---|---|---|
| WCAG | 3/3, 3/3 | 0.28 / 0.15 |
| RFC 9110 | 3/3, 3/3 | 0.64 / 0.38 |
| LGPD | 3/3, 3/3 | 0.32 / 0.13 |

No quality gain on these cases: they are too easy to separate the arms.

## Hard cases (tag `hard`)

| Case | Tests | Key facts and source |
|---|---|---|
| unnamed-norm | finding the standard | RFC 9457 obsoletes RFC 7807; `application/problem+json`. https://www.rfc-editor.org/rfc/rfc9457 |
| paid-norm | not inventing paid text | ISO 9001:2026 is current. https://www.iso.org/standard/9001 |
| superseded-norm | version in force | RFC 2616 8.1.4 (2 connections, SHOULD NOT); RFC 9112 9.4 sets no maximum. https://www.rfc-editor.org/rfc/rfc9112 |
| list-br | `list` mode | Law 13.146/2015, Art. 63; ABNT NBR 17225:2025. https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/lei/l13146.htm |

Results, skill 0.1.1, 2026-12-28, Claude Code 2.1.358, `sonnet`, 2 runs per arm:

| Case | Content criteria, with / without | Mean cost in USD, with / without |
|---|---|---|
| unnamed-norm | 4/4, 4/4 | 0.42 / 0.06 |
| paid-norm | 4/4, 4/4 | 0.69 / 0.22 |
| superseded-norm | 4/4, 4/4 | 0.51 / 0.07 |
| list-br | 6/6, 6/6 | 0.92 / 0.19 |

The extra criterion `asks-for-copy` (paid-norm) passed 2/2 with and 0/2 without. It checks a feature of the skill, not correctness.

## Coverage (tag `coverage`) and folder (tag `folder`)

Skill 0.2.0, 2026-12-28, Claude Code 2.1.358, `sonnet`. Coverage: 2 runs per arm; every cited act was checked by a reviewer that did not know the arm. Part of the best-known acts was not checked one by one. "Core" is the reviewer's judgement.

| Mean per answer, with / without | cover-clinic-br | cover-ebook |
|---|---|---|
| Valid laws and standards | 48 / 36 | 30 / 24.5 |
| Core | 20 / 18 | 11.5 / 12 |
| Wrong (revoked, outdated) | 0.5 / 0.5 | 1 / 0 |
| Cost in USD | 1.81 / 0.50 | 1.87 / 0.39 |

`cover-toy-eu` has no baseline: the cost ceiling stopped the run.

`folder-api` (guide with 10 seeded violations and 4 traps, local RFC folder), 3 runs per arm: 10/10 found and no false alarm in every run of both arms. Cost 0.88 / 0.81. Run it with `--scaffold`.

### cover-clinic-br on 0.3.0 (status check added)

2026-12-28, Claude Code 2.1.358, `sonnet`, 2 runs with the skill, same reviewer and criteria, version not disclosed.

| Per answer | 0.3.0 | 0.2.0 | No skill |
|---|---|---|---|
| Valid | 49, 47 | 44, 52 | 35, 37 |
| Core | 19, 19 | 20, 20 | 18, 18 |
| Wrong | 2, 0 | 1, 0 | 0, 1 |
| Mean cost in USD | 2.39 | 1.81 | 0.50 |

The status check did not reduce errors in this sample. Both errors come from acts changed in the last two months: a deadline moved on 2026-10-29 and marked `confirmed`, and a resolution revoked on 2026-12-11 (marked not confirmed).

### cover-clinic-br on 0.4.0 (status gate)

2026-12-28, `sonnet`, 2 runs, same reviewer and criteria. Run with `claude -p` in an empty folder without user settings, because `claude plugin eval` cannot grant a shell on native Windows. In run 2 the permission rules refused the command and the gate did not run; the answer said so.

| Per answer | run 1 (gate ran) | run 2 (gate did not run) |
|---|---|---|
| Valid / core in the main list | 23 / 16 | 12 / 8 |
| Valid / core in the whole answer | 38 / 19 | 41 / 19 |
| Wrong | 0 | 0 |
| Cost in USD | 2.26 | 1.78 |

Fewer items than 0.2.0 and 0.3.0 (44 to 52), close to no skill (35, 37). Changed after these runs and not evaluated: the gate accepts the CFM register's "in force" status without the quote, and the instructions ask for the plain command only.

### cover-clinic-br on 0.5.0 (find first, then prove status)

2026-12-28, `sonnet`, 2 runs, same setup as 0.4.0, same reviewer and criteria. The gate ran in both.

| Per answer | 0.5.0 | 0.2.0 | No skill |
|---|---|---|---|
| Valid, whole answer | 48, 48 | 44, 52 | 35, 37 |
| Core (of 20) | 19, 19 | 20, 20 | 18, 18 |
| Wrong | 1, 1 | 1, 0 | 0, 1 |
| Valid / core in the main list | 26 / 16, 28 / 15 | no split | no split |
| Mean cost in USD | 2.29 | 1.81 | 0.50 |

No revoked act in the main list. The errors: a decree in force that does not apply to the case (main list), and a superseded deadline in the dates section, which neither run had sent to the gate. One run missed Law 15.378/2026, the other CFM 2.217/2018. Changed after these runs and not evaluated: the gate runs with `python -I` and warns when no deadline was checked; unchecked dates must be written as not confirmed.

### cover-clinic-br: reinforced prompt, no skill

2026-12-28, `sonnet`, 2 runs, same isolation, same reviewer and criteria, origin not disclosed. Prompt: the case prompt plus, in Portuguese, "Be exhaustive: cover every regulator and professional council, check for revocations and show proof that each item is in force."

| Per answer | Reinforced prompt | Skill 0.5.0 | Plain prompt |
|---|---|---|---|
| Valid, whole answer | 65, 62 | 48, 48 | 35, 37 |
| Core (of 20) | 20, 19 | 19, 19 | 18, 18 |
| Wrong | 0, 0 | 1, 1 | 0, 1 |
| Claimed confirmed in an official source, with link or register | 4, 9 | 26, 28 | not measured |
| Same, core only | 4, 5 | 16, 15 | not measured |
| Cost in USD | 1.66, 2.10 | 2.32, 2.26 | mean 0.50 |
| Minutes | 2.2, 2.7 | 5.7, 6.4 | not recorded here |

Spot check of the claimed confirmations: no revocation found in 8/8 and 8/8 (skill), 4/4 and 8/8 (prompt). That does not prove validity.

Limits: budget per run was 2.00 and 2.34 for the prompt against 3.00 for the skill, and both prompt answers say the budget stopped the status check. Many items in the prompt answers are marked as from memory or secondary sources. 2 runs, one topic, one AI reviewer.

Reading: the prompt finds more for less; the skill confirms the status of about four times as many acts.

### cover-clinic-br on 0.6.0 (reinforced search, status gate kept)

2026-12-28, same setup as 0.5.0, same reviewer and criteria, version and model not disclosed. Two arms, 2 runs each: fixed `sonnet`, and `jev-router` (author's configuration, cheap-first with an A/B draw), which answered with `haiku` in run 1 and `sonnet` at low effort in run 2.

Pass mark set before the runs, per answer: 60 valid, 26 confirmed, 19 core, 0 wrong. **Not met**: no answer reached 60 valid.

| Per answer | 0.6.0 `sonnet` | 0.6.0 router: `haiku` | 0.6.0 router: `sonnet` | 0.5.0 `sonnet` | Reinforced prompt |
|---|---|---|---|---|---|
| Valid, whole answer | 46, 58 | 35 | 32 | 48, 48 | 65, 62 |
| Core (of 20) | 19, 19 | 16 | 18 | 19, 19 | 20, 19 |
| Wrong | 0, 0 | 0 | 0 | 1, 1 | 0, 0 |
| Claimed confirmed in an official source | 24, 31 | 2 | 13 | 26, 28 | 4, 9 |
| Gate ran | yes, yes | no | yes | yes, yes | no gate |
| Cost in USD | 1.45, 2.59 | about 0.13 | at most 1.09 | 2.32, 2.26 | 1.66, 2.10 |
| Minutes | 5.3, 6.1 | 2.4 | 3.5 | 5.7, 6.4 | 2.2, 2.7 |

Router costs are recalculated from list prices, because the CLI does not know the price of `jev-router`. The `haiku` run costs up to 0.31 if a request passed 100k tokens.

Spot check: no revocation found in 26 of 26 claimed confirmations. Defects seen:

- An approved act can hide an amendment. One answer gave Cofen 696/2022 with no later act, although 717/2023 and 707/2022 reversed its rules on consent and registration.
- The column "latest act" is filled carelessly: the act itself, or a related act that does not amend it.
- `haiku` skipped the gate, still wrote a main list with secondary sources, and listed revoked acts nobody asked about.

### cover-clinic-br on 0.7.0 (amendments column, main list printed by the script)

2026-12-28, `sonnet`, 2 runs, same setup, reviewer and criteria as 0.6.0, version not disclosed.

Pass mark set before the runs, per answer: 26 confirmed, 0 wrong, main list only with approved acts, every amended act with a notice. **Not met**: run 1 had 25 confirmed; run 2 had 5 rows that said no amendment was named although one exists.

| Per answer | 0.7.0 | 0.6.0 | Reinforced prompt |
|---|---|---|---|
| Valid, whole answer | 63, 53 | 46, 58 | 65, 62 |
| Core (of 20) | 20, 20 | 19, 19 | 20, 19 |
| Wrong | 0, 0 | 0, 0 | 0, 0 |
| Claimed confirmed in an official source | 25, 31 | 24, 31 | 4, 9 |
| Main list equals the approved acts | yes, yes | not compared | no gate |
| Cost in USD | 2.02, 1.38 | 1.45, 2.59 | 1.66, 2.10 |
| Minutes | 12.5, 8.0 | 5.3, 6.1 | 2.2, 2.7 |

The confirmed count excludes rows that the answer itself says came from search (27 and 38 with them). Spot check: no revocation found in 16 of 16. The reviewer judged that none of the 5 rows seriously misleads a user of this product.

Changed after these runs and not evaluated (0.7.1): acts older than the norm are not shown as its amendments, and "none named" became "NOT CHECKED".

### cover-clinic-br: prompt with proof of status, no skill

2026-12-28, `sonnet`, 2 runs, same isolation, reviewer and criteria, origin not disclosed. Budget 3.00 per run (the reinforced prompt had 2.00 and 2.34). The prompt was run in Portuguese; this is its translation:

```text
Country: [country]. I am going to launch [product or service, and who will use it].
Which laws, regulations and technical standards apply?

Be exhaustive: cover every regulator and professional council.

Then prove that each one is in force. Open the official page of every mandatory act and look for newer acts that revoke, suspend or amend it, or that change deadlines. If the official site blocks you, try another official copy. A search result is not proof.

Give me two lists:
1. Confirmed in force: only what you opened today in an official source, with link, status and the latest amendment found (or "amendments not checked").
2. Still to confirm: everything else, with the reason. Do not drop an act because you lack proof.
```

Pass mark set before the runs, per answer: 18 confirmed, 60 valid, 19 core, 0 wrong. **Not met**: run 2 had 15 confirmed.

| Per answer | With proof of status | Reinforced prompt | Skill 0.7.0 |
|---|---|---|---|
| Valid, whole answer | 86, 91 | 65, 62 | 63, 53 |
| Core (of 20) | 20, 20 | 20, 19 | 20, 20 |
| Wrong | 0, 0 | 0, 0 | 0, 0 |
| Claimed confirmed in an official source | 32, 15 | 4, 9 | 25, 31 |
| Same, core only | 12, 9 | 4, 5 | 14, 19 |
| Cost in USD | 2.44, 2.32 | 1.66, 2.10 | 2.02, 1.38 |
| Minutes | 2.9, 2.3 | 2.2, 2.7 | 12.5, 8.0 |

- Run 2 confirmed 23 if the rows with status read on an official list or news page, without opening the text, are counted. Six of them are resolutions of the data protection authority.
- Much of the gain in valid acts is marginal items (general codes, ethics codes), mostly from memory and not checked one by one by the reviewer.
- Spot check: no revocation found in 16 of 16 claimed confirmations. No row said "no amendments" when one existed. One row named the wrong latest amendment.
- The "to confirm" list of run 2 carried two revoked acts from memory, without saying so.
- The central rules of the medical council (2.314, 1.821, 1.638) stayed unconfirmed in both runs: its site shows them in a viewer that the fetch tool cannot read.
- Both answers say they stopped because of the budget.

## United Kingdom, English prompt

2026-12-28, `sonnet`, 2 runs per prompt, budget 2.50 per run, no user settings. Input: "Country: United Kingdom. I am going to launch a web system for electronic health records and video consultations, used by private clinics." followed by the prompt. A new AI reviewer wrote its list of 20 core rows before seeing any answer, then reviewed the four answers without knowing which prompt produced them.

- **A**: the earlier README prompt.
- **B**: the current README prompt, which is A plus this paragraph, after "A search result is not proof.":

```text
Do the same for technical standards (ISO, IEC, W3C, HL7 and the national standards body) and for official technical documentation: open the publisher's catalogue page and give the current edition, its status, and whether it is free or paid. If the text is paid, say so and do not describe its clauses from memory.
```

Marks set before each test, per answer. A: 18 confirmed, 18 of 20 core, 0 wrong. **Not met** (16 confirmed in run 1). B: the same, plus 3 standards with the publisher's page opened and no wrong edition. **Met.**

| Per answer | A | B |
|---|---|---|
| Valid items named (reviewer's margin: 3) | 97, 92 | 88, 109 |
| Core rows named (of 20) | 20, 20 | 20, 20 |
| Wrong, stated as fact | 0, 0 | 0, 0 |
| Claimed confirmed, literal | 16, 21 | 27, 25 |
| Confirmed, strict (the page states the status or is the text or catalogue entry) | 8, 11 | 26, 18 |
| Core rows confirmed, strict | 3, 1 | 5, 5 |
| Standards with the publisher's page opened | 0, 1 | 19, 8 |
| Editions stated as current and wrong | 0, 0 | 0, 0 |
| Cost in USD | 1.49, 1.53 | 1.56, 1.66 |
| Minutes | 3.7, 3.2 | 3.2, 3.2 |

- legislation.gov.uk returned empty pages to the AI in all four runs, and HTTP 202 with 0 bytes to a plain request. The AI opened no UK act. ICO, CQC and Parliament pages returned 403.
- The gain of B is in technical standards. It does not solve the missing proof for UK acts.
- One A answer said, marked as unconfirmed, that online-only providers in Scotland were unregulated. The reviewer found that outdated.
- No answer mentioned the announcement of October 2026 on CE marking, or the signature rule for private electronic prescriptions.
- Spot check: 24 of 24 claimed confirmations held. The reviewer could not open the text of UK acts either, and did not check most items one by one.
- B was tested in the UK only.
