# Career Research — living specification

**Stage:** Review 1 — Plan — Portfolio / local first implementation. Owner approved content, visual-first guide, project-cards-first layout and local build.

**Audience:** student learner first; junior software/IT hiring manager second. **Dream:** an evolving portfolio that connects career learning and verifiable project evidence. **Promise:** visitor understands the career comparison, finds calculator evidence and opens original source links. **Experiment:** classmate finds test evidence without coaching and retries after an evidence-based improvement.

## Stories and acceptance checks
| Story | Expected result | Status before checks |
|---|---|---|
| Understand direction | Hero states application delivery plus verification | Implemented |
| Compare paths | Labeled diagrams, sources, dates and caveats visible | Implemented |
| Verify skills | Calculator repository and Actions links present, actual test-file claims limited to available evidence | Implemented; direct test files pending |
| Explore related work | Magic Hand link present; later reciprocal link | Forward link implemented; live destination and return link pending |
| Navigate accessibly | 320px and desktop no page overflow, logical Tab navigation, focus visible, native disclosures operate | Awaiting local checks |

## Architecture and decisions
Static HTML/CSS, local inline SVG icons, native details/summary. No runtime dependencies, backend, database or JS needed. Diagrams separate ordinary calculator execution from verification. Shared Magic Hand visual system (charcoal/green surfaces, warm gold accents, Georgia headings, system body type, 53rem content width), readable labels and reflow for small screens. Source links remain ordinary anchors. See `docs/RESEARCH.md` for tradeoffs and dated sources.

## Changed / Checked / Next
- Changed: local page, styles, research record and specification built with AI assistance using owner-approved brief. AI implemented the site and selected specific icon and layout details; student review and understanding pending.
- Checked: calculator README and Actions listing rechecked; individual pytest files and Magic Hand destination unavailable to web tool. Employer research recorded from approved brief. Local checks below.
- Next: owner review; confirm Canvas exact submission requirements; approve remote creation and Pages setup; manually verify external destinations; get actual classmate feedback in a GitHub issue, change and retry; add reciprocal Magic Hand link with approval. Submit actual live and repo URLs with Changed / Checked / Next.

## Deferred
Additional case studies, AI backend, complex animations, private reflection and eligibility. No invented peer review, test coverage or qualifications.

## Submission tracker
- [ ] Canvas instructions confirmed: https://njit.instructure.com/courses/70712/assignments/769206
- [ ] Public repository created (proposed `https://github.com/timothyson39-wq/career-research`)
- [ ] Pages live (proposed `https://timothyson39-wq.github.io/career-research/`)
- [ ] Magic Hand return link checked
- [ ] Peer issue, change, retry recorded
- [ ] Canvas submission links and Changed / Checked / Next submitted

## Local verification — Dec 14, 2026 (ET)
- Passed static checks: unique HTML IDs, all internal anchors and local document paths exist, SVG references resolve.
- Chromium rendered the actual HTML and CSS (stylesheet inlined for the check); at 1440px, 768px and 320px no page-level horizontal overflow occurred. Skip link focused main; the first disclosure showed keyboard focus and opened with Enter and closed with Space; navigation to Research updated the hash. No page script errors.
- A local HTTP server was started, but Chromium navigation to localhost was blocked by the environment. The rendering checks therefore used HTML/CSS loaded directly into Chromium. End-to-end served page and external-link clicks remain pending. Full manual accessibility review and real classmate testing remain pending.

## Style revision — Dec 14, 2026 (ET)
- Changed: owner requested the same style as Magic Hand and supplied its CSS. Reused its base stylesheet and adapted Career Research diagrams and cards to the same colors, type, spacing, and borders. All research text and links retained.
- Checked: text and ordered link destinations match the previous ZIP exactly. Chromium direct HTML/CSS rendering at 1440, 768 and 320px: no page overflow; skip link focuses main; first disclosure opens with Enter and closes with Space. Preview screenshots regenerated. Live comparison with Magic Hand, deployed verification, external destinations and peer review remain pending.
- Next: owner review of the matched visual style; approve remote repository creation and publishing separately.
