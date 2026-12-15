# Changelog

All notable changes to hmbirmingham.me are documented here.
Format: **Phase · What · Why**.

---

## 2026-12-14

### Phase 7 · Depth-to-mesh results, December résumé

**What changed**
- The Hardware Matrix Accelerator page has a new section, "Where it goes next", with the
  depth-to-mesh experiment from `explore/mesh` in the systolic-array repo: the fixed-point
  error against its bound, the gap rule, and the noise study that moved the grid from
  80x60 to 160x120. It says plainly that this is simulated only.
- Tables inside project pages now use the same styling as the colony counter report.
- Replaced the November résumé PDF with the December one and pointed every link at it.
  The November PDF is removed from the site.

**Why**
The mesh results are the newest work on the array and the link between it and the 3D
sensing tablet. The December résumé adds the Cigna TECDP internship and drops the GPA
and phone number, so the copy people download should be that one.

---

## 2026-11-16

### Phase 6 · Four projects, résumé-matched wording, November résumé

**What changed**
- Projects now shows four cards: Hardware Matrix Accelerator, STM32 Bare-Metal Drivers,
  the colony counting instrument from the Ryberg Lab, and Scope Studio. Each card's
  one-line description is the same sentence as my résumé, and each links to the repo.
- Every project detail view was rebuilt from claims I traced to a file on that repo's
  `main`. Each one also says what is not measured or not built yet.
- The STM32 card had said the driver was logic-analyzer verified and that the UART had
  a known baud-rate bug. Neither is true on `main`: the bug is fixed, and there is no
  logic analyzer capture. Both statements are gone.
- The colony detail view says I presented this work at the UMBC Undergraduate Research
  Conference in September 2026.
- Skills now use the same four groups as my résumé: Embedded, Hardware Design,
  Perception and ML, and Software.
- Replaced the October résumé PDF with the November one and pointed every link at it.
- Removed the last HuskyBook leftover, an unused tag style.

**Why**
For NSBE Region I FRC. The site and the résumé now make the same claims in the same
words, and every claim traces to a file on `main` in the repo it describes.

---

## 2026-11-07 (continued)

### Phase 5 · Systems narrative + skills by stack layer (`feat(systems)`)

**What changed**
- Hero description rewritten to surface the systems-thinking frame: firmware shapes
  what optics can do, optics constrain what the algorithm recovers, evaluation closes
  the loop.
- Added a muted stack-layer row in the hero (Hardware · Firmware · Software · Verification)
  as a visual shorthand for the full-stack framing.
- Projects subtitle updated to "vertical slice" framing: hardware, firmware, software,
  and evaluation designed together.
- Skills section subtitle updated to "Organized by layer: nothing here operates in
  isolation."
- Skills groups renamed from domain buckets to stack layers: Hardware / Firmware /
  Application Software / Verification. Skills redistributed to match (RP1 PWM moved
  to Firmware, Flask + Linux moved to Application Software, blind eval harness + pytest
  moved to Verification, Matplotlib moved to Verification).

**Why**
Domain-bucket labels (Embedded Systems, Data & Analytics) look like a keyword-stuffed
resume. Stack layers communicate how the system works and show that every piece was
designed with the others in mind, which is the actual message.

---

## 2026-11-07

### Phase 4 · Accessibility pass (`fix(a11y)`)

**What changed**
- Added `aria-hidden="true"` to every decorative SVG in the page (nav icons,
  project card icons, all button/link icons, contact card icons).
- Added `rel="noopener"` to every `target="_blank"` anchor that was missing it.

**Why**
Screen readers announced decorative icon SVGs as unlabeled images, polluting
navigation for keyboard users. `noopener` prevents the opened tab from accessing
`window.opener` (security) and allows the browser to free resources sooner (perf).

---

### Phase 3 · Structured project modals + accuracy fix (`feat(p1)`)

**What changed**
- Replaced the single-block "Overview" modal with a four-part structure:
  **Problem / Approach / Results / Status + Next**.
- Added a stat-chip row to each project modal:
  - Colony Counter: pooled F1 · precision · count error
  - STM32: flash image size · HAL calls · target chip
- Fixed STM32 card description: removed the false claim that USART2 transmit
  is working. Correct state: GPIO (blinky) is logic-analyzer verified; USART2
  has a known baud-rate bug being debugged. Roadmap unchanged.
- Tightened hero description to one punchy line + support sentence + status
  line (UConn BME+CS · Class of 2029 · targeting embedded/firmware roles).

**Why**
Hiring managers discard modals that are dense text walls. The structured format
lets a reviewer scan in ~10 seconds: metrics say what it did, Problem says why,
Approach says how, Results say how well it worked, Next signals maturity.
The accuracy fix removes a claim that a recruiter could disprove by running the
repo.

---

### Phase 2 · P0: resume section, hero CTA, motion/JS fallbacks (`feat(p0)`)

**What changed**
- Added a full `#resume` section with an embedded PDF viewer, a Download PDF
  button, and an Open in new tab link. Section sits between Skills and Contact.
- Added a "Résumé" nav link in the sidebar (between Skills and Contact).
- Added a "Download Résumé" ghost CTA alongside the hero "View My Projects"
  button so a recruiter can reach the PDF from the first screen.
- Added `@media (prefers-reduced-motion: reduce)` rule: `.fade-up` elements are
  immediately visible with no animation for users who request it.
- Added `<noscript>` style block so `.fade-up` content is never invisible when
  JavaScript is blocked or fails.
- Added `aria-hidden="true"` to decorative SVGs touched in this pass.

**Why**
The resume PDF was in the repo but unreachable from the site. Any recruiter
doing a 20-second scan needs one click to get to the resume. The motion/JS
fallbacks prevent a situation where the entire page is blank (all content was
at `opacity: 0` with no non-JS fallback).

---

### Phase 1 · Repo hygiene (`chore`)

**What changed**
- Added `assets/resume/HynesB_Resume(10.26).pdf` to git tracking (it was
  untracked despite being a site deliverable).
- Added `assets/resume/Resume/` to `.gitignore` (docx source files, not for
  public repo).
- Added `.claude/` to `.gitignore` (tool config dir, not site content).

**Why**
Clean repo: only site-deliverable files tracked, no editor or tool config
directories, no binary source formats that don't belong in a public repo.

---

## Earlier

See git log for changes prior to 2026-11-07.
