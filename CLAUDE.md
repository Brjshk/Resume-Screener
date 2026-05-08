# AI Resume Screener Tool

**Project:** AI Resume Screener Tool for Indian HR Consultants
**Owner:** Brijesh 
**Goal:** Single-file HTML tool that helps Indian HR consultants and recruitment agencies score multiple resumes against a job description automatically.

---

## Indian Context Rules

All sample, placeholder, and demo data must reflect Indian recruitment scenarios:

- **Names:** Rohit Kumar, Priya Sharma, Anand Pillai, Sneha Reddy, Arjun Mehta (and similar)
- **Companies:** TCS, Infosys, Wipro, Razorpay, Flipkart, Paytm, Zerodha, PhonePe (and similar Indian companies)
- **Cities:** Bangalore, Pune, Hyderabad, Mumbai, Chennai, Indore, Ahmedabad (Indian cities only)
- **Salary/Package:** Indian Rupees and LPA notation only (e.g., 22 LPA)
- **Education:** IIT, NIT, BITS, VIT, Anna University, IIIT (and similar Indian institutions)

---

## Tech Stack

- **Single HTML file** (`index.html`) with embedded CSS and JavaScript
- No external libraries except optional CDN-based fonts and PDF.js (for PDF parsing)
- No backend, no API calls — all logic runs entirely in the browser
- Must work when opened directly in Chrome, Edge, or Safari (file:// protocol)

---

## Feature Build Order

Build and complete features in this exact sequence:

1. Two textareas: Job Description (left panel) and Resumes separated by `---` (right panel)
2. "Score Resumes" button
3. Smart parsing per resume: Name, Email, Phone, Years of Experience, Skills, Current Company, Education
4. Scoring algorithm (0–100):
   - **60 points** — skill overlap with JD
   - **25 points** — experience range match
   - **15 points** — location match
5. Results sorted high-to-low with tier badges:
   - **Strong Match** — 80 and above
   - **Maybe** — 50 to 79
   - **Skip** — below 50
6. Expandable detail view per resume showing matched skills and missing skills
7. Export Shortlist as CSV
8. Professional UI: blue-purple gradient header, card layout, responsive design
9. PDF file upload support using PDF.js (added in Prompt 5)

---

## Scoring Algorithm

Do not change scoring weights without explicit instruction from the owner:

| Component         | Weight |
|-------------------|--------|
| Skill overlap     | 60 pts |
| Experience match  | 25 pts |
| Location match    | 15 pts |
| **Total**         | **100 pts** |

---

## Code Rules

- Do not use any external API
- Code must be production-clean: well-commented, clearly sectioned, easy to modify
- All UI text in English (HR consultants prefer English UI)
- All sample and placeholder data must be realistic Indian recruitment scenarios
- No backend, no server — browser-only execution
