# Case Study: AI Invoice Automation — Airtable + Make.com + OpenAI

**Role:** Sole builder (scenario design, API integration, data model, prompt engineering)  
**Stack:** Make.com, Airtable, OpenAI API (gpt-4o-mini), Google Docs, Gmail

---

## The problem

Service businesses — freelancers, consultants, small agencies — spend real time on invoice creation that should be zero-touch: pulling client details, filling in service descriptions, calculating totals, formatting a document, and emailing it. Every step is manual, every invoice is a copy-paste job, and the rate of errors (wrong totals, missing fields, forgotten follow-ups) goes up as the client roster grows.

The ask: when a service request is logged, the invoice should write itself, land in the client's inbox, and update its own status — without the business owner touching it.

---

## What was built

A Make.com scenario triggered by new Airtable records that:

1. Reads client and service details from the Airtable record
2. Sends them to OpenAI (gpt-4o-mini) with a structured invoice prompt
3. Creates a formatted Google Doc with the generated invoice
4. Emails the doc link to the client
5. Writes the Google Doc URL back to Airtable and flips the record status to **Invoice Ready**

Full loop — from a new row in a spreadsheet to a delivered invoice — with no manual steps.

---

## Design decisions worth noting

### Provider routing, not hardcoding
The scenario uses a Make.com Router with an **AI Provider** field on the Airtable record controlling which branch runs (OpenAI or Anthropic). Switching providers means changing one field value — no touching the scenario. This pattern applies anywhere you want runtime control over an automation without re-editing it.

### Data structure body over raw JSON
The OpenAI HTTP call uses Make.com's **data structure** body input method rather than a raw JSON string. The reason: long-text fields from Airtable (like service descriptions) contain line breaks that silently break raw JSON strings at runtime. The data structure approach lets Make.com handle serialization and escaping, so the automation doesn't fail on real-world input.

### Auto-number invoice IDs
Invoice numbers use Airtable's **Auto number** field type — sequential, collision-free, requires no logic in the scenario or the prompt. A small decision that removes an entire class of potential issues (duplicate numbers, gaps, manual entry errors).

### Two trigger modes
The scenario supports two entry points: **Watch Records** for ongoing automation (fires automatically on new records) and **Search Records** for batch-processing existing records. The switch is structural — one trigger module replaces the other — rather than a fragile conditional inside a single flow.

---

## Result

A new service request record in Airtable produces a delivered invoice in under 30 seconds: OpenAI drafts it, Google Docs formats it, Gmail sends it, and Airtable reflects the updated status and document link.

The scenario is published publicly on Make.com:  
[View scenario →](https://us2.make.com/public/shared-scenario/5F6FR14Ou8m/integration-airtable)

---

## Honest gaps

- **Template styling:** the Google Doc output is clean plain text, not a pixel-perfect branded invoice. A production version would use a Google Docs template with logo, colors, and layout — the automation logic stays identical, only the document shell changes.
- **Payment integration:** the scenario stops at delivery. A full accounts-receivable workflow would add a Stripe or payment-link generation step after the invoice is sent.
- **Error handling:** the current scenario has no retry logic for API failures. A production deployment would add a Make.com error handler route and a status flag for failed runs.

---

*Built as a portfolio demonstration. Client details in the Airtable records are fictional.*
