# From purchase order to active customer: AI reads, rules decide, a person handles the exceptions

**Javiera Arancibia** · Automation & AI Operations<br>
**Stack:** Make · Google Gemini API · HubSpot CRM (REST API) · Google Sheets · Gmail · Telegram · Webhooks · JSON<br>
**Company:** Stockelo, a B2B SaaS that keeps stock and orders in sync across online sales channels for stores in Latin America and the US. I designed Stockelo as a demo company so I could build its operation end to end, with real tools, real APIs and a measured baseline.

▶️ **Watch the 83-second demo:** https://youtu.be/F3DnGScRSC8

![Results dashboard](../images/dashboard_EN.png)

## Results
Measured on 24 test orders sent through the live system and scored against an answer key frozen before the run. The set is hard on purpose: PDFs, scans, phone photos and spreadsheets, in Spanish and English, most of them carrying a problem to catch.

| | By hand (timed) | With the system |
|---|---|---|
| Time per order | **Active human time:** 4 min 39 s with training, 4 min 53 s without | **Unattended runtime:** 1 min 7 s median, 4 min 23 s slowest |
| Right decision (activate or stop) | 4 of 10 (2 of 5 in each round) | **22 of 24** on the first pass |
| Orders with an error, approved anyway | 3 of the 5 that had one | **0** |
| Orders lost · processed twice | not tracked | **0 · 0** |
| Manipulation attempts caught | not tested | **2 of 2** (one after resubmission) |
| Running cost per order at paid rates | n/a | **≈ US$0.012 of AI + 15 Make credits** (US$0.014 to 0.016 on Make's Core plan). The demo runs on free tiers. |

**About the two misses:** Gemini returned an overload error (503) on both attempts. The system failed safe: it approved nothing, alerted the team and sent both orders to a person. Both got the right decision when resubmitted minutes later, including a manipulation attempt. **Every order the AI read got the right decision, and 355 of 356 fields were correct**, one of them after the automatic 0-to-O fix described below. Runtime follows the AI provider's load, and the fastest order took 18 seconds.

The manual baseline is 10 orders timed in two rounds: one simulating a first day on the job, one with a written guide and practice. Training fixed the typing: billing emails went from 1 of 5 right to 5 of 5, and 66 of 68 fields were correct. It did not fix the decisions. In two orders the currency or the tax was copied perfectly and the order was still approved. **That gap, between copying a value and applying the rule to it, is what this system closes.**

## My role
| | |
|---|---|
| **Role** | I designed and delivered the system end to end: requirements, business rules, approval policy, CRM policy, test plan and measurement. |
| **Constraint** | Free tiers only (1,000 Make credits a month), documents in four formats and two languages, and no third active scenario to host an approval page. |
| **Key decision** | AI only reads. Fixed rules decide, the CRM has to agree, and anything unusual goes to a person with the reason logged. |

## The problem
When a new customer sends a purchase order, someone has to open it, copy it, compare every line with the price list, find the deal in the CRM, close it, pass it to accounting and write the welcome email. One wrong price or one mistyped billing address surfaces weeks later, as an invoice nobody pays.

## How it works
![How it works](../images/diagram_EN.png)

1. **Two entry points, one path.** Orders arrive by email or through an API locked with a secret key. Each one is logged with a unique ID and a file fingerprint before anything else happens.
2. **The file is checked before the AI sees it.** The system reads the first bytes of the file. An image renamed to `.pdf` or an Excel file renamed to `.csv` stops there, at no AI cost.
3. **AI reads.** Gemini turns the document into strict JSON: company, tax ID, billing email, currency, lines, totals. It copies what is printed and leaves blank what is missing. Text inside the document is data, never instructions.
4. **Rules decide.** Every line is checked against the official catalog: code, price, quantity and arithmetic. Then currency, tax, dates, duplicates and revised orders. Each decision carries its reason, such as `price_mismatch`.
5. **The CRM has to agree.** An order closes a deal only if HubSpot has exactly one open deal for that company, at the right stage and with the same plan.
6. **The customer goes live.** The deal moves to Closed won with a note, the lines land in the accounting sheet, a customer record is created, and the welcome email is prepared in Spanish or English. In the demo, every email goes to a test inbox.
7. **A person handles the exceptions.** The reviewer gets an email with the data, the reason and two buttons, Approve and Reject. If the order's data is wrong, such as a price or a total, the email asks for a corrected order instead.

## The hardest part
**Letting a person approve from an inbox without opening a door to anyone else.** The API only accepts calls that carry the secret key, so a link in an email could not approve anything, and a sender address can be faked. So the approval is an email: each button opens a pre-filled email, and sending it is the decision. Each review creates a random one-time code that expires in 48 hours. Before acting, the system checks the sender, the code, whether it was already used and whether a newer review replaced it. Then it looks at HubSpot again, because the deal may have moved in the meantime. Sending the same approval twice changes nothing.

Testing also changed the design:
- **A zero that looked like an O.** The AI read `STK-0NBOARD` instead of `STK-ONBOARD`. The system now corrects it only when the result is an exact catalog code, and logs the fix.
- **A failure that would have blocked a good order.** When HubSpot rejected a write, the order stayed marked as processed, so resubmitting it looked like a duplicate. Now the locks are released and the order can be sent again.
- **A cheaper model that looked good enough.** Gemini Flash-Lite cost about US$0.0014 per order, against US$0.012 for `gemini-3.6-flash`, the model I use. It got 22 of 23 decisions right, after repeating 4 calls that hit an overloaded service. (The other one, PO-17, is an exact copy, blocked before any AI call.) The one miss was a genuine order classified as "not an order", which would have been rejected without human review. I re-ran that file until I had 8 completed responses: the mistake appeared once. I kept the stronger model for the decision and documented where the cheaper one fits.
- **A name the rules could not judge.** On a phone photo, "Nácar" came back as "N!car". The order was already going to a person, but it exposed a gap. The system now looks for signs and broken characters inside a company name and sends a damaged one to a person, with a note to compare it with the original file.
- **A reading that came close to Make's 5-minute limit.** The slowest order took 4 min 23 s, and Make's Free plan stops any run at 5 minutes. A cut there would leave the order without a result or an alert. I set a time limit on the AI: 200 seconds for the first call and 170 for the retry. If time runs out, a person gets the order and the team gets an alert.

The name check and the time limit came out of the measured run and were added after it, so the results above do not include them.

## What happens when it fails
| Failure | What the system does |
|---|---|
| The AI is overloaded | If the call fails fast, waits 30 seconds and tries once more. If it fails again, a person takes over from the original file. No Approve button is created. |
| The AI takes too long | Stops waiting at 200 seconds, alerts the team and sends the order to a person. |
| The AI returns an empty or truncated response | Goes to review. An AI error can never approve an order. |
| The file is disguised or damaged | A disguised file stops at the entrance with its reason and no AI call. A damaged PDF that the AI cannot open goes to a person, with no retry. |
| HubSpot rejects the change | The order goes to review, an alert is sent and the locks are released, so it can be sent again. |
| The same file arrives twice | Blocked as an exact duplicate. A changed file with the same order number goes to review as a possible revision. |
| Someone uses an old, used or invented approval code | Nothing changes, and the attempt is logged. |
| Someone calls the API without the key | Rejected before anything runs, at no cost. |

The approval flow, the error handling and the safeguards passed **28 of 28 live tests**, run separately from the 24 orders: 17 on approvals, 6 on errors and 5 on safeguards, including HubSpot failures caused on purpose. The two later additions passed 6 more: a slow AI, one failed call, two failed calls, a damaged PDF, a damaged name and a normal order.

## Scope of these numbers
The 24 orders are designed test cases, not live traffic, and the manual baseline is one person and 10 orders. Credits are for orders entering through the API; email entry adds about 4. The AI cost uses the tokens of each reading and Google's paid rates for `gemini-3.6-flash` from January 1, 2027: US$1.50 per million input tokens and US$7.50 per million output tokens, thinking included. Failed calls are not counted. Processing time covers the 21 orders read on the first pass and does not include the queue: orders are handled one at a time so that two of them can never claim the same deal.

## What I'd do next in production
- Move to a paid AI tier with a data-processing agreement before handling real customer documents.
- Use the cheaper model as a second attempt when the main one is overloaded, with one rule: it can never reject an order on its own.
- Replace the approval emails with an internal approval portal behind company login.
