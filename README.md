# US Business Automation Guides

Practical, evidence-first workflows for US contractors, ecommerce finance teams, procurement analysts, and medical-device market researchers.

These examples are maintained by the creator of the linked paid Apify Actors. You can inspect the examples and perform the calculations manually without purchasing anything. Actor execution is optional and billed according to the current Apify listing. No affiliation with US government agencies is claimed.

## 1. Reconcile carrier credits against a 3PL ledger

**For:** ecommerce operations and accounts payable teams.  
**Problem:** a carrier credit may be passed through late, partially, or reversed.

1. Export the carrier credit records and the 3PL credit ledger.
2. Replace confidential references with stable pseudonyms. Preserve exact matching identifiers.
3. Confirm the amount expected under your agreement and apply your agreed grace period.
4. Match by original credit ID, account, and carrier. Separate unmatched ledger entries, reversals and excess credits.
5. Review aged positive differences with your 3PL.

**Example:** a $25 expected credit with $15 credited and a $3 reversal leaves $13 to reconcile. This is fictional and is not a confirmed receivable.

[Run 3PL Shipping Credit Reconciler](https://apify.com/tyach/3pl-shipping-credit-reconciler) — $0.25 per completed report at publication, plus any applicable platform/start charges. Up to 1,000 carrier credits and 1,000 ledger entries.

[Download a fictional JSON input](examples/3pl-credit.json)

## 2. Check federal invoice late-payment interest

**For:** federal contractors' accounts receivable teams.  
**Problem:** compare recorded interest with the applicable Treasury formula, without confusing calculation differences with legal entitlement.

Verify the applicable Prompt Payment rules, adjusted due date, payment date, principal, and interest actually paid. Use the rate effective on the first late day. The supported formula uses a 360-day denominator and 30-day compounding. Review exceptions, partial payments, disputes and eligibility independently.

Example: a fictional $1,500 invoice paid 10 days late at 4.75% yields approximately $1.98 under the simple daily portion of the formula. This is not an entitlement determination.

[Run Federal Prompt Payment Interest Reconciler](https://apify.com/tyach/us-federal-prompt-payment-interest-reconciler) — $0.25 per completed report at publication, up to 500 rows. Historical rates for interest start dates 2020–2026.

[Download a fictional JSON input](examples/federal-interest.json) | [Official Treasury rates](https://fiscal.treasury.gov/payments-from-government/prompt-payment/rates)

## 3. Audit indexed supplier price adjustments

**For:** procurement and contract administration teams.

Example: a clause specifies 20% fixed, 40% CPI and 40% PPI. If CPI rises 5% and PPI rises 10%, the weighted adjustment is 6% before any agreed overall cap or floor. A $1,000 base amount would be $1,060, or $1,050 with a 5% cap. These figures illustrate the formula only.

Use the exact agreed series IDs and observation months; don't substitute a missing observation. Verify whether preliminary or revised index data is allowed.

[Run BLS Contract Price Escalation Auditor](https://apify.com/tyach/us-bls-contract-price-escalation-auditor) — $0.25 per completed report at publication, up to 100 rows.

[Official BLS guide](https://www.bls.gov/ppi/publications/price-adjustment-guide-for-contracting-parties.htm)

## 4. Prioritize federal bid opportunities

Normalize your supplied opportunity records from your authorized source. Match against your company's explicit NAICS codes, regions, keywords and minimum lead time. Verify eligibility, solicitation amendments, exact deadlines and set-asides independently before making decisions.

[Run US GovCon Bid Qualifier](https://apify.com/tyach/us-govcon-bid-qualifier) — $0.10 per returned analyzed row at publication, plus applicable start/platform charges. The tool does not fetch SAM.gov notices or determine eligibility.

## 5. Compare FDA 510(k) activity by product code

Compare two equal adjacent date windows using public FDA SESE records. Inspect underlying K numbers, applicant labels and calendar time from receipt to decision. Record counts are not sales, market share or clinical outcomes.

[Run FDA 510(k) Market Intelligence](https://apify.com/tyach/fda-510k-market-intelligence) — $0.25 per completed report at publication.

[Official openFDA 510(k) documentation](https://open.fda.gov/apis/device/510k/)

## Feedback and scope

If one of these workflows does not match your process, open a GitHub issue with a **fictional** example of the missing capability, or use the relevant Actor's issue tab on Apify. Never submit confidential contracts, invoices, account numbers, credentials, customer details or regulated data. These tools are not legal, tax, regulatory, or accounting advice. Prices and limits may change; verify the listing before running.

No customer results, savings, or revenue are claimed. Examples are illustrative.

## Free starter kit (five ready-to-use inputs)

Download the [starter kit ZIP](https://github.com/Yachouya/us-business-automation-guides/releases/tag/starter-kit-v2). These are fictional business records or public-data query parameters, not customer data.

| Workflow | Sample JSON | Open the paid Actor |
|---|---|---|
| 3PL credit reconciliation | [3pl-credit.json](examples/3pl-credit.json) | [Run](https://apify.com/tyach/3pl-shipping-credit-reconciler) |
| Federal invoice interest | [federal-interest.json](examples/federal-interest.json) | [Run](https://apify.com/tyach/us-federal-prompt-payment-interest-reconciler) |
| Government bid screening | [govcon.json](examples/govcon.json) | [Run](https://apify.com/tyach/us-govcon-bid-qualifier) |
| FDA activity comparison | [fda.json](examples/fda.json) | [Run](https://apify.com/tyach/fda-510k-market-intelligence) |
| Contract price adjustment | [bls.json](examples/bls.json) | [Run](https://apify.com/tyach/us-bls-contract-price-escalation-auditor) |

1. Download the sample JSON and open its linked Actor.
2. Select JSON input mode and paste the sample.
3. Review the displayed price and set a suitable maximum charge before running.
4. Inspect the output, then substitute your own pseudonymous data only if the workflow fits your needs.

The starter kit is free to download; Actor runs are not necessarily free. FDA and BLS results depend on current public source availability. Fixed example dates are intentional for reproducibility. Do not upload confidential information. The authors maintain the linked commercial Actors.
## Spreadsheet-friendly CSV input (added December 7, 2026)

The 3PL and federal invoice Actors now accept pasted comma-separated CSV text in addition to the original JSON inputs. Export your pseudonymous worksheet as CSV, using exact column headers and integer USD cents (e.g. 1250 means $12.50). Choose CSV in the Actor's Input format selector and paste the corresponding text. For federal invoices, leave recorded interest blank only when it is unknown; use true/false to confirm applicable scope.

- [3PL carrier credits](examples/3pl-credits.csv)
- [3PL ledger entries](examples/3pl-ledger.csv)
- [Federal invoices](examples/federal-invoices.csv)

Reports have Overview and Review details views; select the appropriate view for inspection or export. The examples are fictional. Do not send original invoices, banking details, client identifiers, or other confidential information. Existing JSON inputs remain supported.

## Catch breaking JSON changes before an automation release

For n8n, Make, Zapier and API integration teams, a successful HTTP response can still break a downstream step if a required field disappears or changes type.

Fictional baseline: `{"order_id":123,"amount":150}`. Changed payload: `{"orderId":123,"amount":"150"}`. A consumer expecting numeric `/order_id` and `/amount` now sees a missing path and a type change. The similar field name is only a possible rename; verify the producer contract first.

1. Record each required downstream JSON Pointer path and expected type.
2. Compare before and after samples, including missing, null and wrong-type cases.
3. Route failures to review rather than silently coercing fields.
4. Validate a batch of redacted samples and separately test the workflow in a controlled environment.

Optional tool maintained by this guide's author: [Workflow Payload Guardian](https://mcpize.com/mcp/workflow-payload-guardian) offers read-only comparison, dependency validation and batch validation. Check the listing for current free and paid quotas. It does not monitor, execute or automatically repair workflows. Use fictional or redacted data only.

## Request a fixed-scope automation audit

For teams using n8n, Make, Zapier or custom APIs: if a webhook payload or JSON mapping changes, we offer a small, clearly scoped review before you commit to a larger repair project.

**Workflow Payload Audit — proposed starting price: USD 49.** One workflow, a fictional or redacted before/after payload pair, and up to 10 downstream field dependencies. Deliverable: written findings identifying missing fields, type mismatches, candidate renames, and a prioritized validation checklist. No production access or deployment is included. Any implementation work requires a separate agreed scope and quote.

[Request a quote](https://github.com/Yachouya/us-business-automation-guides/issues/new?title=Workflow%20Payload%20Audit%20inquiry). State your automation platform, the type of issue, and desired outcome only. **This is a public issue: do not attach payloads, customer details, credentials, or private business records.** We will agree a secure exchange method, eligibility, payment method and scope before any paid work starts.

Prefer self-service? [Workflow Payload Guardian](https://mcpize.com/mcp/workflow-payload-guardian) provides sample comparison and validation, with a free tier and optional paid plan. The examples above are illustrative, not customer case studies.
