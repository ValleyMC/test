# Scope: Customer Invoice Upload & Verification

**Product:** Connect / My Vehicle customer portal
**Status:** Draft for review
**Date:** 16 December 2026

---

## 1. Summary

Customers can upload a photo or PDF of a service invoice from any workshop. The system reads the invoice, turns it into structured data, checks that the workshop is a real, trading New Zealand business, and adds a **Verified** entry to the vehicle's digital service history.

Each upload does three things:

1. **For the customer:** a clean, tappable record of what was done, when, by whom, and at what odometer reading. This adds value when they sell the car.
2. **For the shared / resale view:** the same record **without any pricing**.
3. **For us:** the full priced line items go into an anonymised analytics store. Over time this lets us build a picture of what servicing costs across New Zealand, and how and where people service their cars.

## 2. Goals and non-goals

### In scope (v1)
- Upload from the portal in two ways: **take a photo** with the phone camera, or **upload a file** (photo from the gallery, or a PDF). See §4a.
- Multi-page invoices: several photos or a multi-page PDF go into one record
- Asynchronous processing. The upload never blocks the web server.
- Extraction through a managed document AI service into a fixed JSON schema
- Business verification against NZBN and Google Places. This must pass before the record can show **Verified**.
- A rebuilt invoice view (the "callable" invoice) inside the portal
- Pricing redacted from the customer-shared and resale views by a field whitelist
- Priced line items normalised into service categories and tagged by region for analytics
- A manual review queue for low-confidence or failed checks

### Out of scope (v1)
- Running OCR or vision models on our own servers or on a Raspberry Pi (see §9)
- Confirming the invoice with the workshop directly (planned for v2, §12)
- A public pricing portal. v1 only collects the data; the portal is a later phase.
- Invoices from outside New Zealand

## 3. User flow

```
Customer taps "Add service record"
        │
        ▼
Take photo(s) / pick photo / upload PDF  ──►  Record created, status = PROCESSING
        │                 ("We're checking your invoice…")
        ▼
[Queue] → Worker: extract → map fields → verify business → classify
        │
        ├── All checks pass ─────────►  status = VERIFIED   ✅
        ├── Some checks weak ────────►  status = NEEDS_REVIEW (staff queue)
        └── Business not found ──────►  status = UNVERIFIED (kept, not badged)
        │
        ▼
Customer gets a notification. The record appears in the vehicle's service history.
```

The customer can tap any record to see two tabs: **Summary**, the rebuilt invoice, and **Original**, the photo or PDF they uploaded. The Summary tab shows: workshop, date, odometer, technician, work performed and parts. Prices are shown only to the vehicle owner, and only if we decide to show them (§7).

## 4. Architecture

```
 Portal (web/app)
     │  1. upload to object storage (pre-signed URL, direct from client)
     │  2. POST /service-records  → enqueue job
     ▼
 API server ──► Job queue (e.g. SQS / Redis / Postgres-backed)
                     │
                     ▼
               Worker service  (separate process / host)
                 ├─ Document AI  (Google Document AI / AWS Textract / Azure DI)
                 ├─ Field mapper → canonical JSON
                 ├─ Business verifier → NZBN API, Google Places API
                 ├─ Line-item classifier → service categories
                 └─ Writes:
                      • service_record (private, full JSON)
                      • service_record_public (whitelisted projection)
                      • analytics_line_items (anonymised)
```

**Key decisions**
- **Nothing heavy runs on the web server.** Uploads go straight to object storage. The API only puts a job on the queue. Workers can be scaled up, slowed down or paused without affecting the portal.
- **The worker is stateless and safe to retry.** A job can run again without creating duplicate records. Use the upload ID as the idempotency key.
- **Keep the original file(s).** Photos and PDFs are stored privately in their original form, with GPS data removed. Normalised page images and previews are stored next to them. Keep them for audit, for the Original tab, and for re-processing when the models improve.

## 4a. Photos and PDFs: capture, processing and viewing

Customers can either take a photo of a paper invoice or upload the PDF the workshop emailed them. Both go through the same pipeline and can be viewed in the portal afterwards.

### Accepted inputs
| Input | Formats | Notes |
|---|---|---|
| **Camera capture** (in-app) | JPEG | Main path for paper invoices. Allow several shots for multi-page invoices ("Add another page"). |
| **Photo from gallery** | JPEG, PNG, HEIC/HEIF (iPhone default), WebP | Convert HEIC to JPEG on the server. Many browsers can't display HEIC. |
| **PDF** | PDF, single or multi-page | Usually an emailed invoice. May be a **digital PDF** with a text layer, or a **scanned PDF** that is only images. |

Limits for v1, to be tuned: up to 10 pages or images per record, about 20 MB per file. Check the real file type from the file contents, not the extension.

### Capture experience (photos)
- An in-app camera with a **page outline guide** and **auto-crop / perspective correction**, so the invoice is flat and square
- Quick checks on the device before uploading: **blur, glare, too dark, page cut off**. Show "Retake?" straight away, so the customer isn't asked to come back later.
- The customer can reorder or delete pages before submitting
- Images are compressed on the device, with a target of around 2–3 MB a page, which is still sharp enough for OCR

### Server-side processing (in the worker, before extraction)
1. **Validate and sanitise:** virus scan, file type check. For PDFs, strip any embedded JavaScript, attachments and form actions.
2. **Normalise images:** convert HEIC to JPEG, apply EXIF orientation, deskew and crop.
3. **Strip photo metadata:** remove EXIF data from the stored copy, including **GPS location**, device and timestamp. Customers often don't know their photos carry their home location.
4. **PDF handling:**
   - **Digital PDF** with a text layer: read the text directly as well as running the document AI. This is more accurate, and may be cheaper.
   - **Scanned PDF:** treat each page as an image and send it through OCR.
5. **Build one document:** combine multiple photos into one record in page order. Send them to the document AI together so totals and line items spread across pages are read as one invoice.
6. **Make previews:** a thumbnail for the service history list, page images for viewing, and a combined PDF of all pages so the customer can download one file.

### Viewing and rendering
- **Summary tab (rebuilt invoice):** built from the extracted JSON. This is the main view. It is clean and consistent whatever the photo quality, and it's the only view used in the shared / resale view (with prices removed, §7).
- **Original tab:** an image viewer with pinch-zoom and page thumbnails for photos, or an in-app PDF viewer for PDFs. Visible to the **vehicle owner only**.
- **Source highlighting (nice-to-have):** tapping a field in the Summary highlights where it came from on the original page, using the bounding boxes the document AI returns. This makes it easy for the customer and review staff to check values.
- **Download:** the owner can download the original, or the combined PDF.
- Originals are served through **short-lived signed URLs**, never public links.

### Review queue
Staff see the original next to the extracted fields and can correct them. Corrections are saved and used to measure extraction accuracy over time.

## 5. Extraction and field mapping

### Provider
Start with one managed invoice/expense parser:

| Option | Notes |
|---|---|
| Google Document AI (Invoice Parser) | Strong on invoices; fits well if Google Places is also used |
| AWS Textract (AnalyzeExpense) | Good if the stack is already on AWS |
| Azure Document Intelligence (Invoice model) | Comparable accuracy |

All three charge per page. Cost is roughly in the **cents-per-page** range, so a few thousand invoices a month should cost tens of dollars. **Check current pricing before committing.** It changes and differs by region. Put the provider behind an interface so it can be swapped later.

### Canonical invoice schema (v1)

```json
{
  "workshop": {
    "name": "Green Island Automotive Services",
    "address": "…",
    "phone": "…",
    "gst_number": "…",
    "nzbn": "…"
  },
  "invoice": { "number": "…", "date": "2026-11-03" },
  "vehicle": { "rego": "…", "vin": "…", "odometer_km": 84210 },
  "technician": "…",
  "work_summary": "…",
  "line_items": [
    {
      "type": "labour | part | fluid | sundry | fee",
      "description": "Replace front brake pads",
      "category": "brakes.pads.front",
      "part_number": "…",
      "quantity": 1,
      "unit_price": 0.0,
      "total": 0.0
    }
  ],
  "totals": { "subtotal": 0.0, "gst": 0.0, "total": 0.0 },
  "extraction": { "provider": "…", "confidence": 0.0, "raw_ref": "…" }
}
```

### Consistency checks (part of verification)
- The vehicle **rego and/or VIN** on the invoice matches the vehicle in the portal.
- **Odometer** is not lower than the vehicle's previous recorded readings.
- **Invoice date** is not in the future and is consistent with the odometer timeline.
- **Totals add up**: line items + GST = total, with GST at 15%.
- **Duplicate detection**: the same workshop and invoice number, or the same file hash, has not been uploaded before.

## 6. Business verification (before "Verified")

A record can only show **Verified** if the workshop on the invoice is confirmed as a real, trading NZ business.

| Check | Source | What it proves | Weight |
|---|---|---|---|
| Business is registered and active | **NZBN API** (free, government register) | Legal entity exists and is not removed or struck off | Required |
| GST number matches | NZBN record (only where the business has published its GST number) | Invoice belongs to that entity | Strong |
| Business exists at that address | **Google Places API** (Text Search / Place Details) | Real, public-facing workshop at the stated location | Required |
| Category is automotive | Google Places `types` (e.g. `car_repair`) | It's a workshop, not an unrelated business | Supporting |
| Not permanently closed | Google Places `business_status` | Was trading at or around the invoice date | Supporting |
| Phone / name similarity | Places vs. invoice (fuzzy match) | Invoice details agree with the public listing | Supporting |

**Decision rule (v1, to be tuned):**
- **VERIFIED**: NZBN active **and** a Google Places match (name + address) **and** the vehicle consistency checks from §5 pass.
- **NEEDS_REVIEW**: one source matches but the other is weak or missing, or extraction confidence is low.
- **UNVERIFIED**: no business match in either source. The record is kept in the customer's history but has no badge.

**Caching:** store verified workshops in a `workshops` table keyed by NZBN and Google `place_id`. Re-check them every 30–90 days. Most uploads will come from the same few hundred workshops, so after the first few weeks most checks will be served from the cache. This keeps API costs low.

> ⚠️ **What "Verified" means.** These checks show that the workshop is real and that the invoice is consistent with the vehicle. They **do not** prove that the work was done. Someone could fake an invoice from a real workshop. The customer-facing wording should say exactly what was checked, for example *"Verified workshop · details match this vehicle"*. The stronger proof, confirmation by the workshop itself, is v2 (§12).

## 7. Display and redaction

There are **two separate projections** of each record. Redaction is enforced in the data layer, not only hidden in the UI.

| Field | Owner view | Shared / resale view | Analytics store |
|---|---|---|---|
| Workshop name, location | ✅ | ✅ | Region only |
| Date, odometer | ✅ | ✅ | Month, odometer band |
| Work summary, line descriptions | ✅ | ✅ | Category only |
| Technician | ✅ | ✅ (optional, decision needed) | ❌ |
| Part numbers | ✅ | ✅ | ✅ |
| **Unit prices, totals, GST** | *Decision needed* | ❌ **never** | ✅ |
| Customer name, address, phone | ❌ (stripped) | ❌ | ❌ |
| Original photo(s) / PDF | ✅ (owner only, Original tab) | ❌ | ❌ |

- The shared view is built from a **field whitelist**, so new fields are private by default.
- The original image will still show prices, so it must **never** be exposed in the shared view.

## 8. Analytics: NZ servicing map

**Goal:** what servicing costs, what gets done and how often, broken down by region, vehicle and workshop type.

- **Normalise** each line into a standard service taxonomy (for example `service.minor`, `brakes.pads.front`, `wof`, `tyres.fitting`, `cambelt`). Start with rules and keyword matching, then add an LLM classifier for leftovers, with sampled human checks.
- **Tag** each record with workshop region (regional council / territorial authority), vehicle make / model / year band, odometer band, and month.
- **Store separately** from customer records, with no customer ID, rego or VIN. Use only a one-way hashed vehicle key if repeat-visit analysis is needed.
- **Minimum group size:** don't publish or display any figure built from fewer than *k* (for example 10) records or 3 workshops. This stops anyone being identified from the numbers.
- **Later outputs:** regional price bands per job type, service-interval patterns, and workshop density / coverage maps.

## 9. Why not self-host (PyTorch / Raspberry Pi)?

| | Managed document AI | Self-hosted on server | Raspberry Pi |
|---|---|---|---|
| Impact on portal | None (separate service) | High CPU/RAM, slows everything | None, but very slow |
| Field accuracy on invoices | High, pre-trained | Needs tuning and training | Basic OCR only (Tesseract) |
| Ops burden | Low | High | Medium, single point of failure |
| Cost at low volume | ~cents per page | Server capacity | Hardware only |

**Decision:** use a managed service for v1. The queue/worker design means we could move to self-hosted later without changing the portal.

## 10. Privacy and legal (NZ Privacy Act 2020)

- **Upload terms** must state plainly that invoice data, including pricing, is stored and used in **anonymised, aggregated form** for analytics.
- **Collect the minimum.** Strip the customer's name, address and contact details from extracted data. Keep them only in the original file, which only the owner can access.
- **Retention:** set retention periods for the original files and extracted JSON. Support deleting both when the customer asks or closes their account.
- **Third-party processors:** record which provider processes the documents and in which region. Prefer a provider whose data stays in Australia or NZ if one is available. Disable any use of our data for provider training.
- **Workshop data:** workshop names are business information, not personal information. Still, avoid publishing per-workshop prices without considering the commercial and relationship impact.

## 11. Data model (outline)

- `service_record_pages` — record_id, page_no, source_type (camera / gallery / pdf), original_ref, normalised_ref, thumbnail_ref, sha256
- `service_records` — id, vehicle_id, owner_id, status, combined_pdf_ref, extracted_json (private), created_at, verified_at
- `service_record_checks` — record_id, check_name, result, evidence (JSON), checked_at
- `workshops` — id, name, nzbn, gst_number, google_place_id, address, region, status, last_verified_at
- `analytics_line_items` — category, region, make/model/year band, odometer band, month, labour/parts split, price (no customer, rego or VIN)
- `review_queue` — record_id, reason, assigned_to, outcome

## 12. Phasing

| Phase | Deliverables |
|---|---|
| **v1 — MVP** | Photo capture (multi-page) + photo/PDF upload → queue → extraction → schema mapping → NZBN + Google Places verification → statuses → Summary + Original views → redacted shared view → staff review queue |
| **v1.1** | Line-item categorisation and region tagging → analytics store → internal dashboards |
| **v2** | Workshop confirmation: email or SMS to the workshop to confirm the invoice ("Workshop-confirmed" badge, the strongest tier). Workshop sign-up and direct digital invoice feed. |
| **v3** | Public or partner **service-price portal** built on the aggregated data |

## 13. Open questions

1. Should the **owner** see their own prices in the rebuilt invoice, or never?
2. Should the **technician name** appear in the shared or resale view?
3. Which document AI provider? This mostly depends on which cloud we already use.
4. Are the **Verified** and **Needs review** thresholds right? Who staffs the review queue, and what is the turnaround target?
5. Wording of the badge and the upload terms (needs legal review).
6. Can a customer upload invoices from before they owned the vehicle?
7. Do we offer an "email your invoice to us" address (for example, invoices@…) as well as in-app upload? Many workshops already email PDFs.

## 14. Rough running costs (to validate)

| Item | Driver | Indicative |
|---|---|---|
| Document AI | per page | Cents per page. Check current list price. |
| Google Places | per lookup, mostly cached | Low after cache warm-up. Check the current Places API (New) SKU pricing. |
| NZBN API | per lookup | Free (registration required) |
| Queue, worker, storage | per month | Small. One small worker instance handles low thousands of uploads a day. |
