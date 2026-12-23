# OSINT Due-Diligence SOP & Checklist

**Version:** 1.0  
**Purpose:** Repeatable internal workflow for open-source business intelligence and vendor due diligence. Maps directly to `osint_report_template.md`.  
**Save Location:** Copy into each new case folder (`YYYY-MM-001_SubjectName/`) before starting.

---

## Quick Metadata
* **Case ID:** `YYYY-MM-001`
* **Subject / Entity:** `[Legal Name / Primary Domain]`
* **Client:** `[Client Name]`
* **Date Started:** `[YYYY-MM-DD]`
* **Report Output:** `[osint_report_final.pdf]`

---

## Phase 1: Intake & Setup
- [ ] **1. Confirm scope, legal entity name, and primary domain with client**  
  Verify the request is strictly for open-source business/research use (no FCRA-regulated hiring, credit, or tenant screening).
- [ ] **2. Create dedicated case folder and duplicate report template**  
  Name folder `YYYY-MM-001_SubjectName`; copy `osint_report_template.md` and create a `/screenshots` subfolder.  
  *Tip:* Name captures by step number (e.g., `03_opencorporates.png`, `07_wayback.png`).

---

## Phase 2: Corporate Records *(Report Sec. 2)*
- [ ] **3. Check state business registry and OpenCorporates**  
  Record exact legal name, entity type, state, registration date, status/good standing, and registered agent address.
- [ ] **4. Identify listed officers, principals, or directors**  
  Log names and titles verbatim, save source URLs, and cross-check against the company's website/About page.
- [ ] **5. Verify physical address vs. virtual mailbox**  
  Check street view and run a quick search on the address to see if dozens of unrelated LLCs share it.

---

## Phase 3: Digital Footprint *(Report Sec. 3)*
- [ ] **6. Run WHOIS / RDAP lookup on primary domain**  
  Capture registrar, creation date, expiration date, nameservers, DNSSEC status, and whether registrant info is privacy-protected.
- [ ] **7. Review historical snapshots on the Wayback Machine**  
  Log the earliest archive date, prior business names, and any sudden pivots or ownership changes.
- [ ] **8. Check subdomains and TLS certificates via `crt.sh`**  
  Note active subdomains, portals, or exposed dev/staging environments (`https://crt.sh/?q=%25.target.com`).
- [ ] **9. Check hosting, ASN, and exposed services on Shodan**  
  Passive lookup only—record hosting provider, ASN, and any notable open ports or banners.
- [ ] **10. Run Google Dorks for public files and mentions**  
  Search `site:target.com filetype:pdf`; download 1–2 public docs and inspect metadata with `exiftool <file.pdf>`.
- [ ] **11. Catalog official social profiles and public reviews**  
  Log verified links plus a neutral summary of BBB, Trustpilot, and Google review patterns.

---

## Phase 4: Legal & Adverse Media *(Report Sec. 4)*
- [ ] **12. Search federal and civil court dockets**  
  Check CourtListener and JudyRecords by legal name, DBA, and principal names; log dates and case summaries.
- [ ] **13. Check regulatory actions and adverse media**  
  Search news archives and relevant agencies (e.g., FTC, SEC, state AG) for complaints, fines, or fraud terms.

---

## Phase 5: Synthesis & Delivery *(Report Sec. 1, 5 & 6)*
- [ ] **14. Tag every finding as Verified or Unverified**  
  Make sure every table row has a working source URL and no assumptions are stated as facts.
- [ ] **15. Write Executive Summary and Risk Flags last**  
  Set overall risk posture (`Low` / `Moderate` / `Elevated` / `Inconclusive`), list green flags, items needing attention, and explicit information gaps.
- [ ] **16. Export PDF and scrub metadata before sending**  
  Keep layout to 2–3 pages, run the cleanup command below, and verify the methodology disclaimer is intact:
  ```bash
  exiftool -all= report.pdf
