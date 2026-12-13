# Truelist vs Scrubby: Which Is Cheaper for 100,000 Emails, Can Either One Really Verify a Catch-All, and Is a 72-Hour Wait Worth $497 a Month?

Truelist is the cheaper tool by a wide margin. Standard validation starts at $1.40 per 1,000 credits, and a check costs 3 credits only when the standard pass comes back unknown. Scrubby starts at $47 a month for 6,000 credits and charges 3 credits for a Deep Verification that sends a real email to the address and watches the mail server for up to 72 hours.

For a list of ordinary mailboxes, Truelist finishes in minutes for a fraction of the price. For a list of named accounts sitting behind catch-all gateways, Scrubby's slower evidence can be worth the premium. The rest of this piece puts both on the same volume, explains what each catch-all method actually proves, and lists the limits each vendor's comparison page skips.

> **Quick take:** most teams should run their accept-all sample through Truelist's free 100 validations, then buy pay-as-you-go credits instead of a commitment. Look at Scrubby only if catch-all addresses are the core of your list, one recovered contact is worth many times a verification credit, and your send schedule can absorb a three-day wait.
>
> 👉 [Run your own accept-all sample through 100 free Truelist validations](https://truelist.io/pricing?via=li-wen)

## Truelist plans at a glance

| Plan | What you get | Price | Billing | Best for | Get it |
| --- | --- | --- | --- | --- | --- |
| Free | 100 validations including enhanced catch-all resolution; syntax, DNS and SMTP checks; 1 team member | $0, no credit card | No expiry | Testing your own accept-all sample before paying | [Start free](https://truelist.io/pricing?via=li-wen) |
| Pay-as-you-go | 1 credit per standard check, 3 credits per enhanced resolution (unknowns only); credits never expire; volume tiers down to $0.70/1,000 | $1.40 per 1,000 down to $0.70 per 1,000 | Prepaid credits | Almost every team below ~1M addresses a month | [See credit pricing](https://truelist.io/pricing?via=li-wen) |
| Unlimited | Unlimited standard validations, 10,000 enhanced resolutions per month, deliverability monitoring, API, unlimited seats | $999/mo (3 months), $899/mo (6 months), $799/mo (12 months) | Entire term prepaid; $9,588 due on day one of a 12-month plan | Teams running roughly 1.1M+ standard validations a month | [Check commitment terms](https://truelist.io/pricing?via=li-wen) |
| Enterprise | Contractual SLA, SOC 2 Type II reporting, SAML SSO, dedicated support, white labelling | From $2,000/mo | Contract | Teams that need SSO or a signed SLA | [See contract tier](https://truelist.io/pricing?via=li-wen) |

The break-even for Unlimited against credits lands around 1.1 million standard validations a month at the best credit rate. If you verify 50,000 addresses a month, the flat plan is a very expensive way to buy the same work.

## The price gap, measured in the same units

Truelist's per-1,000 rate steps down with cumulative volume: $1.40 up to 10,000 credits, $1.10 up to 50,000, $0.90 up to 250,000, and $0.70 up to 1,000,000. At reference volumes that works out to about $14 for 10,000 addresses, $90 for 100,000, and $700 for a million. Credits don't expire and discounts apply automatically as your cumulative usage crosses each tier, so there's no reason to buy a large block early to reach a better rate.

The $90 figure assumes every address is a plain mailbox. On a list that is 30% accept-all, the blended cost is roughly 1.6 credits per address, which puts 100,000 addresses closer to $145.

Scrubby's published monthly tiers, read from its pricing page on 2 November 2026:

| Plan | Price | Credits | Credits per 1,000 | Deep checks you actually get |
| --- | --- | --- | --- | --- |
| Starter | $47/mo | 6,000 | $7.83 | 2,000 |
| Growth | $97/mo | 15,000 | $6.47 | 5,000 |
| Pro | $497/mo | 100,000 | $4.97 | 33,333 |
| Enterprise | Custom | 100,000+/mo | Custom | Custom |

New accounts get 200 free credits, no card required. Unused credits on monthly plans roll over while the subscription stays active.

Run the same 100,000-address list, 30% catch-all, through both. On Truelist it costs about $145. On Scrubby you need 70,000 quick checks at 1 credit each plus 30,000 deep checks at 3 credits each, which totals 160,000 credits, more than the entire $497 Pro plan allows in a month. At the Pro credit rate, that single pass works out to roughly $795, and the catch-all rows take up to three days to come back.

Per catch-all, 1,000 deep checks cost about $23.50 on Starter and about $15 on Pro. On Truelist, 1,000 enhanced resolutions cost 3,000 credits, or about $4.20 at the entry rate.

👉 [Check Truelist's current pay-as-you-go credit tiers](https://truelist.io/pricing?via=li-wen)

## Catch-all handling: inference in minutes vs a real email and a 72-hour wait

A catch-all domain accepts every address during an SMTP handshake, so asking the server whether a mailbox exists gets you nothing. Each vendor works around that in a different way, and the difference matters more than the price gap.

**Truelist Enhanced Validation** triggers only when a standard check returns "unknown." It combines SMTP probing with an automated browser check and third-party data cross-referencing, then returns a verdict where it can resolve one, in minutes, at 3 credits. Truelist says this approach is up to twice as accurate as standard providers on these cases. That number is a vendor claim. No methodology, third-party audit, or breakdown of what each data layer checks has been published, so treat it as a claim rather than a benchmark.

**Scrubby** runs two modes. Quick Verification is 1 credit and confirms standard, catch-all and SEG-protected domains in minutes, so the common framing that Scrubby only does catch-all undersells what the cheap tier covers. Deep Verification is 3 credits and sends a real email to every address, with first results at 24 hours and final results at 72.

Deep Verification produces stronger evidence because it observes a real server response instead of inferring one. It also comes with three practical problems:

1. **The message reaches a real person.** A prospect, or their security team, may see it. Gateways log and quarantine mail even when the sender designed it not to be read.
2. **No bounce is weaker evidence than it sounds.** Some gateways and Microsoft 365 tenants accept a message and silently drop it, or never return a bounce at all. A 72-hour clean result is not a delivery guarantee.
3. **The clock is real.** Deep jobs have to be scheduled three days before the send date, not the morning of.

If your list is mostly standard mailboxes with a modest risky tail, paying 3 credits and three days for every catch-all in it is a poor trade. If the catch-all slice is your actual target market, it may be the only evidence you trust.

## Where Truelist is weaker than the comparison page suggests

Truelist's own Scrubby comparison page is a sales page, and a few things on it need context.

**The company is young.** Truelist launched publicly in late 2024 and is founder-scale, with a distributed US team. That matters most for the Unlimited plan, which is prepaid for the whole commitment: 12 months at $799 costs $9,588 on day one. Prepaying a year to a company this new is a real risk, not a footnote.

**"Unlimited" has a ceiling where it counts.** Standard validations are unlimited on those plans. Enhanced catch-all resolutions are capped at 10,000 a month. If your accept-all share is heavy, that cap arrives before your list does.

**No surrounding deliverability toolkit.** There is no warmup, no inbox placement seed testing, and no DMARC reporting. Deliverability monitoring exists only on Unlimited.

**Uploads are capped at 10MB per file.** Very large lists have to be split or pushed through the API.

**Integration claims run ahead of the named list.** Truelist's comparison page says 50+ native integrations and names Mailchimp, ConvertKit and HubSpot. Independent review coverage of the same product found a shorter named list, Mailchimp, Klaviyo, HubSpot, Zapier and Make, with most ESP connections happening through an automation layer. Whether that matters depends on your stack; check your specific ESP before assuming a native connection.

The compliance posture is genuinely strong for a company this age: SOC 2 Type II and ISO 27001 (vendor stated), GDPR, TLS 1.2 or higher.

👉 [Review the Unlimited commitment terms and the monthly enhanced allowance](https://truelist.io/pricing?via=li-wen)

## Where Scrubby is weaker than its own pricing page suggests

**The entry price is higher than older comparison tables say.** Several pages still quote $27 a month for 1,000 credits. The current published pricing is $47 for 6,000 credits, and the older number should be treated as out of date.

**Purchases are final.** Scrubby's pricing page states that all purchases are final and that it does not refund unused credits, partial billing periods, or dissatisfaction with results. Some third-party write-ups mention a satisfaction guarantee on monthly plans; the published policy is stricter, so plan on no refund.

**Deep checks are expensive at volume.** A 30,000-address deep run consumes 90,000 credits, which is nearly the whole Pro plan before you have verified a single ordinary address.

**Compliance is vendor-stated.** GDPR, encryption in transit and at rest, and auto-deletion after processing are all described by the vendor. No third-party audit report is published, which is a different posture from Truelist's SOC 2 Type II and ISO 27001 claims.

**The company itself is more established.** Scrubby was founded in 2020, is based in Tallinn, Estonia, sits inside the Vendisys sales-technology group, and has 25+ employees with named founders. On operating history, it is the safer counterparty of the two.

Scrubby also markets a 98% deliverability figure for catch-all addresses. That is a vendor claim, and no independent accuracy test of Scrubby or Truelist has been published; the only honest way to compare them is to run 300–500 of your own catch-all rows through both and count real bounces.

## Which one fits your list

- **Mostly standard mailboxes, cost and speed matter:** Truelist pay-as-you-go. Nothing in Scrubby's feature set justifies the higher rate for addresses a normal SMTP check can settle.
- **Catch-all-heavy, but each lead is ordinary value and you need answers today:** Truelist Enhanced Validation. You pay 3 credits only on the addresses that come back unknown, and results arrive in minutes.
- **Catch-all is the core list, a wrong "valid" costs a real opportunity, and your sequence can wait three days:** Scrubby Deep Verification. Accept that a real message goes out to real prospects and that a clean 72-hour result still isn't proof of inbox placement.
- **Approaching or above a million standard validations a month, with a manageable accept-all share:** Truelist Unlimited starts to beat credits around 1.1M standard checks a month. Below that, credits are cheaper and carry no commitment.
- **Catch-all under roughly 15% of the list:** don't pay Scrubby's premium. The recovered contacts won't cover the difference.

👉 [See how Truelist Enhanced Validation handles unknown results](https://truelist.io/features/enhanced-validation?via=li-wen)

## FAQ

**How much cheaper is Truelist for 100,000 addresses?**
About $90 for standard validation at the $0.90 per 1,000 tier, or roughly $145 if 30% of the list is accept-all and needs enhanced resolution. Scrubby's Pro plan is $497 for 100,000 credits, and the same list would need 160,000 credits once deep checks are counted at 3 credits each.

**Can Truelist actually resolve a catch-all address?**
It attempts resolution rather than grading or deleting the address, using SMTP, a browser check and third-party data, and it charges 3 credits only when the standard check returns unknown. Truelist claims up to twice the accuracy of standard providers, but that claim has no published methodology or third-party audit behind it.

**Does the free plan include enhanced validation?**
Yes. The free tier is 100 validations forever, including enhanced catch-all resolution, one team member, and no credit card. That is the cheapest way to find out whether the enhanced path works on your own accept-all sample.

**Is Truelist Unlimited really unlimited?**
For standard validations, yes. Enhanced catch-all resolutions are capped at 10,000 per month, and the whole commitment is billed upfront, so the 12-month rate means $9,588 leaving your account on day one.

**Can I get a refund from Scrubby?**
Its pricing page, read on 2 November 2026, says all purchases are final and unused credits, partial billing periods and dissatisfaction with results are not refunded. The 200 free credits are the evaluation path.

**What happens if Scrubby's deep check emails my prospect?**
The message is sent to a real address. A person or their security team may see it, and a gateway may log or quarantine it. That is inherent to the method, not a setting you can turn off.

## Before you buy

Two rules cover most of this decision. If your list is ordinary mailboxes plus a risky tail, buy Truelist credits, pay 3 credits only on the unknowns, and keep your send schedule measured in minutes. If the catch-all bucket is the list, the leads are expensive, and a three-day delay is acceptable, Scrubby's deep checks buy you stronger evidence at roughly five times the per-address cost.

Whichever way you lean, test before you commit. Run a few hundred of your own known-good and known-dead accept-all addresses through Truelist's free tier, then decide whether the enhanced results justify credits. Don't sign a 12-month prepaid Unlimited plan until you have a quarter of real usage data, and don't buy a Scrubby plan expecting a refund if the results disappoint.

👉 [Start with Truelist's free 100 validations before you spend anything](https://truelist.io/?via=li-wen)
