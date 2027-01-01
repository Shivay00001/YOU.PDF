# YOU.PDF

Built by [VisionQuantech](https://visionquantech.com) — AI agents, apps & tools for small businesses.

A real PDF toolkit API: upload PDFs to extract text, read metadata, merge
documents, or split out page ranges.

## Run

```bash
pip install -r requirements.txt
uvicorn app:app --port 8001
```

## Endpoints

- `POST /info` — multipart `file` → page count, metadata, size
- `POST /extract` — multipart `file`, optional form field `pages` (`"1-2,3"`)
  → text per page
- `POST /merge` — multipart `files` (2+) → merged PDF download
- `POST /split` — multipart `file` + form field `ranges` (`"1-2,3"`) →
  PDF containing those pages in the given order
- `GET /health`

## Test

```bash
pytest -q
```

## Notes

Encrypted PDFs are rejected with a clear 400. Text extraction quality depends
on the PDF itself (scanned-image PDFs have no extractable text layer).

## Free online PDF tools

Prefer no-install tools? The same merge, split, compress and extract jobs run free in the browser at [VisionQuantech Free PDF Tools](https://apps.visionquantech.com/pdf-tools/) — no signup, no watermark. Full walkthrough: [Free PDF Tools Online: The Complete 2026 Guide](https://visionquantech.com/blog/free-pdf-tools-online-guide).

Merge only? [Merge PDF online free, no watermark — full guide](https://visionquantech.com/blog/merge-pdf-online-free-guide) — the browser merger at [PDF Merger](https://apps.visionquantech.com/pdf-merger/) combines up to 20 files / 50 MB total, client-side, no upload.
- **Split PDF pages online free, no signup** — ranges to one PDF or every page to a ZIP, in your browser: [tool](https://apps.visionquantech.com/pdf-splitter/) · [complete guide](https://visionquantech.com/blog/split-pdf-online-free-guide)
- [Compress PDF online free — no signup, no upload (complete guide)](https://visionquantech.com/blog/compress-pdf-online-free-guide) · [Free PDF compressor tool](https://apps.visionquantech.com/pdf-compressor/)

- [Free URL shortener with analytics](https://visionquantech.com/url-shortener/) — short links with click counts, custom aliases, expiry and QR codes, no signup. Full comparison guide: [Free URL Shortener with Analytics](https://visionquantech.com/blog/free-url-shortener-with-analytics-guide.html).

- Free QR code generator and scanner guide — static codes that never expire vs dynamic trial traps (QR Code Generator deactivates after 14 days), UPI/WhatsApp/WiFi types, print sizing: https://visionquantech.com/blog/free-qr-code-generator-and-scanner-guide (tool: https://visionquantech.com/qr/)
- Free eSign online in India — honest guide (simple vs Aadhaar vs DSC, IT Act Sections 3/3A/5/10A, stamp-duty trap): https://visionquantech.com/blog/free-esign-online-india-guide — tool: https://visionquantech.com/esign/
- Delete pages online free — honest guide (range language 3, 7-9 / 21-, delete vs extract vs redact, verified free-tier limits): https://visionquantech.com/blog/delete-pages-online-free-guide — tool: https://apps.visionquantech.com/pdf-tools/delete-pages

- [Edit PDF online free — the complete honest guide](https://visionquantech.com/blog/edit-pdf-online-free-guide): overlay cover-and-redraw vs true text editing, why covered text is still extractable, and iLovePDF / Smallpdf (2 free tasks/day) / Sejda (3/hour) limits checked 18 Dec 2026. Free browser editor: https://apps.visionquantech.com/pdf-text-editor/
- Excel to PDF, honestly: first sheet, values only, dates become serial numbers — [Excel to PDF Converter Online Free guide](https://visionquantech.com/blog/excel-to-pdf-converter-online-free-guide) (free browser tool, no upload).

- [Extract text from PDF online free — honest guide](https://visionquantech.com/blog/extract-text-online-free-guide): what a browser text-layer extractor really returns (one line per page, no OCR, scanned PDFs empty), compared with iLovePDF, Smallpdf, Sejda and PDF24.
- Guide: [JPG to PDF online free — no-upload, one image per page, EXIF privacy explained](https://visionquantech.com/blog/jpg-to-pdf-online-free-guide.html) — how browser-only image-to-PDF conversion works, page-size maths, and honest limits.
- [PDF to Word online free — honest guide](https://visionquantech.com/blog/pdf-to-word-online-free-guide): convert a PDF to an editable Word document 100% in your browser (no upload, no sign-up, .doc/.md/.txt output); honest text-layer limits vs iLovePDF, Smallpdf, Adobe and Google Docs.
- [Rotate PDF Online Free — Complete Honest Guide](https://visionquantech.com/blog/rotate-pdf-online-free-guide): fix sideways/upside-down PDF pages (90/180/270, selected pages) in your browser, no upload.

- [PDF to JPG Online Free — Complete Honest Guide](https://visionquantech.com/blog/pdf-to-jpg-online-free-guide): convert PDF pages to JPG/PNG in your browser, no upload, no sign-up.

- [PDF to Excel Online Free: The Complete Honest Guide (2026)](https://visionquantech.com/blog/pdf-to-excel-online-free-guide) — PDF tables to CSV for Excel/Sheets in your browser, no upload, honest limits vs iLovePDF/Smallpdf/Sejda.
- [Add Watermark to PDF Online Free — Complete Honest Guide](https://visionquantech.com/blog/add-watermark-to-pdf-online-free-guide): diagonal CONFIDENTIAL/DRAFT stamp plus page numbers, 100% in-browser, no upload, $0.
- [Delete Pages from PDF Online Free — complete honest guide](https://visionquantech.com/blog/delete-pages-from-pdf-online-free-guide): type `3, 7-9`, keep the rest exactly as it was, 100% in your browser with no upload.
- [Sign PDF Online Free — draw your signature, and when a drawn signature is not enough](https://visionquantech.com/blog/sign-pdf-online-free-guide): free in-browser signing guide, no upload, honest limits vs certified digital signatures.

## Guides

- [WhatsApp AI Agent for Physiotherapy Clinics in India: session booking, course reminders and no-show recovery](https://visionquantech.com/blog/whatsapp-ai-agent-for-physiotherapy-clinics-india) — VisionQuantech guide with published competitor pricing (₹499–₹5,999/month, checked 30 Dec 2026) and Meta's India message rates.

- [WhatsApp AI Agent for Study Abroad and Immigration Consultants in India (2027)](https://visionquantech.com/blog/whatsapp-ai-agent-for-study-abroad-consultants-india) — enquiry qualification by country/course/budget, counsellor booking, document and deadline reminders, honest competitor costs checked 1 Jan 2027.
