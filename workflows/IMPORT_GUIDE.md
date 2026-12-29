# Import guide · Purchase order to active customer (Make)

Two Make scenarios that receive purchase orders, read them with AI, check them against fixed rules and HubSpot, and turn them into active customers. Designed and built by Javiera Arancibia for Stockelo, a B2B SaaS demo company.

| File | Scenario | What it does | Modules |
|---|---|---|---|
| `01_orders_and_decisions.json` | STK-P2 · Orders & decisions | Intake, file check, AI reading, rules, HubSpot, accounting, welcome email, approvals and error handling | 208 |
| `02_mail_relay.json` | STK-P2 · Mail relay | Receives emails and forwards attachments and approval replies to scenario 01 with the secret key | 20 |

Both fit in Make's Free plan (2 active scenarios, 1,000 credits a month).

## 1. Connections
Create them in Make and select them on the modules that ask:

| Placeholder | Connection |
|---|---|
| `__CONN_GEMINI__` | HTTP app, **API key** type, used by modules 8 and 502. Key: your Google Gemini API key. Placement: in the header. Parameter name: `x-goog-api-key`. Allowed service URL: `https://generativelanguage.googleapis.com`, so the key can only travel to Google |
| `__CONN_HUBSPOT__` | HubSpot, with read access to companies, and read and write access to deals and notes |
| `__CONN_SHEETS__` | Google Sheets |
| `__CONN_GMAIL__` | Gmail, with permission to send |
| `__CONN_TELEGRAM__` | Telegram bot, for alerts |

## 2. HubSpot
The system never creates companies or deals. It closes a deal that already exists.

| Object | Property | Type | Value |
|---|---|---|---|
| Company | `stk_clave_empresa` | Single-line text, unique | `dom:` + the billing email domain, for example `dom:brightleaf-demo.com` |
| Deal | `stk_plan_sugerido` | Dropdown | `Starter`, `Growth`, `Pro` |

The scenario reads the `default` pipeline. Replace each `__STAGE_ID_*__` with your own stage ID:

`__STAGE_ID_NEW__` · `__STAGE_ID_NEEDS_INFO__` · `__STAGE_ID_AWAITING_APPROVAL__` · `__STAGE_ID_QUALIFIED__` · `__STAGE_ID_DEMO_BOOKED__` · `__STAGE_ID_CLOSED_WON__`

## 3. Google Sheets
Create one spreadsheet with five tabs. Names and column order must match exactly, with the headers in row 1.

**Registro** (every intake)
```
received_at,intake_id,channel,sender,subject,file_name,file_type,file_size_bytes,file_sha256,status,notes,batch
```
**Lectura** (what the AI read and what the rules decided)
```
read_at,intake_id,file_name,model,is_po,company,po_number,currency,total_printed,lines_count,suspicious_instructions,low_legibility,unreadable_fields,tokens_in,tokens_out,raw_json,tokens_thoughts,tokens_total,multiple_documents,batch,action,reasons,total_source,lines_sum,code_fixes,as_of,hubspot_deal_id,crm_check,ai_attempts
```
**Contabilidad** (accounting, one row per order line)
```
booking_date,po_date,po_number,line_number,customer_legal_name,tax_id,billing_email,sku,description,quantity,unit_price,line_subtotal,tax_amount,currency,billing_period,order_total_reference,total_source,approval_type,hubspot_deal_id,intake_id,file_sha256,code_fixes,batch
```
**Clientes** (active customers)
```
activated_at,customer_legal_name,billing_email,language,plan,billing,extra_users,onboarding,priority_support,status,order_total_usd,hubspot_deal_id,po_number,intake_id,welcome_sent_to,batch
```
**Decisiones** (every approval email received, valid or not)
```
decided_at,result,decision,intake_id,code_first_12,sender,deal_id,detail,batch,subject
```

## 4. Data store
Create a data store with these fields, all of type text. It holds the duplicate locks and the one-time approval codes.
```
intake_id,kind,seen_at,token,status,expires_x,deal_id,deal_stage,order_key,payload,facts,reasons,file_name,file_sha256,batch,decided_at,decided_by,decision
```

## 5. Import the scenarios
1. Make a copy of both JSON files and replace the text placeholders below in any text editor. They appear many times, so this is faster than editing them inside Make.

| Placeholder | Value | File |
|---|---|---|
| `{{SPREADSHEET_ID}}` | Your spreadsheet: the long code in its address | 01 |
| `{{TELEGRAM_CHAT_ID}}` | The chat that receives alerts | 01, 02 |
| `{{TEST_RECIPIENT_EMAIL}}` | The inbox for review and welcome emails | 01 |
| `__TEST_RECIPIENT_EMAIL__` | People allowed to approve, in lowercase and separated by commas **with no spaces**, for example `ana@example.com,leo@example.com` (module 201). With a space or a capital letter, a valid approver is rejected | 01 |
| `__STAGE_ID_*__` | Your six HubSpot stage IDs | 01 |
| `{{DATA_STORE_ID}}` | Your data store: the number in its address | 01 |

2. In Make, create an empty scenario, open the menu and choose **Import blueprint**. Import 01, then repeat with 02.
3. Select your connections on the modules that ask for them.

## 6. Connect the two entrances and switch on
1. **Webhook (scenario 01).** In module 1, create a custom webhook. It replaces `{{WEBHOOK_ID}}`. In its settings, add an API key: Make then expects it in the `x-make-apikey` header, and calls without it are rejected before the scenario starts.
2. **Mailhook (scenario 02).** In module 1, create a mailhook. It replaces `{{MAILHOOK_ID}}`. Its email address is where customers send orders and where approval replies arrive.
3. Three values exist only now. Export each scenario's blueprint, replace them, and import it again:

| Placeholder | Value | File |
|---|---|---|
| `{{WEBHOOK_URL}}` | The full address of the webhook, starting with `https://` | 02 |
| `{{STK_P2_WEBHOOK_KEY}}` | The API key you added to the webhook | 02 |
| `{{MAILHOOK_ADDRESS}}` | The email address of the mailhook, used by the Approve and Reject buttons | 01 |

4. Set **both** scenarios to run **Immediately**. Make can reset the schedule on import, and with a 15-minute schedule approvals arrive late.
5. Keep **sequential processing** on in 01, so two orders can never claim the same deal.
6. Activate 01, then 02.

## 7. Send a test order
Use a PDF, PNG, JPG or CSV under 5 MB. The order date must be within the last 90 days, or the order goes to review with `order_date_out_of_range`:

```bash
curl -X POST "https://YOUR-WEBHOOK-URL" \
  -H "x-make-apikey: YOUR_SECRET_KEY" \
  -F "file=@purchase-order.pdf" \
  -F "channel=api" -F "sender=test" -F "subject=Test order" -F "batch=test-1"
```

Look at the last row of **Lectura**: `action` says what was decided and `reasons` says why. If the company has no open deal in HubSpot, the expected result is `review` with `no_open_deal`.

Send the same file twice with the same `batch` and the second one stops at the entrance: **Registro** shows `duplicate`, a Telegram alert goes out and no AI call is made. Change the `batch` value to test the file again.

## Adapt it to your business
- **Price list:** codes and prices live in the AI instructions (modules 8 and 502) and in the rules (module 37). The descriptions sent to accounting are in modules 70 and 225. Change all of them together.
- **Automatic limit:** orders above US$2,500 always go to a person (rule in module 37, message text in module 10).
- **Time zone:** dates use `America/Santiago`.
- **Languages:** welcome emails go out in Spanish or English. Telegram alerts are in Spanish for order intake and in English for approvals.
- **AI model:** set in module 2 (variable `model`). The default is `gemini-3.6-flash`.
- **AI time limit:** 200 seconds for the first call (module 8) and 170 for the retry (module 502). Make's Free plan stops any run at 5 minutes, so keep the total below that.

## Safe by default
- **Emails go to your test inbox**, never to the customer, until you change the recipient.
- **The AI never decides.** It reads; the rules and HubSpot decide.
- **No personal data or secrets in these files.** Keys, addresses and account IDs are placeholders.
