# Hi, I'm Pavan 👋

Strategy and operations in the Chairman's Office at Syrma SGS, a listed Indian
electronics manufacturer. I work across M&A, strategic initiatives and enterprise
AI — and on the AI side I build rather than brief: I write the code, design the
prompts, and see things through to deployment.

IIT Madras (B.Tech) · IIM Lucknow (MBA) · ex-Data Scientist, Citibank

Most of what I've built recently lives in private company repositories, so this
profile shows a subset. Happy to walk through any of it.

[LinkedIn](https://www.linkedin.com/in/pavan-krishna-sunkara-73005ab2/) · spavankris@gmail.com

---

## 🔭 What I'm working on

**A B2B trade document automation platform** *(private repository)*

A trading business receives a supplier invoice and a customer purchase order for
every deal, then re-keys both into accounting software by hand. This system reads
those PDFs, reconciles them against each other, and posts the resulting purchase
and sale vouchers directly into the ERP — with a human confirming each step rather
than trusting the machine blindly.

It is in UAT with real documents and real money.

### What makes it interesting

**Extraction is the easy part.** A language model reads a PDF well enough. The hard
problem is knowing when it is wrong — and doing something useful about it. Most of
the engineering sits in two validation gates:

- **Gate 1 — self-consistency.** ~75 rules check every extracted document against
  itself: do the line items sum to the subtotal, does the tax match the stated rate,
  is the total consistent with its parts. Each field's verdict is decided by
  *majority vote across the rules that touch it*, not by priority, so one noisy rule
  can't condemn a good field.
- **Gate 2 — cross-document reconciliation.** The invoice and the purchase order
  rarely line up one-to-one: one invoice line may cover four order lines, or four
  invoice lines may cover one. A four-phase matcher resolves those groupings by
  financial value, quantity, text similarity, and finally combinatorial search.

**Matching real-world product names is its own discipline.** Suppliers write
`KSN MF JAM 700GMS RJP`; the ERP holds `Kissan Mixed Fruit Jam 700g`. A five-tier
matcher works down from learned mappings through tax-code buckets to fuzzy scoring,
and deliberately refuses to decide when two candidates are close — a wrong match
posts the wrong goods to a real ledger, so *"ask a human"* is a feature.

**Every design decision is measured, not assumed.** Changing the similarity scorer
from *best-of-three* to *average-of-three* doubled the automatic match rate — not
because scores improved, but because the old method piled dozens of candidates at a
perfect 100 and tripped the ambiguity check. That's only findable by measuring
against real data.

### Things I learned the hard way

- **An ERP that accepts your data and reports success may have silently discarded
  half of it.** Two mis-named fields meant tax rates were dropped without a single
  error. Now everything written is read back and verified.
- **A failed write must not commit the work it was reporting on.** An error handler
  that saved a half-built record left records that couldn't be re-run.
- **Documents with zero line items pass every check that exists** — because every
  check passes vacuously on an empty list. Caught at the point of extraction now.

**Stack:** Python · Streamlit · PostgreSQL · SQLAlchemy · Alembic · Pydantic ·
RapidFuzz · PyMuPDF · XML/HTTP ERP integration · 219 tests

---

## 🧰 What I work with

**Languages** Python · Java · SQL
**Data** PostgreSQL · SQLAlchemy · Alembic
**Interfaces** Streamlit · REST · XML over HTTP
**Practice** Schema migrations, test coverage for regressions, measuring before optimising

---

## 📫 Get in touch

Most of my recent work is in private repositories. Happy to talk through the
architecture and the decisions behind it.
