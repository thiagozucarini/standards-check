# standards-check

A prompt that asks an AI which laws and standards apply to your project, and separates what it confirmed from what you still have to check.

## The prompt

Paste this into an AI that can search the web and open pages:

```text
Country: [country]. I am going to launch [product or service, and who will use it].
Which laws, regulations and technical standards apply?

Be exhaustive: cover every regulator and professional council.

Then prove that each one is in force. Open the official page of every mandatory act and look for newer acts that revoke, suspend or amend it, or that change deadlines. If the official site blocks you, try another official copy. A search result is not proof.

Do the same for technical standards (ISO, IEC, W3C, HL7 and the national standards body) and for official technical documentation: open the publisher's catalogue page and give the current edition, its status, and whether it is free or paid. If the text is paid, say so and do not describe its clauses from memory.

Give me two lists:
1. Confirmed in force: only what you opened today in an official source, with link, status and the latest amendment found (or "amendments not checked").
2. Still to confirm: everything else, with the reason. Do not drop an act because you lack proof.
```

## How to read the answer

- List 1 is a good start, not a guarantee. "In force" means the page showed no revocation.
- List 2 matters too. In our test it held some of the most important rules, because the AI could not read the regulator's site.
- List 2 may contain revoked acts. The AI writes part of it from memory.

## What we measured

The product was the same in both countries: electronic health records and video consultations for private clinics. Each row has 2 answers from Claude Code with `sonnet`, 2026-12-28. An AI reviewer that did not know the origin of each answer checked them.

| | Valid acts and standards | Core (of 20) | Wrong | Confirmed in an official source | Standards pages opened | Cost in USD |
|---|---|---|---|---|---|---|
| Brazil, question alone (Portuguese) | 35, 37 | 18, 18 | 0, 1 | not measured | not measured | 0.50 (mean) |
| Brazil, earlier prompt (Portuguese) | 86, 91 | 20, 20 | 0, 0 | 32, 15 | 0, 0 | 2.44, 2.32 |
| United Kingdom, earlier prompt (English) | 97, 92 | 20, 20 | 0, 0 | 16, 21 | 0, 1 | 1.49, 1.53 |
| **United Kingdom, this prompt (English)** | 88, 109 | 20, 20 | 0, 0 | 27, 25 | 19, 8 | 1.56, 1.66 |

The earlier prompt is the same text without the paragraph about technical standards.

"Confirmed" means the answer says it checked an official source and gives the link. "Wrong" counts items stated as fact, not the ones the answer marks as unconfirmed. Do not compare the two countries: each had its own reviewer and its own list of core acts.

**Two weaknesses to know before you use it**

1. **It depends on the country's official sites.** The UK law site, legislation.gov.uk, returned empty pages to the AI. No UK act was opened, so most UK acts stayed unconfirmed or rest on government pages that mention them. With a stricter count, only 5 of the 20 core rows were confirmed in each answer.
2. **The paragraph about technical standards was tested in one country only**, the United Kingdom. The answers gave the current edition and price from the publisher's catalogue (ISO, IEC, W3C, HL7). They did not read the text of paid standards.

Other limits:

- We set a mark of 18 confirmed items per answer before each test. This prompt met it. The earlier prompt missed it in one of two answers in each country.
- This is a small sample: one product, two countries, one model.
- The reviewers were AIs, chose the core acts, and did not check every item one by one.
- One UK answer from the earlier prompt gave outdated information about Scotland, marked as unconfirmed. Neither answer from this prompt says that prescribers who work only online must register there.
- Both Brazilian answers say they stopped early because of our budget limit.

We also tested a shorter prompt and an agent skill. All results, good and bad, are in [evals/cases.md](evals/cases.md).

This is not legal advice or certification. This repository contains no copy of any standard.

MIT license
