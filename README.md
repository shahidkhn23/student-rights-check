# Student Rights Check

[![tests](https://github.com/shahidkhn23/student-rights-check/actions/workflows/tests.yml/badge.svg)](https://github.com/shahidkhn23/student-rights-check/actions/workflows/tests.yml)

Know your rights as a student in Germany before someone takes advantage of them.

You can try it in your browser: [shahidkhn23.github.io/student-rights-check](https://shahidkhn23.github.io/student-rights-check/). No install and no account. The page runs the same Python code inside your browser (with Pyodide), so your question or contract never leaves your device.

It does two things:

1. Checks a document. You give it a contract or letter (WG lease, Werkstudent or Minijob contract, internship contract, gym contract, Abmahnung) and it points out clauses that often trip students up.
2. Answers a question. For example *"I was sick on my exam day, what now?"* or *"My landlord came into my room without asking"*. The answer comes from a knowledge base in which every rule was checked against the official source.

![Demo: checking a WG lease, asking a question, and a question the tool refuses to guess on](docs/demo.gif)

*Real output of the tool as a terminal recording (23 s, long outputs cut off): a WG lease with a deposit that is too high, a question about a landlord entering the room, and an unrelated question that it refuses to answer.*

Every answer shows what the law generally says, the exact paragraph, a link to the source and where you can get free help. If there's no verified rule for your question, it tells you that instead of guessing.

---

## Why I built this

As a student in Germany I keep hearing the same stories. Someone pays a deposit that was never legal. Someone works below minimum wage because "that's what Werkstudenten get". Someone misses an exam and loses the attempt because they didn't know the rules, or is stuck in a gym contract for another year. Most people only find out what their rights were after the damage is done.

Lawyers are expensive. Free advice exists (Mieterverein, Verbraucherzentrale, the student council), but a lot of students don't know about it or don't know when to use it. So this tool is meant as a first step: it tells you that something looks wrong, what the law says and who can help you for free.

## What it covers

There are 10,017 verified rules across 10 areas of student life. `python -m rightscheck topics` lists them all.

| Area | Examples |
|---|---|
| Studies & exams (Bavaria) | Sick on exam day, objecting to a grade, seeing your marked exam, Nachteilsausgleich, maternity protection |
| Werkstudent, Minijob, internships | Minimum wage, unpaid internships, 20-hour rule, Minijob limit, holiday jobs, equal pay for Minijobbers, working hours and breaks, sick pay, holiday, notice periods, termination by e-mail, payslip and reference, forbidden interview questions, written contract terms, fixed-term contracts, the 3-week deadline after a dismissal, public-holiday pay, calling in sick, tips, overtime clauses, Minijob pension |
| International students | 140/280 working days rule, 18-month job search after the degree, proof of funds for the visa, applying to extend your permit in time |
| Housing & WG | Deposit limit and return, notice periods (yours and the landlord's), fixed-term leases, Mietpreisbremse and rent increase cap in Munich, utility bills, painting when moving out, rent reduction for mould/pests, landlord entering your room, subletting, flat applications, address registration |
| Money | BAföG, Wohngeld, Kindergeld, Rundfunkbeitrag exemption, getting tax back, right to a bank account |
| Health insurance | Family insurance until 25, student rate until 30 |
| Contracts | 14-day withdrawal for online purchases, gym contracts, phone contracts (max. 24 months), online cancel button, unordered goods |
| Data protection | Asking any company what data it has about you |
| Discrimination | Being rejected for a flat or a job because of your origin, religion, age and so on (with the 2-month deadline) |
| Abmahnung | Capped lawyer fees, don't sign before checking |

### Contract checks (red flags it finds on its own)

| Document | Flags |
|---|---|
| WG / rental contract | Deposit above 3 cold rents · full deposit up front · tenant notice > 3 months · fixed term without reason · rigid painting schedule · rent reduction excluded · landlord may enter any time · subletting banned · registration not allowed · rent increase > 15 % · WG-scam signals |
| Werkstudent / Minijob / internship | Wage below minimum wage · too little holiday · no sick pay · no job reference · termination by e-mail · probation > 6 months · Werkstudent > 20 h · Minijob above 603 € · unpaid voluntary internship > 3 months |
| Gym / phone / subscription | Renewal for another fixed term · notice > 1 month · phone contract > 24 months · "no right of withdrawal" |
| Abmahnung | Lawyer fees on more than 1,000 € · declaration to sign |
| Any document | Deadlines |

## Examples

```
$ python -m rightscheck ask "My landlord came into my WG room without asking"

## Your landlord may not enter your room without your consent
Hausrecht des Mieters; § 307 BGB; Rechtsprechung
Once you rent a flat or room, you hold the right to decide who enters. The landlord needs
a concrete reason, must announce the visit in advance and needs your consent. Only in a
real emergency (burst pipe, gas leak, fire) may he enter without asking. ...

## Where to get free help
- Mieterverein in your city (e.g. Mieterverein München; ...)
```

```
$ python -m rightscheck check samples/wg_mietvertrag_2.txt

Result: 3 red flag(s), 1 to get checked
1. [RED FLAG] Defects (mould, pests, no heating): the rent is reduced by law
   > § 3 Eine Mietminderung wegen Mängeln ist ausgeschlossen.
2. [RED FLAG] Your landlord may not enter your room without your consent
   > § 2 Der Vermieter ist berechtigt, das Zimmer jederzeit auch ohne Ankündigung zu betreten.
3. [RED FLAG] Register your address within 2 weeks; the landlord must confirm
4. [GET IT CHECKED] Subletting part of your flat: you can ask for permission
```

```
$ python -m rightscheck ask "What is the best pizza in Munich?"

I couldn't find a verified rule for this question, so I won't guess.
```

## How it works

```mermaid
flowchart LR
    Q[Question] --> R[Retrieval<br/>BM25 over rules<br/>EN + DE keywords]
    D[PDF / text] --> X[Extract text] --> C[Classify document] --> E[Rule engine<br/>clause + numbers]
    R --> K[(Verified knowledge base<br/>10,017 rules · sources · dates)]
    E --> K
    K --> O[Report / answer<br/>law · source · free help]
    O --> L[Optional LLM<br/>plain language, any language<br/>only from verified facts]
```

The main design decision is that the AI never makes up the law.

A wrong answer here can cost a student real money or an exam attempt, so I split the work like this:

1. Knowledge base (`knowledge_base/laws.json`). Every legal statement the tool can make is in here. Each one was checked against the official law text or another official source, and has a link and a verification date. Values that change, like the minimum wage or the Minijob limit, are stored per year and switch automatically.
2. Rule engine (`rules.py`). This part is deterministic. It finds the clause, pulls out the numbers (rent, deposit, wage, hours, days) and does the maths.
3. Retrieval (`ask.py`). A small BM25 search over the rules with English and German keywords, so you can ask in either language. If the best match is below a confidence threshold, it refuses to answer and points to free advice.
4. LLM layer (`llm.py`). Optional. The model only gets the verified rules and rewrites them in plain language, in the student's own language. The system prompt forbids new laws, new numbers and advice on the specific case.

## AI agent mode

`python -m rightscheck agent "<message>" [--file contract.pdf] [--trace]`

In this mode the model decides what to do. It has two tools, both backed by the tested code above: `check_document` (red-flag checks on the attached document) and `search_rights` (the 10,017 verified rules). It can use both, for example check a lease, look up a related right and write a polite message to the landlord.

This is a real run from 14 Nov 2026, shortened. I used an open-weight 120B model through a chat-completions API and started it from the "live run" workflow in GitHub Actions:

```
$ python -m rightscheck agent "Is this okay? Write my landlord a short message." --file samples/wg_mietvertrag.txt --trace
[tool] check_document
[grounded] True

Sehr geehrter Herr Beispiel,
... beim Durchsehen habe ich ein paar Punkte gefunden, die nach geltendem Recht angepasst werden sollten:

1. Kaution: Die vereinbarte Kaution von 1 800 € überschreitet das zulässige Maximum von drei
   Nettokaltmieten (3 × 450 € = 1 350 €). Nach § 551 Abs. 1 und 4 BGB ...
   § 551 Abs. 2 und 3 BGB sieht vor, dass die Kaution in bis zu drei gleichen Monatsraten gezahlt werden kann.
2. Kündigungsfrist: ... Nach § 573c Abs. 1 und 4 BGB beträgt die gesetzliche Kündigungsfrist ... in der Regel drei Monate.

Kostenlose Hilfe: Mieterverein in Ihrer Stadt ... / Rechtsberatung bei vielen Studierendenwerken
Allgemeine rechtliche Informationen, keine Rechtsberatung für Ihren Einzelfall.
```

What the first live run taught me: it came back with `[grounded] False`. The grounding check had rejected an answer even though the citations were correct, and the agent fell back to the raw verified results. My check compared the text too literally. Now it compares normalised references, so `§ 551` with a non-breaking space still matches. It also no longer lets `§ 5` pass just because `§ 551` was returned, and it accepts the contract's own section numbers. The trace prints which references were rejected. My offline tests hadn't caught any of this. The real model did.

The safety rule is in the code and not only in the prompt. Every law reference (`§ …`, `Art. …`) in the answer has to appear in a tool result. If the model cites something that no tool returned, it gets one chance to fix it, and after that the agent shows the verified tool results instead. There's also a step limit, and unknown tool names get rejected.

The agent tests (`tests/test_agent.py`) use a scripted fake model, so they run offline. They cover tool use, the retry after an invented paragraph, the fallback, a missing document, an unknown tool and the step limit. The live agent works with any chat-completions API: set `LLM_API_KEY`, `LLM_BASE_URL` and `LLM_MODEL`. You don't need a key for `check` and `ask`.

## Staying legal: information, not legal advice

In Germany, legal advice on an individual case is regulated by the Rechtsdienstleistungsgesetz (RDG). General legal information is allowed. A disclaimer alone doesn't turn advice into information, so I built the tool to stay on the information side:

- It says what the law generally says and mentions common exceptions. It never says "you will win" or "do X".
- It only says "red flag" where a clause clearly conflicts with a rule. Anything that depends on details is marked "get it checked".
- Every answer ends with free services that are allowed to give advice (Mieterverein, Verbraucherzentrale, student council legal advice, international office).
- Documents and questions are processed in memory and not stored (GDPR).

More detail in [docs/LEGAL.md](docs/LEGAL.md).

## How the rules are verified

Every rule in `knowledge_base/laws.json` has a source link: the law text, a court or ministry page, a consumer or tenant association, or a university or city page. A rule is only added once its summary has been checked against that source, and each rule gets a test question that has to find it. If a source didn't back up a detail, I took the detail out or softened it. In a recent review of 15 new rules I changed the wording of 11 of them, for example a fee cap that the page never stated and a court ruling that was only first instance. The file header has the date of the last review.

## Limits

- It gives information, not advice. It describes what the law generally says and can't judge your own case.
- Laws change. Amounts and rules (minimum wage, ID card fees, consumer credit rules from 20 November 2026) are dated, so check the source link before you rely on them.
- The exam rules are verified for Bavaria only, and housing values marked Munich only apply to Munich.
- Search is by keywords and doesn't understand the question. Retrieval is BM25 over the rules, so unusual wording can miss. When nothing scores high enough, the tool says it has no verified answer.

## Run it

```bash
git clone https://github.com/shahidkhn23/student-rights-check.git
cd student-rights-check
pip install -e ".[dev]"

python -m rightscheck topics                                        # everything it knows
python -m rightscheck ask "Can I work 25 hours as a Werkstudent?"   # ask a question
python -m rightscheck check samples/werkstudent_vertrag.txt         # check a contract
python -m rightscheck check my_contract.pdf --json                  # structured JSON
export LLM_API_KEY=... LLM_BASE_URL=https://<host>/v1 LLM_MODEL=<model>   # any chat-completions compatible API
python -m rightscheck agent "Is this okay? Write my landlord a message." --file samples/wg_mietvertrag.txt --trace
python -m rightscheck ask "Was passiert wenn ich krank bin?" --ai --lang Deutsch
pytest                                                              # run the tests
```

## Quality

- 10,926 tests: every sample contract, number parsing, 10,894 real student questions in English and German, and the minimum wage switch on 1 Jan 2027.
- A precision test: a fair contract (`samples/fairer_vertrag.txt`) must produce zero warnings, and an unrelated question must get no answer. A tool that warns about everything or answers everything is useless.
- Integrity tests: every rule has an area, a source link and keywords, and every answer only contains text from the verified knowledge base.

## Roadmap

- [x] v0.1: contract check for leases, work contracts, gym contracts, Abmahnung
- [x] v0.2: all student-rights areas, "Ask about your rights" mode, Bavarian exam law
- [x] v0.3: 50 verified rules, 27 automatic contract checks
- [x] v0.4: AI agent mode with tool calling and a code-enforced grounding check
- [x] Grew the knowledge base to 1,200 rules in batches (each rule checked against its official source, each with a test question)
- [x] Grew it to 1,832 rules in December 2026. Every new rule was checked twice against the official law text, once when it was written and once in a separate review; the review corrected 122 rules and dropped one before anything was merged
- [x] Grew it to 10,017 rules by the end of December 2026, with the same two-step check: one review per batch against the official law text, then a full test run that has to pass before anything is pushed
- [ ] OCR so students can upload a photo of a letter
- [ ] n8n workflow: upload → check → deadline into Google Calendar → reminder e-mail
- [ ] Zapier version: forward a letter by e-mail, get the explanation back
- [x] Web version that runs in the browser, nothing uploaded
- [ ] Exam rules for other federal states
- [ ] Official letters (Finanzamt, Rundfunkbeitrag, Krankenkasse): "what do they want from me" + deadline
- [ ] Feedback button "was this correct?" to measure precision with real users
- [ ] Pilot with fellow students to measure which answers they find useful

## Author

Shahid Saleem, student of Informatik (AI specialisation) at TH Rosenheim · [github.com/shahidkhn23](https://github.com/shahidkhn23)

_Disclaimer: Student Rights Check provides general legal information, not legal advice. It does not replace a lawyer or an advice service._

## License

All rights reserved. The code is public so it can be read and evaluated, but it may not be copied, modified or used commercially without permission. See [LICENSE](LICENSE).
