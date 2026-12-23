# ClaimTrace: Insurance Claim Recovery

Finds the money insurers still owe a medical office, and tells the billing team what to chase first.

<a href="https://github.com/fmn00/insurance-claim-recovery/issues/new?template=request-access.yml"><img src="docs/request-access.svg" height="44" alt="Request access to the code"></a>

![Overview: how much is owed, what is running out, and what keeps happening](docs/overview.png)

## The problem

An insurer rarely sends what a clinic billed. Some of the gap is the agreed contract discount. Some of it is a refusal that could be appealed, or a payment quietly below the contract rate. Both arrive buried in the same electronic payment file, and appeals have deadlines.

In [Experian Health's 2026 survey](https://www.experian.com/blogs/healthcare/state-of-claims-2026/), 40% of providers said at least one claim in ten is denied. Only 30% [recover most of that revenue](https://www.medicaleconomics.com/view/why-are-claims-being-denied-in-2026-services-not-covered-now-tops-the-list).

## What it does

1. **Reads the real files.** X12 837P (claims sent) and 835 (payments received), the formats US clearinghouses use.
2. **Compares every service line** with the contract rate that applied on that day, across payments, reversals and corrections.
3. **Opens a case** for each refusal or short payment, with the amount, the reason in plain words and the appeal deadline.
4. **Ranks the work.** Amount owed times how often this insurer gives in on this problem, learned from the office's own closed cases. Deadlines within ten days come first.
5. **Spots patterns.** "Summit Mutual paid 99214 short on 19 of 40 claims, usually by $11.40" is one phone call, not 19 appeals.
6. **Drafts the appeal letter** from the case's recorded figures, and names the document that must go with it.
7. **Closes the case by itself** when a later payment settles it, and counts what was recovered.

![A case: where the money went on each service line](docs/case.png)

This is a demo project. Every person, insurer and price in it is invented. It has not been used with real patient data.

## Engineering notes

**Money is exact.** Amounts are integer cents from the first character parsed. An 835 must balance on every line, every claim and in total, or the whole file is refused with the claim that is wrong. The database checks the total again before posting.

**Posting is all or nothing, and happens once.** A file posts in one transaction. A unique key on insurer and payment number means the same payment cannot be counted twice, even if two people upload it at the same moment.

**Two people never get the same case.** "Take next case" uses `FOR UPDATE SKIP LOCKED`, so simultaneous clicks get different cases without waiting.

**The engine knows normal reductions.** Multiple-procedure cuts, sequestration, other insurers' shares, units, modifiers, and charges below the contract rate do not raise false alarms.

**History cannot be rewritten.** Payment lines, case history and the audit log are append-only, enforced by triggers.

**One person cannot make a large debt disappear.** Write-offs above a limit need a manager, and never the one who asked.

**Fast enough for a real month.** A payment file with 5,000 claims and 10,000 lines parses in about 0.1 seconds and posts in about 2.5 on a 2-core machine.

**How it is tested.** 37 tests on a real Postgres, including 3,000 randomly damaged files, and a browser test as each role.

**Security.** Offices are isolated with row level security. No table can be written through the API directly, only through functions that check the caller. Offices can require 2-step verification, and a password-only session then reads nothing. Opening a case is logged. Member IDs are encrypted before they reach the database. Sessions end after 15 idle minutes, and the browser never talks to Supabase.

## Limits

- Professional claims (837P) only. Hospital claims (837I) and their payment rules are not covered.
- Contracts are a rate per code and modifier. Real ones can also pay a percentage of Medicare or change by place of service.
- A payment for a claim that was never imported is reported, not analysed.
- Rates are typed in one at a time. There is no bulk import yet.
- The odds are simple counts with a cautious starting point, not a statistical model.
- The automated tests use the local stand-in for sign-in, not Supabase's hosted service.

CPT codes appear as numbers only. CPT is a trademark of the American Medical Association.

## See the code

The code is private. I give access to people who ask.

1. [Request access](https://github.com/fmn00/insurance-claim-recovery/issues/new?template=request-access.yml) and say who you are and what you need it for. The form is public, so if you would rather not say it here, write to [frrkh00@gmail.com](mailto:frrkh00@gmail.com).
2. I read every request myself. If I approve it, you get an invitation to a private copy that you can read and run.
3. Access is for evaluation. Using it in a product or a business needs a license.

**You can also** buy it, license it, or have me build a version for your company. Write to [frrkh00@gmail.com](mailto:frrkh00@gmail.com).

Copyright © 2026 Farrukh Muhammad Nasir. All rights reserved. See [LICENSE](LICENSE).
