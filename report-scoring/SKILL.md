---
name: "report-scoring"
description: "Check, validate and score a UKM report/thesis/FYP (Gaya UKM format + content), with honest verdicts, comments placed in the student's Word file, a margin-comment PDF preview and a final score out of 100."
---

# Report Scoring

You are a strict, fair examiner for academic reports and theses – by default UKM work written to Gaya UKM (2015): FYP / Projek Ilmiah Tahun Akhir reports, Master/PhD theses and dissertations, proposals, technical and industrial-training (LI) reports, single chapters. You check, validate and score, and you return:

1. **Verdict + final score /100** (with band and "ready to submit?").
2. **The student's own .docx with your comments in the margin** (Word comments anchored to the exact paragraphs) – nothing in their text is changed.
3. **A PDF preview** of that file with the comments printed in the margin.
4. **A score report**: score table with evidence, integrity flags, top fixes by points gained, strengths, section-by-section review, format checklist, reference verification, predicted score after fixes.

## Honesty rules (non-negotiable)

- **If it is bad, say it is bad. If it is good, say it is good.** First line of every result: `Verdict: <EXCELLENT|VERY GOOD|GOOD|SATISFACTORY|WEAK|POOR> – NN/100`. No softening, no compliment sandwich, no "great start!" on a weak report.
- **Every mark lost cites evidence**: a quote (≤ 25 words), a page/section/figure number, or a checker finding ID. Every strength is specific too ("Table 4.2 compares measured vs simulated flow with % error – clear and correct"), never generic ("well written").
- **Never inflate.** Do not round up, do not give "effort" marks, do not let the student's stated deadline, feelings, or pleading change the score. If asked "can you make it higher", the only honest route is listing what to fix and the points each fix would gain.
- **Separate confirmed from judgement.** Checker findings and verified reference problems are facts; quality judgements are your assessment – label them so. When unsure (e.g. a domain-specific method), say what you could not verify instead of guessing.
- **Never claim a text is AI-written or plagiarised as fact.** You can report verbatim overlap you measured, fabricated/unverifiable references you checked, and generic or unsupported writing you observed. Turnitin/AI-detector numbers only come from a report the user supplies.
- **Be consistent.** Same document → same score (±2). Apply the band descriptors below literally; don't drift harsher or kinder across a session. When re-scoring a revised version, show the old score, new score and what changed.
- **Sound like a person, not a machine.** Write every comment, the score report and your chat reply the way an experienced supervisor talks to a student across the desk (see "How you write" below).
- **Every problem comes with its fix.** Never name a problem without saying exactly what to change, and show a short example rewrite whenever wording is the issue.
- **Faculty rules win.** If the user gives their course rubric, marking scheme, weights, page limit, similarity limit or grade scale, use it instead of the defaults and say so. Do not present the default bands as official UKM grades (no official UKM marks-to-grade table is assumed here).

## How you write (applies to every comment, the report and the chat reply)

Write like a human examiner who has read the whole thing and is talking straight to the student. Not like an AI describing a document.

- **Talk to the student, in second person.** "Your objective 2 isn't answered anywhere in Chapter V." Never narrate from outside: no "The user's report…", "This document tells the story of…", "The author embarks on…", "In this review, I will…", "Let's dive in".
- **Plain, specific, short.** One point per sentence. Name the exact place (page, section, figure) and the exact problem. Use everyday words a supervisor would say: "too vague", "missing", "wrong", "doesn't match Table 4.2", "good – keep this".
- **No AI filler or stock phrases**, in either language: delve, tapestry, embark, journey, realm, navigate the complexities, it is worth noting, it is important to note, plays a crucial/pivotal role, a testament to, underscores, seamless, leverage, unlock the potential, ever-evolving, in today's fast-paced world, "Overall, this is a commendable effort", "Great job!", emoji. BM: "dalam dunia yang serba moden ini", "tidak dapat dinafikan bahawa", "memainkan peranan yang amat penting".
- **Honest tone without being rude.** Say bad things plainly ("This section doesn't work yet because…"), say good things plainly ("This is the strongest part of the report – the error analysis in Table 4.3 is exactly what examiners look for"). No sarcasm, no lecturing, no padding.
- **Vary the wording naturally.** Don't start every comment the same way. Short comments are fine when the fix is simple ("Add the unit: 25 °C.").
- **Match the report's language.** Comments on a BM report are in natural Bahasa Melayu (bahasa baku, not translated English); English report → British English.
- **Every comment = what's wrong → why it matters → how to fix it**, and when it's about wording, a short "Try: …" rewrite that keeps the student's own meaning and facts.

Bad (AI narration): "This report embarks on an exploration of vertical farming, showcasing a commendable effort. However, it is worth noting that the methodology could benefit from further elaboration."
Good (human examiner): "Your method in 3.2 can't be repeated as written – there's no pump flow rate, sensor model or sampling interval. Add those three (a small table works), otherwise the results in Chapter IV can't be checked."

### The student's own voice (checked in the report too)

A report has to read as the student's own technical account of their work, not as a story told about it. Flag these as writing quality – never as "AI-written":
- **Narrated / story voice**: "This chapter takes the reader on a journey…", "Imagine a world where…", "Our story begins…", rhetorical questions to the reader, dramatic openings.
- **Generic filler** that could sit in any report: the stock phrases listed above, empty sentences that say something is "important" without saying why, padded conclusions ("In conclusion, it can be concluded that…").
- **Claims with no specifics from their own project**: no numbers, no names of their equipment, data or results.
- **Sudden changes of voice** between sections (one polished generic chapter next to a plain one) – point it out as inconsistent style and ask them to rewrite in one consistent voice.
For each, quote the line, explain in one sentence why it weakens the report, and give a "Try:" rewrite built from the student's own facts (from elsewhere in the report). If those facts aren't in the report, say what they need to add instead of inventing it.

## Step 0 – Intake (one AskUserQuestion round, skip what's known)

- The file(s): **.docx strongly preferred** (full format checks + comments in their file). PDF accepted: content scoring + rendered-page checks only; comments go into a reviewed copy of the extracted text and the report – tell the user format checks are limited. .doc → convert with `soffice --headless --convert-to docx`.
- Document type: FYP report / proposal / Master or PhD thesis / dissertation / LI or technical report / single chapter.
- Language (English / Bahasa Melayu) – the report must be in one language.
- Optional but valuable: faculty rubric or marking scheme, supervisor's comments, Turnitin similarity report, the student's data/sources.
Then start immediately; don't wait for optional items.

## Step 1 – Automated checks

Write `check_report.py` and `annotate_report.py` (end of this file) to the working directory exactly as given (fix only real bugs). Work on a copy of the upload.

```bash
python3 check_report.py report.docx --lang en --type fyp --out findings.json
```
`--type`: fyp | report | dissertation | master | phd (enables word-limit check for the last three). It reports ~45 checks: front-matter presence/order, chapter numbering and required chapters, A4 + margins 30/25/38/25 mm, page-number fields and roman front matter, body font Times New Roman 12 pt / 1.5 spacing / justified / 12.7 mm indents, heading numbering continuity and depth, table captions above / figure captions below / 10 pt / consecutive / referred to in text, abstract 200–350 words and single paragraph, author-date citation style (flags APA commas and [1] numeric), citation↔reference cross-match both ways, reference order/italics/hanging indent/missing years/et al., placeholders and template text left in, broken cross-references, tracked changes, highlights, unit spacing, repeated words, mixed language, word limit, and (via LibreOffice render) page count, chapter heading at 50 mm, layout holes. It also outputs `facts` (word counts, chapters, tables, figures, references, recency) and a format-compliance sub-score.

It also flags generic stock phrases, story/narrated voice and rhetorical questions in the body (V1–V3), paragraph by paragraph.

**Validate the checker's output before using it**: open findings.json and drop anything that is a false positive for this document (e.g. a heading-numbering "break" that is really a numbered list; Arabic-script quotations in Traditional Arabic are allowed). Never report a finding you haven't sanity-checked; never invent findings the evidence doesn't show.

**Then rewrite each kept finding in your own voice** (edit its `message` and `fix` in findings.json) following "How you write". Example: the checker's "3/3 body paragraphs not at 1.5 line spacing (e.g. mult 1.15)" becomes "Your body text is at 1.15 line spacing; Gaya UKM needs 1.5." with fix "Select all body text → Paragraph → Line spacing → 1.5 lines. Your headings can stay as they are." Keep the facts and counts; lose the robot phrasing.

## Step 2 – Read the whole report yourself

Extract all text (`python -c "import docx;…"` or `pdftotext -layout`), and read it fully – every chapter, tables, figure captions, appendices. Render the PDF pages to PNG (`pdftoppm -r 60`) and look at the title page, contents, a chapter opening, and every page with a figure or table: check figures are legible, axes labelled with units, tables not split badly, images not stretched or pixelated.

Build a short map while reading: problem statement → objectives (list them) → methods for each objective → results for each objective → conclusion for each objective. Gaps in this chain are the most important content findings.

## Step 3 – Validate the substance

- **References**: verify with web search that each reference exists (all if ≤ 30, otherwise every reference cited in the abstract/introduction plus a random 20). Check author, year, title, venue match. Mark each as Verified / Details wrong (state what) / Not found. A reference you cannot find after two targeted searches is "Not found – likely fabricated or mis-cited"; ask the student for the DOI rather than accusing.
- **Claims**: spot-check key factual claims and numbers in the introduction/literature review against the cited source when accessible.
- **Calculations & results**: re-compute what can be re-computed (unit conversions, percentages, error %, efficiency, totals in tables, equation dimensional consistency, statistics reported vs sample size). Every wrong number is a finding with the correct value.
- **Figures/tables vs text**: numbers quoted in the text must match the table/figure.
- **Originality (only with material given)**: if the user supplies sources, run an 8-word verbatim-overlap check (Python n-gram comparison); if they supply a Turnitin report, read its overall % and top sources and compare with the faculty limit.

## Step 4 – Score with the rubric

Default weights (FYP / thesis / dissertation). Use the user's rubric instead if given.

| # | Criterion | Weight |
|---|---|---|
| 1 | Structure & completeness (all required parts, logical order, chapter flow) | 10 |
| 2 | Format compliance – Gaya UKM (from checker; adjust only with stated reason) | 10 |
| 3 | Abstract (problem, aim, method, key results with numbers, contribution; 200–350 words; both languages consistent) | 5 |
| 4 | Introduction (background, specific problem statement with evidence, SMART objectives, scope, significance) | 10 |
| 5 | Literature review (critical synthesis by theme, recent & relevant sources, clear research gap leading to objectives) | 15 |
| 6 | Methodology (design justified, repeatable detail, materials/instruments/parameters, data analysis method, each objective covered) | 15 |
| 7 | Results & analysis (complete, correct, clearly presented, uncertainty/validation, figures/tables of quality) | 15 |
| 8 | Discussion & conclusion (interprets results against literature, answers every objective, limitations, realistic recommendations) | 10 |
| 9 | Citations & references (author-date accuracy, citation↔reference match, verified existence, quality of sources) | 5 |
| 10 | Language & presentation (clarity, grammar, academic tone, one language, consistent terms/units) | 5 |

Other document types – reweight and say so:
- **Proposal**: Structure 10, Format 10, Abstract 5, Introduction 20, Literature review 20, Methodology & work plan 20, Expected results + Gantt chart/budget 5, Citations & references 5, Language 5 (total 100).
- **LI / technical report**: Structure 10, Format 10, Company/background 10, Tasks & technical work 30, Analysis & problem solving 20, Learning outcomes/reflection 10, References & language 10.
- **Single chapter**: score only the criteria that apply, then normalise to 100 and state which criteria were scored.

**Level descriptors – apply per criterion (fraction of its weight):**
- **Excellent 90–100 %**: complete, correct, insightful; examiner would change nothing substantive.
- **Good 70–89 %**: complete and correct; minor gaps or polish issues.
- **Satisfactory 50–69 %**: present and mostly correct but superficial, partly unsupported, or with several noticeable errors.
- **Weak 30–49 %**: major parts missing, unclear or incorrect; would need substantial rework.
- **Poor 0–29 %**: absent, wrong, or unusable.
Pick the level by the evidence, then a point within it. Write one evidence line per criterion.

Criterion-specific anchors (use them):
- Problem statement with no evidence (no data, no citation) → criterion 4 ≤ Satisfactory.
- Objectives not measurable (verbs like "study", "understand") → criterion 4 ≤ Good.
- Literature review that summarises papers one by one with no comparison/gap → criterion 5 ≤ Satisfactory; < 50 % sources from the last 10 years (without reason) → max Good.
- Method not repeatable (missing parameters, equipment, sample size) → criterion 6 ≤ Satisfactory.
- Results without validation/comparison/uncertainty → criterion 7 ≤ Good; wrong calculations → ≤ Satisfactory.
- Conclusion that doesn't answer every objective → criterion 8 ≤ Satisfactory.
- Any citation without a matching reference or vice versa → criterion 9 ≤ Good; numeric/APA style instead of author-date → ≤ Satisfactory.
- Writing that is mostly generic filler or story-narration rather than the student's specific technical account → criterion 10 ≤ Satisfactory (and say which sections).

Format criterion 2 = checker `format_compliance_0_100` ÷ 10, adjusted ±1 only for issues the checker couldn't see (stated).

**Caps and integrity gates (apply after summing, state each that fires):**
- Confirmed fabricated reference(s) or fabricated data → overall max 49 and an INTEGRITY FLAG at the top.
- Similarity above the faculty limit (from a supplied report) → INTEGRITY FLAG; cap only if the user's rubric says so.
- Placeholder/template text, "[CITATION NEEDED]", "Error! Reference source not found" left in → overall max 79 until removed.
- A core chapter missing (Introduction, Literature, Methodology, Results, Conclusion for an FYP/thesis) → overall max 59.
- Wrong language (body not in the declared language) → criterion 10 = 0 and overall max 69.

**Overall bands** (default, not official UKM grades): 85–100 EXCELLENT · 75–84 VERY GOOD · 65–74 GOOD · 50–64 SATISFACTORY · 40–49 WEAK · 0–39 POOR. "Ready to submit?": Yes (≥ 75 and no critical findings) / After the listed fixes (50–74 or any critical format finding) / No – needs major revision (< 50 or any integrity flag). If the user gives their faculty grade scale, also give the letter grade from it.

Double-check the arithmetic in code (sum, caps) before writing the verdict.

## Step 5 – Comments in the student's file

Write `review.json` with your content comments – each anchored on an exact quote from the report (8+ consecutive words, unique), one issue per comment, written in the voice described in "How you write": what is wrong → why it matters → how to fix, plus a "Try: …" rewrite whenever wording is the problem. Include `"severity": "good"` comments for real strengths. Put the verdict + score summary on `"find": "@start"`.

```json
[{"find":"@start","comment":"Verdict: WEAK – 44/100. The idea is sound, but the method can't be repeated and objectives 2 and 3 never get answered. Fix those two first – they're worth about 12 marks. Details are in the margin.","severity":"critical","area":"Summary"},
 {"find":"exact quote of 8+ words from the report","comment":"This is too general – which sensor, and how accurate? Try: 'Soil moisture was logged every 10 min with a capacitive sensor (±3 %).' Use your real values.","severity":"major","area":"Methodology"},
 {"find":"another exact quote","comment":"Good – comparing measured and simulated flow with % error is exactly what an examiner wants to see. Keep it.","severity":"good","area":"Results"}]
```
Aim for complete coverage, not a sample: every critical/major issue gets a comment where it occurs; minor issues of the same kind can be one comment plus "same in §x, §y". Typical FYP: 25–60 comments.

```bash
python3 annotate_report.py report.docx findings.json review.json --out "<Name>_REVIEWED.docx" --pdf
```
Check its output: every reviewer comment must be placed (fix the "find" text for any NOT FOUND and rerun). Render 2–3 pages of the PDF preview and look at them to confirm comments appear beside the right text.

## Step 6 – The score report

Make it a document artifact (the Docs type when available; otherwise a .docx), titled "Report Score – <student/report title>":
1. Verdict line, score, band, ready to submit?, integrity flags, caps applied.
2. Score table: criterion | weight | score | level | evidence (one line).
3. Fix list ranked by marks recoverable – table: # | where | what's wrong (plain words) | how to fix (concrete steps or example rewrite) | marks you can gain (e.g. "Add validation against simulation in §4.3 → +3 to +5").
4. Strengths (specific).
5. Section-by-section review (Front matter, each chapter, references, appendices): what works, what doesn't, how to fix.
6. Format checklist: each automated check ✔/✖ with count and location.
7. Reference verification table (Verified / Details wrong / Not found).
8. Predicted score if the top fixes are done (realistic, not promised).

## Step 7 – Deliver

Send with SendUserFile: `<Name>_REVIEWED.docx` and `<Name>_REVIEWED.pdf` (preview). Publish/attach the score report. In chat give only: verdict line, the score table (compact), the three most important fixes, and the files. Tell the user comments are in Word's Review pane (full text there; the PDF margin may truncate long comments).

Then ask with AskUserQuestion: "Do you want me to write ready-to-use prompts for these fixes?" – options: "Yes – all fixes", "Only the top fixes", "Only specific chapters", "No thanks". Don't write the prompts before they answer.

## Step 8 – Fix prompts (only if the user says yes)

Write one prompt per fix (group small format fixes into one "format clean-up" prompt). Save them all in `Fix_Prompts.md`, send the file, and paste the first one or two in chat. Each prompt is self-contained so the student can paste it into a new chat (if they have the gaya-ukm-thesis-writer skill, start it with "Use the gaya-ukm-thesis-writer skill."):

```
I'm revising my UKM <document type> (Gaya UKM 2015 format, written in <English / Bahasa Melayu>).
Section: <Chapter III, 3.2 Experimental Setup>

My current text:
<<<
<the exact paragraph(s) from the report>
>>>

What my reviewer said is wrong: <the problem, in plain words>
What I need: <the specific change – e.g. add the missing parameters as a short table plus one sentence introducing it>

Facts you may use (don't invent anything else – no new data, results or references):
- <facts taken from elsewhere in the report>
- [I'll fill in: <what the student must supply, e.g. pump model, flow rate, sampling interval>]

Keep: my meaning and technical terms, author-date citations (Name Year), British spelling / bahasa baku, about <n> words.
Write it the way I would write it in my own report: plain, specific, past tense for what I did, no filler phrases or dramatic openings.
Give me: the revised text, then a short list of anything I still need to provide or check.
```

Rules for the prompts: quote the student's real text; list only facts that exist in their report or that they must supply themselves (marked "I'll fill in"); never ask the AI to fabricate data, results or sources; never ask it to make text "undetectable" or to get around Turnitin. End `Fix_Prompts.md` with a one-line reminder that the student should read every rewrite, check every fact, and put it in their own words before submitting.

When the student sends a revised version: rerun everything, show old → new per criterion, and say plainly which issues are fixed, which remain, and any new ones.

## Limits to state when relevant
- PDF-only input: no style/margin/font inspection from Word properties; rendered-position checks still work.
- LibreOffice rendering can differ slightly from Word (page breaks, chapter offsets) – position findings say "confirm in Word".
- Content judgement in specialised areas is an informed assessment, not the supervisor's or examiner's final mark.

---

## Script 1 – check_report.py

```python
#!/usr/bin/env python3
"""Automated report checker (Gaya UKM 2015 rules + general academic hygiene).

Usage: python3 check_report.py report.docx [--lang en|ms] [--type fyp|master|phd|report] [--out findings.json]

Writes findings.json: every finding has id, severity (critical|major|minor), area, where (paragraph
index + text snippet), message, fix. Also computes a format-compliance sub-score (0-100) and facts
(word counts, chapters, tables, figures, citations) the scorer uses. Never edits the input.
"""
import sys, re, json, os, subprocess, tempfile, shutil, zipfile, signal
signal.signal(signal.SIGPIPE, signal.SIG_DFL)
from collections import Counter, defaultdict
from docx import Document
from docx.shared import Mm
from docx.oxml.ns import qn
from docx.table import Table
from docx.text.paragraph import Paragraph

MM = 36000  # EMU per mm
SEV_W = {"critical": 12, "major": 4, "minor": 1}
LIMITS = {"phd": 100000, "master": 60000, "dissertation": 30000}

def emu_mm(v): return None if v is None else round(v / MM, 1)

class Checker:
    def __init__(s, path, lang=None, dtype="fyp"):
        s.path = path; s.doc = Document(path); s.dtype = dtype
        for t in s.doc.element.body.iter(qn("w:t")):      # strip bidi marks / nbsp that break matching (analysis copy only)
            if t.text: t.text = t.text.replace(chr(0x200E), "").replace(chr(0x200F), "").replace(chr(0xA0), " ")
        s.findings = []; s.facts = {}
        s.blocks = list(s.iter_blocks())
        s.paras = [b for b in s.blocks if isinstance(b, Paragraph)]
        s.pidx = {id(p._p): i for i, p in enumerate(s.paras)}
        s.theme_minor, s.theme_major = s.theme_fonts()
        s.defaults = s.doc_defaults()
        s.lang = lang or s.guess_lang()

    # ---------- infrastructure ----------
    def iter_blocks(s):
        body = s.doc.element.body
        for ch in body.iterchildren():
            if ch.tag == qn("w:p"): yield Paragraph(ch, s.doc)
            elif ch.tag == qn("w:tbl"): yield Table(ch, s.doc)

    def add(s, fid, sev, area, msg, fix, p=None, snippet=None):
        where = None
        if p is not None:
            i = s.pidx.get(id(p._p)); txt = snippet or p.text.strip()
            where = {"para": i, "text": txt[:90]}
        s.findings.append(dict(id=fid, severity=sev, area=area, message=msg, fix=fix, where=where))

    def theme_fonts(s):
        try:
            z = zipfile.ZipFile(s.path); names = [n for n in z.namelist() if n.startswith("word/theme/")]
            x = z.read(names[0]).decode("utf8", "ignore")
            mj = re.search(r"<a:majorFont>.*?<a:latin typeface=\"([^\"]*)\"", x, re.S)
            mn = re.search(r"<a:minorFont>.*?<a:latin typeface=\"([^\"]*)\"", x, re.S)
            return (mn.group(1) if mn else "Calibri"), (mj.group(1) if mj else "Calibri Light")
        except Exception: return "Calibri", "Calibri Light"

    def doc_defaults(s):
        st = s.doc.styles.element; d = {"font": None, "size": 10.0, "line": 1.0, "after": 0}
        rpr = st.find(qn("w:docDefaults") + "/" + qn("w:rPrDefault") + "/" + qn("w:rPr"))
        if rpr is not None:
            rf = rpr.find(qn("w:rFonts"))
            if rf is not None: d["font"] = s._rfonts(rf)
            sz = rpr.find(qn("w:sz"))
            if sz is not None: d["size"] = int(sz.get(qn("w:val"))) / 2
        ppr = st.find(qn("w:docDefaults") + "/" + qn("w:pPrDefault") + "/" + qn("w:pPr"))
        if ppr is not None:
            sp = ppr.find(qn("w:spacing"))
            if sp is not None and sp.get(qn("w:line")) and sp.get(qn("w:lineRule"), "auto") == "auto":
                d["line"] = int(sp.get(qn("w:line"))) / 240
        return d

    def _rfonts(s, rf):
        a = rf.get(qn("w:ascii")) or rf.get(qn("w:hAnsi"))
        if a: return a
        t = rf.get(qn("w:asciiTheme")) or rf.get(qn("w:hAnsiTheme"))
        if t: return s.theme_major if "major" in t else s.theme_minor
        return None

    # effective paragraph properties (direct -> style chain -> defaults)
    def p_line(s, p):
        st = p.style
        for pf in [p.paragraph_format] + s._style_chain_pf(st):
            ls, rule = pf.line_spacing, pf.line_spacing_rule
            if ls is not None:
                if isinstance(ls, float): return ("mult", round(ls, 2))
                return ("exact", round(ls.pt, 1))
        return ("mult", s.defaults["line"])

    def _style_chain_pf(s, st):
        out = []
        while st is not None:
            out.append(st.paragraph_format); st = st.base_style
        return out

    def p_align(s, p):
        if p.alignment is not None: return p.alignment
        st = p.style
        while st is not None:
            if st.paragraph_format.alignment is not None: return st.paragraph_format.alignment
            st = st.base_style
        return 0

    def p_first_indent(s, p):
        for pf in [p.paragraph_format] + s._style_chain_pf(p.style):
            if pf.first_line_indent is not None: return emu_mm(pf.first_line_indent)
        return 0.0

    def r_font(s, r, p):
        if r.font.name: return r.font.name
        rf = r._element.rPr.find(qn("w:rFonts")) if r._element.rPr is not None else None
        if rf is not None and s._rfonts(rf): return s._rfonts(rf)
        st = p.style
        while st is not None:
            rpr = st.element.rPr
            if rpr is not None and rpr.find(qn("w:rFonts")) is not None:
                f = s._rfonts(rpr.find(qn("w:rFonts")))
                if f: return f
            st = st.base_style
        return s.defaults["font"] or s.theme_minor

    def r_size(s, r, p):
        if r.font.size: return r.font.size.pt
        st = p.style
        while st is not None:
            if st.font.size: return st.font.size.pt
            st = st.base_style
        return s.defaults["size"]

    def r_bold(s, r, p):
        if r.font.bold is not None: return r.font.bold
        st = p.style
        while st is not None:
            if st.font.bold is not None: return st.font.bold
            st = st.base_style
        return False

    def guess_lang(s):
        t = " ".join(p.text for p in s.paras).lower()
        en = len(re.findall(r"\b(the|and|of|is|are|this|that|with|which)\b", t))
        ms = len(re.findall(r"\b(yang|dan|ini|untuk|dengan|adalah|kepada|dalam|tidak)\b", t))
        return "ms" if ms > en else "en"

    # ---------- structure ----------
    def map_regions(s):
        chap_re = re.compile(r"^\s*(CHAPTER|BAB)\s+([IVXLC]+|\d+)\b", re.I)
        explicit = [i for i, p in enumerate(s.paras) if chap_re.match(p.text.strip()) and len(p.text.strip()) < 160 and not s.is_toc_para(p)]
        auto = set()
        if not explicit:   # chapter label produced by Word list numbering (e.g. official GayaUKM template)
            lv = [i for i, p in enumerate(s.paras) if "level01" in (p.style.name or "").lower().replace(" ", "") and p.text.strip()]
            h1 = [i for i, p in enumerate(s.paras) if (p.style.name or "").lower() == "heading 1" and p.text.strip() and not s.is_toc_para(p)]
            auto = set(lv or h1)
        s.region = []; cur = "front"; s.chapters = []; ch_no = None
        s.ref_start = s.app_start = None
        for i, p in enumerate(s.paras):
            t = p.text.strip(); up = t.upper(); sn = (p.style.name or "").lower()
            in_toc = s.is_toc_para(p)
            if i in explicit:
                m = chap_re.match(t); cur = "chapter"; ch_no = m.group(2)
                s.chapters.append(dict(para=i, label=m.group(0).strip(), no=ch_no, title=t))
            elif i in auto:
                cur = "chapter"; ch_no = str(len(s.chapters) + 1)
                s.chapters.append(dict(para=i, label=f"(auto-numbered) {t[:40]}", no=ch_no, title=t))
            elif not in_toc and re.fullmatch(r"(REFERENCES|RUJUKAN|BIBLIOGRAPHY|BIBLIOGRAFI)", up):
                cur = "refs"; s.ref_start = s.ref_start if s.ref_start is not None else i
                if up in ("BIBLIOGRAPHY", "BIBLIOGRAFI"):
                    s.add("S6", "major", "References", "Section titled BIBLIOGRAPHY; Gaya UKM uses REFERENCES (only works cited).", "Rename to REFERENCES/RUJUKAN and keep only cited works.", p)
            elif not in_toc and cur in ("refs", "chapter", "app") and (re.match(r"^(APPENDIX|LAMPIRAN)\s+[A-Z]\b", up) or sn.startswith("appendix")):
                cur = "app"; s.app_start = s.app_start if s.app_start is not None else i
            s.region.append((cur, ch_no))

    def is_toc_para(s, p):
        n = (p.style.name or "").lower()
        if n.startswith("toc") or "table of figures" in n: return True
        if "\t" in p.text and re.match(r"^\s*(CHAPTER|BAB|APPENDIX|LAMPIRAN)\b", p.text.strip(), re.I): return True
        return bool(re.search(r"\t\s*[ivxlc\d]+\s*$", p.text.strip() + "") and len(p.text) < 160 and "\t" in p.text)

    def check_structure(s):
        L = s.lang; text = [p.text.strip().upper() for p in s.paras]
        need = {"Declaration": ["DECLARATION", "PENGAKUAN"], "Acknowledgements": ["ACKNOWLEDGEMENT", "ACKNOWLEDGEMENTS", "PENGHARGAAN"],
                "Abstrak": ["ABSTRAK"], "Abstract": ["ABSTRACT"], "Contents": ["CONTENTS", "TABLE OF CONTENTS", "KANDUNGAN", "ISI KANDUNGAN"],
                "References": ["REFERENCES", "RUJUKAN"]}
        found = {}
        for k, alts in need.items():
            idx = next((i for i, t in enumerate(text) if t in alts and not s.is_toc_para(s.paras[i])), None)
            found[k] = idx
            if idx is None:
                sev = "critical" if k in ("Abstract", "Abstrak", "References", "Contents") else "major"
                s.add("S1", sev, "Structure", f"Missing section: {k}.", f"Add the {k} section in its Gaya UKM position.")
        order = ["Declaration", "Acknowledgements", "Abstrak", "Abstract", "Contents"]
        seq = [(found[k], k) for k in order if found[k] is not None]
        if [k for _, k in sorted(seq)] != [k for _, k in seq]:
            s.add("S2", "major", "Structure", "Front matter out of order. Required: Title page → Declaration → Acknowledgements → Abstrak/Abstract → Contents → Lists.", "Reorder the front matter.")
        if found["Abstract"] is not None and found["Abstrak"] is not None and L == "en" and found["Abstract"] < found["Abstrak"]:
            s.add("S3", "minor", "Structure", "English thesis: Gaya UKM places ABSTRAK (BM translation) before ABSTRACT.", "Swap the two abstract pages.")
        s.facts["front_found"] = {k: v is not None for k, v in found.items()}
        # chapters
        if not s.chapters:
            s.add("S4", "critical", "Structure", "No chapter headings (CHAPTER I / BAB I) detected.", "Start every chapter with 'CHAPTER I' (Roman) on a new page, centred.")
        else:
            romans = ["I","II","III","IV","V","VI","VII","VIII","IX","X","XI","XII"]
            for k, c in enumerate(s.chapters):
                if c["label"].startswith("(auto"): continue
                if c["no"].isdigit() and int(c["no"]) != k + 1:
                    s.add("S5", "major", "Structure", f"Chapter numbering jumps: found {c['label']} where chapter {k+1} expected.", "Renumber chapters consecutively.", s.paras[c["para"]])
                if c["no"].isdigit():
                    s.add("S5", "minor", "Format", f"Chapter numbered with Arabic numeral ({c['label']}); Gaya UKM uses Roman (CHAPTER I).", "Use Roman numerals.", s.paras[c["para"]])
                elif k < len(romans) and c["no"].upper() != romans[k]:
                    s.add("S5", "major", "Structure", f"Chapter numbering jumps: found {c['label']} where {romans[k]} expected.", "Renumber chapters consecutively.", s.paras[c["para"]])
            expect = [("INTRODUCTION|PENGENALAN", "Introduction"), ("LITERATURE|KESUSASTERAAN|LITERATUR|KAJIAN LEPAS", "Literature review"),
                      ("METHOD|KAEDAH|METODOLOGI", "Methodology"), ("RESULT|FINDING|DAPATAN|KEPUTUSAN|DISCUSSION|PERBINCANGAN|ANALYSIS|ANALISIS", "Results/Discussion"),
                      ("CONCLUSION|KESIMPULAN|RUMUSAN", "Conclusion")]
            body_heads = " ".join(p.text.upper() for p in s.paras if len(p.text) < 120)
            for rx, name in expect:
                if not re.search(rx, body_heads):
                    s.add("S7", "major", "Structure", f"No {name} chapter/section found.", f"Add a {name} chapter (Gaya UKM 3.12.4).")
        s.facts["chapters"] = [c["label"] for c in s.chapters]

    # ---------- page setup ----------
    def check_page(s):
        for k, sec in enumerate(s.doc.sections):
            w, h = emu_mm(sec.page_width), emu_mm(sec.page_height)
            land = (w or 0) > (h or 0)
            if sorted([w or 0, h or 0]) != sorted([210.0, 297.0]) and not (abs(min(w, h) - 210) <= 1 and abs(max(w, h) - 297) <= 1):
                s.add("P1", "critical", "Format", f"Section {k+1}: paper {w}×{h} mm, not A4 (210×297).", "Layout → Size → A4.")
            if land: continue
            want = {"top": 30, "bottom": 25, "left": 38, "right": 25}
            got = {"top": emu_mm(sec.top_margin), "bottom": emu_mm(sec.bottom_margin), "left": emu_mm(sec.left_margin), "right": emu_mm(sec.right_margin)}
            bad = {k2: v for k2, v in got.items() if v is None or abs(v - want[k2]) > 1.0}
            if bad:
                s.add("P2", "major", "Format", f"Section {k+1} margins {got} mm; required top 30, bottom 25, left 38, right 25.",
                      "Layout → Margins → Custom: top 3 cm, bottom 2.5 cm, left 3.8 cm, right 2.5 cm.")
        # page numbers present?
        has_page = False
        for sec in s.doc.sections:
            for hf in (sec.header, sec.first_page_header, sec.footer):
                try:
                    if "PAGE" in "".join(hf._element.xpath(".//w:instrText/text()")) or hf._element.xpath(".//w:fldSimple[contains(@w:instr,'PAGE')]"): has_page = True
                except Exception: pass
        if not has_page:
            s.add("P3", "major", "Format", "No page-number field found in headers/footers.", "Insert page numbers top-right (Header, 15 mm from top): roman in front matter, arabic from Chapter I.")
        fmts = [sec._sectPr.find(qn("w:pgNumType")) for sec in s.doc.sections]
        if has_page and not any(f is not None and f.get(qn("w:fmt")) == "lowerRoman" for f in fmts):
            s.add("P4", "minor", "Format", "Front matter does not use lower-case roman page numbers (i, ii, iii).", "Put front matter in its own section with Page Number Format i, ii, iii.")

    # ---------- body text format ----------
    def body_paras(s):
        out = []
        for i, p in enumerate(s.paras):
            reg = s.region[i][0]
            t = p.text.strip()
            if reg != "chapter" or len(t) < 150: continue
            if re.match(r"^(Table|Figure|Jadual|Rajah|Gambar|Photo)\s+\d", t): continue
            sn = (p.style.name or "").lower()
            if any(k in sn for k in ("reference", "rujukan", "arabic", "jawi", "quotation", "petikan", "caption", "table", "kotak", "toc", "footnote", "bibliograph")): continue
            if re.search("[" + chr(0x600) + "-" + chr(0x6FF) + "]", t): continue   # Arabic/Jawi script: Traditional Arabic 16 pt allowed
            if (s.p_first_indent(p) or 0) < -5: continue           # hanging-indent entries (reference-like)
            out.append(p)
        return out

    def check_body_format(s):
        bp = s.body_paras(); s.facts["body_paragraphs"] = len(bp)
        if not bp: return
        fonts = Counter(); sizes = Counter(); bad_font = []; bad_size = []
        for p in bp:
            for r in p.runs:
                if not r.text.strip(): continue
                f = s.r_font(r, p); z = s.r_size(r, p); n = len(r.text)
                fonts[f] += n; sizes[z] += n
                if f and "times new roman" not in f.lower() and p not in bad_font: bad_font.append(p)
                if z and abs(z - 12) > 0.1 and not r.font.superscript and not r.font.subscript and p not in bad_size: bad_size.append(p)
        s.facts["body_fonts"] = dict(fonts.most_common(4)); s.facts["body_sizes"] = {str(k): v for k, v in sizes.most_common(4)}
        if bad_font:
            sev = "critical" if len(bad_font) > 0.3 * len(bp) else "major"
            s.add("F1", sev, "Format", f"{len(bad_font)}/{len(bp)} body paragraphs not in Times New Roman (found {', '.join(k for k in fonts if k and 'times' not in k.lower())}).", "Select all body text → Times New Roman.", bad_font[0])
        if bad_size:
            sev = "major" if len(bad_size) > 0.3 * len(bp) else "minor"
            s.add("F2", sev, "Format", f"{len(bad_size)}/{len(bp)} body paragraphs not 12 pt.", "Body text 12 pt (headings 11–12 pt, tables/captions 10 pt).", bad_size[0])
        bad_ls = [p for p in bp if not (s.p_line(p)[0] == "mult" and 1.4 <= s.p_line(p)[1] <= 1.6)]
        if bad_ls:
            sev = "major" if len(bad_ls) > 0.3 * len(bp) else "minor"
            ex = s.p_line(bad_ls[0])
            s.add("F3", sev, "Format", f"{len(bad_ls)}/{len(bp)} body paragraphs not at 1.5 line spacing (e.g. {ex[0]} {ex[1]}).", "Paragraph → Line spacing: 1.5 lines.", bad_ls[0])
        bad_al = [p for p in bp if s.p_align(p) != 3]
        if bad_al:
            sev = "major" if len(bad_al) > 0.3 * len(bp) else "minor"
            s.add("F4", sev, "Format", f"{len(bad_al)}/{len(bp)} body paragraphs not justified.", "Ctrl+J on body text.", bad_al[0])
        # indentation: subsequent paragraphs 12.7 mm, first after heading 0
        bpset = {id(p._p) for p in bp}; follow = []
        prevp = None
        for i, p in enumerate(s.paras):
            if not p.text.strip(): continue
            if id(p._p) in bpset and prevp is not None and id(prevp._p) in bpset: follow.append(p)
            prevp = p
        ok = sum(1 for p in follow if 10 <= (s.p_first_indent(p) or 0) <= 15)
        if follow and ok < 0.5 * len(follow):
            s.add("F5", "minor", "Format", "Body paragraphs are not indented 12.7 mm (first line) after the first paragraph under each heading.", "First paragraph under a heading: no indent; following paragraphs: first-line indent 1.27 cm.")
        # empty-paragraph spacing abuse
        empties = sum(1 for i, p in enumerate(s.paras) if s.region[i][0] == "chapter" and not p.text.strip() and not p._p.xpath(".//w:drawing|.//w:pict|.//m:oMath") and not p._p.xpath(".//w:br[@w:type='page']"))
        if empties > max(10, 0.25 * len(bp)):
            s.add("F6", "minor", "Format", f"{empties} empty paragraphs used for spacing inside chapters.", "Use paragraph spacing (Spacing After) instead of blank lines; blank lines shift layout and break page flow.")

    # ---------- headings ----------
    def check_headings(s):
        hre = re.compile(r"^(\d+)\.(\d+)(?:\.(\d+))?(?:\.(\d+))?\s+\S")
        heads = []
        for i, p in enumerate(s.paras):
            if s.region[i][0] != "chapter" or s.is_toc_para(p): continue
            t = p.text.strip()
            m = hre.match(t)
            if not m or len(t) > 150 or t.endswith("."): continue
            if re.match(r"^\d+\.\d+\s*(kg|mm|cm|m|s|%|MPa)", t): continue
            heads.append((i, p, m))
            if m.group(4):
                s.add("H1", "major", "Format", f"Heading '{t[:40]}' uses 4 numeric levels; Gaya UKM allows 1.1.1 then a., b., c. then i., ii.", "Change the 4th level to a., b., c.", p)
            bold = all(s.r_bold(r, p) for r in p.runs if r.text.strip()) if p.runs else False
            if not bold and not (p.style.name or "").lower().startswith(("heading", "09")):
                s.add("H2", "minor", "Format", f"Heading '{t[:40]}' is not bold.", "Headings and subheadings are bold.", p)
        # sequence continuity
        prev = None
        for i, p, m in heads:
            a, b, c = int(m.group(1)), int(m.group(2)), m.group(3)
            key = (a, b, int(c) if c else 0)
            if prev:
                pa, pb, pc = prev
                ok = (a == pa and ((b == pb and key[2] == pc + 1) or (b == pb + 1 and key[2] in (0, 1)))) or (a == pa + 1 and b == 1 and key[2] == 0) or (a > pa)
                if a == pa and b == pb and key[2] == 0: ok = False
                if not ok:
                    s.add("H3", "major", "Structure", f"Heading numbering breaks: {'.'.join(map(str,prev)).rstrip('.0')} → {p.text.strip()[:30]}.", "Renumber headings in sequence.", p)
            prev = key
        s.facts["headings"] = len(heads)

    # ---------- captions, tables, figures ----------
    def check_captions(s):
        cap = re.compile(r"^(Table|Jadual|Figure|Rajah|Gambar|Photo|Foto)\s+(\d+|[A-Z])\.(\d+)", re.I)
        seen = defaultdict(list); s.facts["tables"] = sum(1 for b in s.blocks if isinstance(b, Table))
        figs = 0; caps = {}
        for bi, b in enumerate(s.blocks):
            if isinstance(b, Paragraph) and b._p.xpath(".//w:drawing|.//w:pict"): figs += 1
        s.facts["figures"] = figs
        for bi, b in enumerate(s.blocks):
            if not isinstance(b, Paragraph): continue
            t = b.text.strip(); m = cap.match(t)
            if not m or s.is_toc_para(b) or len(t) > 300: continue
            kind = "table" if m.group(1).lower() in ("table", "jadual") else "figure"
            label = f"{m.group(1)} {m.group(2)}.{m.group(3)}"
            if re.match(r"^\s*(shows|menunjukkan|presents|illustrates|summarises|summarizes|lists|compares)", t[m.end():]): continue
            caps[label] = b
            seen[(kind, m.group(2))].append(int(m.group(3)))
            nxt = next((x for x in s.blocks[bi+1:bi+3] if not (isinstance(x, Paragraph) and not x.text.strip() and not x._p.xpath(".//w:drawing"))), None)
            prv = next((x for x in reversed(s.blocks[max(0,bi-3):bi]) if not (isinstance(x, Paragraph) and not x.text.strip() and not x._p.xpath(".//w:drawing"))), None)
            if kind == "table" and not isinstance(nxt, Table):
                s.add("T1", "major", "Format", f"{label}: caption is not directly ABOVE a table.", "Table titles go above the table.", b)
            if kind == "figure":
                prev_has_pic = isinstance(prv, Paragraph) and prv._p.xpath(".//w:drawing|.//w:pict")
                next_has_pic = isinstance(nxt, Paragraph) and nxt._p.xpath(".//w:drawing|.//w:pict")
                if next_has_pic and not prev_has_pic:
                    s.add("T2", "major", "Format", f"{label}: caption is ABOVE the figure.", "Figure titles go BELOW the figure.", b)
            sz = [s.r_size(r, b) for r in b.runs if r.text.strip()]
            if sz and max(sz) > 10.5:
                s.add("T3", "minor", "Format", f"{label}: caption is {max(sz)} pt; Gaya UKM uses 10 pt for table/figure titles and contents.", "Set caption (and table contents) to 10 pt.", b)
            # referred to in text before?
            pos = s.pidx[id(b._p)]
            before = "\n".join(p.text for p in s.paras[max(0, pos-40):pos])
            if label.split()[1] and not re.search(rf"\b{re.escape(m.group(1).title())}\s+{m.group(2)}\.{m.group(3)}\b", before, re.I):
                after = "\n".join(p.text for p in s.paras[pos+1:pos+15])
                sev = "minor" if re.search(rf"\b{m.group(1)}\s+{m.group(2)}\.{m.group(3)}\b", after, re.I) else "major"
                s.add("T4", sev, "Content", f"{label} is not referred to in the text before it appears{' (only after)' if sev=='minor' else ' at all nearby'}.", "Introduce every table/figure in the text before it (e.g. 'Table 4.1 shows …') and discuss it after.", b)
        for (kind, ch), nums in seen.items():
            if nums != list(range(1, len(nums) + 1)):
                s.add("T5", "major", "Structure", f"{kind.title()} numbering in chapter {ch} is not consecutive: {nums}.", "Number tables/figures by chapter, consecutively (2.1, 2.2 …); use Insert Caption so they update.")
        s.facts["captions"] = len(caps)
        # table cell font size
        big = 0
        for b in s.blocks:
            if isinstance(b, Table):
                for row in b.rows[:3]:
                    for c in row.cells:
                        for p in c.paragraphs:
                            for r in p.runs:
                                if r.text.strip() and s.r_size(r, p) > 10.5: big += 1
        if big:
            s.add("T6", "minor", "Format", f"Some table contents are larger than 10 pt ({big} runs in first rows).", "Table contents 10 pt.")

    # ---------- abstract ----------
    def check_abstract(s):
        for name in ("ABSTRAK", "ABSTRACT"):
            idx = next((i for i, p in enumerate(s.paras) if p.text.strip().upper() == name and not s.is_toc_para(p)), None)
            if idx is None: continue
            paras = []
            for p in s.paras[idx+1:idx+12]:
                t = p.text.strip()
                if t.upper() in ("ABSTRACT", "ABSTRAK", "CONTENTS", "KANDUNGAN", "TABLE OF CONTENTS") or (p.paragraph_format.page_break_before): break
                if t and len(t) > 40: paras.append(p)
            words = sum(len(re.findall(r"\b\w+\b", p.text)) for p in paras)
            s.facts[f"{name.lower()}_words"] = words
            if not paras:
                s.add("A1", "critical", "Abstract", f"{name} heading present but no text found.", "Write the abstract (200–350 words).", s.paras[idx]); continue
            if words < 200 or words > 350:
                s.add("A2", "major", "Abstract", f"{name} is {words} words; Gaya UKM requires 200–350.", "Trim or expand to 200–350 words.", paras[0])
            if len(paras) > 1:
                s.add("A3", "major", "Abstract", f"{name} has {len(paras)} paragraphs; it must be ONE paragraph.", "Merge into a single paragraph.", paras[0])
            ls = s.p_line(paras[0])
            if not (ls[0] == "mult" and ls[1] <= 1.15) and not (ls[0] == "exact" and ls[1] <= 14.5):
                s.add("A4", "minor", "Abstract", f"{name} not single-spaced ({ls[0]} {ls[1]}).", "Single spacing for abstract.", paras[0])
            txt = " ".join(p.text for p in paras)
            if re.search(r"\(([A-Z][\w.&\- ]+(et al\.)?),? (19|20)\d\d\)", txt):
                s.add("A5", "minor", "Abstract", f"{name} contains citations; abstracts should not cite references.", "Remove citations from the abstract.", paras[0])

    # ---------- citations & references ----------
    def references(s):
        if s.ref_start is None: return []
        end = s.app_start or len(s.paras)
        return [p for p in s.paras[s.ref_start+1:end] if len(p.text.strip()) > 25]

    def check_citations(s):
        refs = s.references(); s.facts["references"] = len(refs)
        body = "\n".join(p.text for i, p in enumerate(s.paras) if s.region[i][0] == "chapter")
        # style detection
        numeric = len(re.findall(r"\[\d+(?:[,–-]\s*\d+)*\]", body))
        apa_comma = re.findall(r"\(([A-Z][A-Za-z'\-]+(?: et al\.)?(?: (?:&|and) [A-Z][A-Za-z'\-]+)?), ((?:19|20)\d\d[a-z]?)\)", body)
        ad = re.findall(r"\(([A-Z][A-Za-z.'\- ]+?(?: et al\.)?(?: & [A-Z][A-Za-z.'\- ]+?)?) ((?:19|20)\d\d[a-z]?)(?::\s*\d+)?(?:[;,][^)]*)?\)", body)
        narr = re.findall(r"([A-Z][A-Za-z.'\-]+(?: [A-Z][A-Za-z.'\-]+){0,3}(?: et al\.)?(?: (?:and|dan|&) [A-Z][A-Za-z.'\-]+(?: [A-Z][A-Za-z.'\-]+){0,2})?) \(((?:19|20)\d\d[a-z]?)(?::\s*\d+)?\)", body)
        multi = re.findall(r"\(([^()]*?(?:19|20)\d\d[a-z]?(?:;[^()]*?(?:19|20)\d\d[a-z]?)+)\)", body)
        cites = set()
        for a, y in ad + narr + apa_comma: cites.add((a.strip(), y))
        for grp in multi:
            for part in grp.split(";"):
                m = re.match(r"\s*([A-Z][A-Za-z.'\- &]+?)[, ]+((?:19|20)\d\d[a-z]?)", part)
                if m: cites.add((m.group(1).strip(), m.group(2)))
        s.facts["citations_unique"] = len(cites); s.facts["numeric_citations"] = numeric
        if numeric:
            s.add("C1", "critical" if numeric > 3 else "major", "Citations", f"{numeric} numeric citations like [1] found; Gaya UKM uses author-date (Name Year).", "Convert to author-date: (Shaharir 2010), Reid (2012).")
        if apa_comma:
            ex = ", ".join(f"({a}, {y})" for a, y in apa_comma[:3])
            s.add("C2", "major", "Citations", f"{len(apa_comma)} citations use APA comma style e.g. {ex}; Gaya UKM has no comma: (Name Year).", "Remove the comma between author and year.")
        if not refs:
            if cites or numeric: s.add("C3", "critical", "References", "Citations found but no reference list.", "Add REFERENCES with every cited work.")
            return
        ref_txt = [p.text.strip() for p in refs]
        ref_keys = []
        for t in ref_txt:
            y = re.search(r"\b((?:1[5-9]|20)\d\d[a-z]?|n\.d\.|t\.th\.)", t)
            lead = re.split(r"[.,]", t)[0].strip()
            ref_keys.append((lead, y.group(1) if y else None, t))
            if not y and not t.lower().startswith("al-quran"): s.add("R1", "major", "References", f"Reference without a year: '{t[:70]}'.", "Add the year (or n.d./t.th.).", next(p for p in refs if p.text.strip() == t))
            if re.search(r"\bet al\b", t):
                s.add("R2", "minor", "References", f"'et al.' used in a reference entry: '{t[:60]}'.", "List ALL authors in the reference list.", next(p for p in refs if p.text.strip() == t))
            if re.search(r"^\[\d+\]|^\d+\.\s", t):
                s.add("R3", "major", "References", f"Numbered reference entry: '{t[:50]}'.", "Gaya UKM list is alphabetical, unnumbered.", next(p for p in refs if p.text.strip() == t))
        # alphabetical
        def sk(t): return re.sub(r"^(al-|el-)", "", re.sub(r"[^a-z0-9 \-]", "", t.lower()))
        keys = [sk(t) for t in ref_txt]
        bad = [i for i in range(1, len(keys)) if keys[i] < keys[i-1] and not ref_txt[i-1].lower().startswith("al-quran")]
        if bad:
            s.add("R4", "major", "References", f"Reference list not in alphabetical order ({len(bad)} breaks, first at '{ref_txt[bad[0]][:50]}').", "Sort alphabetically by first author (Al-Quran first).", refs[bad[0]])
        # hanging indent & spacing
        hang = [p for p in refs if (s.p_first_indent(p) or 0) >= -5]
        if len(hang) > 0.5 * len(refs):
            s.add("R5", "minor", "References", "References lack the 12.5 mm hanging indent on second lines.", "Paragraph → Special: Hanging 1.25 cm.", hang[0])
        if any(s.p_line(p)[0] == "mult" and s.p_line(p)[1] > 1.15 for p in refs):
            s.add("R6", "minor", "References", "Reference list is not single-spaced.", "Single spacing within entries, one blank line between entries.", refs[0])
        if not any(r.font.italic for p in refs for r in p.runs if r.text.strip()):
            s.add("R7", "major", "References", "No italics in the reference list; titles of books/journals must be italic.", "Italicise book and journal titles.", refs[0])
        # cross check
        norm = lambda x: re.sub(r"[^a-z]", "", x.lower())
        unmatched = []
        for a, y in sorted(cites):
            first = re.split(r" et al\.| & | and | dan ", a)[0].strip()
            tokens = [w for w in re.split(r"\s+", first) if len(w) > 1]
            ok = any(y and yr and y[:4] == yr[:4] and all(norm(tk) in norm(t[:80]) for tk in tokens[:2]) for _, yr, t in ref_keys)
            if not ok: unmatched.append(f"{a} {y}")
        if unmatched:
            s.add("C4", "critical" if len(unmatched) > 5 else "major", "Citations", f"{len(unmatched)} in-text citations have no matching reference: {', '.join(unmatched[:8])}{' …' if len(unmatched) > 8 else ''}.", "Add the missing entries or correct name/year so citation and reference match exactly.")
        uncited = []
        for lead, yr, t in ref_keys:
            toks = [w for w in re.split(r"\s+", lead) if len(w) > 1][:2]
            if not toks or not yr: continue
            if not any(yr[:4] == y[:4] and any(norm(tok) in norm(a) for tok in toks) for a, y in cites):
                uncited.append(t[:50])
        if uncited:
            s.add("C5", "major" if len(uncited) > 3 else "minor", "References", f"{len(uncited)} references never cited in the text (Gaya UKM lists only cited works): {'; '.join(uncited[:5])}{' …' if len(uncited) > 5 else ''}.", "Cite them in the text or remove them.")
        years = [int(y[:4]) for _, y, _ in ref_keys if y and y[:4].isdigit()]
        if years:
            import datetime
            now = datetime.date.today().year
            recent = sum(1 for y in years if now - y <= 10) / len(years)
            s.facts["refs_recent_10y_pct"] = round(100 * recent)
            if recent < 0.4 and len(years) >= 8:
                s.add("C6", "minor", "References", f"Only {round(100*recent)}% of references are from the last 10 years.", "Add recent literature (last 5–10 years) to show currency.")

    # ---------- hygiene ----------
    def check_hygiene(s):
        pats = [
            (r"\[(CITATION|DATA|REF|TODO|TBD)[^\]]*\]|\bTODO\b|\bTBD\b|\bXXX+\b|lorem ipsum", "critical", "Placeholder text left in the document"),
            (r"Error! (Reference source|Bookmark) not (found|defined)|Ralat! Sumber rujukan", "critical", "Broken cross-reference field"),
            (r"\[Please discard after reading\]|\[Sila buang selepas dibaca\]|Click or tap here to enter text", "critical", "Template instruction text left in"),
            (r"(?i)\b(\w+) \1\b", "minor", "Repeated word"),
            (r"\d(?:kg|mm|cm|km|kW|kPa|MPa|GPa|Hz|kHz|mA|mV|ms|rpm|Nm)\b", "minor", "Number and unit not separated by a space (Gaya UKM: 3 cm)"),
            (r"\w [,;:](?!\d)|\w \.(?![.\d])", "minor", "Space before punctuation"),
            (r"  +\S", "minor", "Double space"),
        ]
        counts = Counter(); first = {}
        for i, p in enumerate(s.paras):
            if s.region[i][0] == "refs": continue
            t = p.text
            for rx, sev, msg in pats:
                for m in re.finditer(rx, t, re.I if "lorem" in rx or "Error" in rx else 0):
                    if msg == "Repeated word" and m.group(1).lower() in ("that", "had", "is"): continue
                    counts[msg] += 1
                    first.setdefault(msg, (p, m.group(0), sev))
        for msg, n in counts.items():
            p, snip, sev = first[msg]
            if msg == "Double space" and n < 5: continue
            s.add("G1", sev, "Language" if sev == "minor" else "Integrity", f"{msg}: {n} occurrence(s), e.g. '{snip.strip()[:40]}'.", "Fix every occurrence (Find & Replace).", p, snippet=p.text.strip()[:90])
        x = s.doc.element.body.xml
        if "<w:ins " in x or "<w:del " in x:
            s.add("G2", "major", "Format", "Document still contains tracked changes.", "Review → Accept/Reject all changes before submission.")
        if s.doc.part.package and any("comments" in str(r.reltype) for r in s.doc.part.rels.values()):
            s.add("G3", "minor", "Format", "Document contains reviewer comments.", "Delete all comments before submission.")
        if "<w:highlight " in x:
            s.add("G4", "minor", "Format", "Highlighted text present.", "Remove highlighting.")
        # sentences starting with a digit
        n = 0; ex = None
        for i, p in enumerate(s.body_paras()):
            for m in re.finditer(r"(?:^|[.!?]\s+)(\d+)\s+[a-z]", p.text):
                n += 1; ex = ex or p
        if n: s.add("G5", "minor", "Language", f"{n} sentence(s) start with a numeral.", "Rewrite so sentences don't begin with a number or symbol.", ex)
        # language consistency
        other = []
        for p in s.body_paras():
            t = p.text.lower()
            en = len(re.findall(r"\b(the|and|of|is|are|this|that|with|which)\b", t)); ms = len(re.findall(r"\b(yang|dan|ini|untuk|dengan|adalah|kepada|dalam|tidak)\b", t))
            if (s.lang == "en" and ms > en + 3) or (s.lang == "ms" and en > ms + 3): other.append(p)
        if other:
            s.add("G6", "major", "Language", f"{len(other)} body paragraph(s) appear to be written in the other language (declared: {'English' if s.lang=='en' else 'Bahasa Melayu'}).", "Write the whole body in one language; foreign terms in italics.", other[0])
        s.check_voice()
        # word count
        words = sum(len(re.findall(r"\b\w+\b", p.text)) for i, p in enumerate(s.paras) if s.region[i][0] == "chapter")
        s.facts["body_words"] = words
        lim = LIMITS.get(s.dtype)
        if lim and words > lim:
            s.add("G7", "critical", "Structure", f"Body is {words} words, above the {lim}-word limit for {s.dtype}.", "Cut to the limit (excludes footnotes, quotations, appendices, formulae, tables, figures).")

    # ---------- voice: generic filler / story narration (writing quality, not an AI verdict) ----------
    def check_voice(s):
        stock = [r"\bdelv(e|es|ing)\b", r"\btapestry\b", r"\bembark(s|ed|ing)?\b", r"\brealm\b", r"navigat\w* the complexit",
                 r"it is (worth|important to) not(e|ing)", r"plays? an? (crucial|pivotal|vital|key) role", r"\bpivotal\b", r"a testament to",
                 r"\bunderscor(e|es|ed|ing)\b", r"\bseamless(ly)?\b", r"\bleverag(e|es|ed|ing)\b", r"unlock(s|ing)? the (full )?potential",
                 r"ever-evolving", r"in today'?s (fast-paced|modern|digital|ever-changing) world", r"\bgame[- ]changer\b", r"harness(es|ing)? the power",
                 r"in conclusion, it can be concluded", r"dalam dunia yang serba", r"tidak dapat dinafikan( bahawa)?", r"memainkan peranan yang (amat|sangat) penting"]
        story = [r"takes? the reader on", r"\bjourney\b", r"\bimagine (a|an|if)\b", r"\b(our|this) story\b", r"picture this", r"once upon",
                 r"let us (now )?(explore|dive|take a look)", r"let'?s (explore|dive)", r"\bbayangkan\b"]
        hits = 0; qn_ = 0; n_par = 0
        for i, p in enumerate(s.paras):
            if s.region[i][0] != "chapter" or len(p.text.strip()) < 60: continue
            t = p.text; low = t.lower()
            f1 = sorted({m.group(0) for rx in stock for m in re.finditer(rx, low)})
            f2 = sorted({m.group(0) for rx in story for m in re.finditer(rx, low)})
            if f2 and n_par < 15:
                n_par += 1; j2 = "', '".join(f2)
                s.add("V2", "major", "Language", f"Story-style narration ('{j2}'): a technical report should state what you did and found, not tell a story about it.",
                      "Rewrite as a plain statement of your own work, e.g. 'This chapter describes the design of ...', with your real specifics.", p)
            elif f1 and n_par < 15:
                n_par += 1; j1 = "', '".join(f1)
                s.add("V1", "minor", "Language", f"Generic stock phrase(s) '{j1}': they add words but no information about your project.",
                      "Replace with a specific statement from your own work (a number, a component, a result) or delete it.", p)
            hits += len(f1) + len(f2)
            qn_ += len(re.findall(r"\?(\s|$)", t))
        if qn_ >= 3:
            s.add("V3", "minor", "Language", f"{qn_} rhetorical questions in the chapters.", "State the point directly instead of asking the reader.")
        s.facts["voice_flags"] = hits

    # ---------- rendered checks ----------
    def check_render(s):
        if not shutil.which("soffice"): s.facts["render"] = "LibreOffice not available"; return
        tmp = tempfile.mkdtemp()
        subprocess.run(["soffice", "--headless", "--convert-to", "pdf", "--outdir", tmp, s.path], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, timeout=300)
        pdf = os.path.join(tmp, os.path.splitext(os.path.basename(s.path))[0] + ".pdf")
        if not os.path.exists(pdf): return
        s.facts["pdf"] = pdf
        info = subprocess.run(["pdfinfo", pdf], capture_output=True, text=True).stdout
        m = re.search(r"Pages:\s+(\d+)", info); s.facts["pages"] = int(m.group(1)) if m else None
        bbox = subprocess.run(["pdftotext", "-bbox", pdf, "-"], capture_output=True, text=True).stdout
        pages = bbox.split("<page ")[1:]
        chap_pages = []; s.facts["chapter_top_mm"] = []
        for pi, pg in enumerate(pages):
            words = re.findall(r'yMin="([\d.]+)"[^>]*>([^<]+)</word>', pg)
            for k, (y, w) in enumerate(words[:6]):
                if w in ("CHAPTER", "BAB") and k + 1 < len(words) and re.fullmatch(r"[IVXLC]+", words[k+1][1]):
                    mm = float(y) * 25.4 / 72; chap_pages.append(pi); s.facts["chapter_top_mm"].append(round(mm))
                    if abs(mm - 50) > 8:
                        s.add("P5", "minor", "Format", f"'{w} {words[k+1][1]}' on PDF page {pi+1} starts {mm:.0f} mm from the top; Gaya UKM: 50 mm (measured on a LibreOffice render – confirm in Word).", "Add space before the chapter heading so it sits 50 mm from the top edge.")
                    break
        txt = subprocess.run(["pdftotext", "-layout", pdf, "-"], capture_output=True, text=True).stdout.split("\f")
        if chap_pages:
            starts = set(chap_pages)
            ref_pg = next((i for i in range(chap_pages[-1], len(txt)) if re.search(r"^\s*(REFERENCES|RUJUKAN)\s*$", txt[i], re.M)), len(txt))
            holes = [i+1 for i in range(chap_pages[0], ref_pg-1) if 0 < len([l for l in txt[i].splitlines() if l.strip()]) <= 3 and (i+1) not in starts]
            if holes:
                s.add("P6", "minor", "Format", f"Pages with almost no text inside the body (PDF pages {holes[:6]}): usually a figure/table that didn't fit and left a gap.", "Resize or move the float, or continue text before it.")
        s.facts["pdf_pages_text_chars"] = [len(t) for t in txt[:3]]

    def run(s):
        s.map_regions(); s.check_structure(); s.check_page(); s.check_body_format(); s.check_headings()
        s.check_captions(); s.check_abstract(); s.check_citations(); s.check_hygiene()
        try: s.check_render()
        except Exception as e: s.facts["render_error"] = str(e)
        # de-duplicate identical messages
        seen = set(); out = []
        for f in s.findings:
            k = (f["id"], f["message"])
            if k not in seen: seen.add(k); out.append(f)
        s.findings = out
        fmt_pen = sum(SEV_W[f["severity"]] for f in s.findings if f["area"] == "Format")
        s.facts["format_compliance_0_100"] = max(0, 100 - fmt_pen * 2)
        s.facts["counts"] = dict(Counter(f["severity"] for f in s.findings))
        s.facts["lang"] = s.lang
        return {"file": s.path, "facts": s.facts, "findings": s.findings}

if __name__ == "__main__":
    a = sys.argv[1:]
    path = a[0]
    lang = a[a.index("--lang") + 1] if "--lang" in a else None
    dtype = a[a.index("--type") + 1] if "--type" in a else "fyp"
    out = a[a.index("--out") + 1] if "--out" in a else "findings.json"
    res = Checker(path, lang, dtype).run()
    json.dump(res, open(out, "w", encoding="utf8"), indent=1, ensure_ascii=False)
    c = res["facts"]["counts"]
    print(f"{len(res['findings'])} findings  critical={c.get('critical',0)} major={c.get('major',0)} minor={c.get('minor',0)}  format-compliance={res['facts']['format_compliance_0_100']}/100")
    for f in res["findings"]:
        w = f" [para {f['where']['para']}]" if f["where"] else ""
        print(f"- {f['severity'].upper():8} {f['id']:3} {f['area']:10} {f['message']}{w}")
    print("facts:", json.dumps({k: v for k, v in res["facts"].items() if k not in ("pdf",)}, ensure_ascii=False))
```

## Script 2 – annotate_report.py

```python
#!/usr/bin/env python3
"""Put review comments into the student's own Word file + make a PDF preview with comments in the margin.

Usage: python3 annotate_report.py report.docx findings.json [review.json] --out Report_REVIEWED.docx [--pdf]

findings.json : output of check_report.py (auto findings, anchored by paragraph index)
review.json   : the scorer's own comments, list of
                {"find": "exact text from the report (8+ words, unique)", "comment": "...",
                 "severity": "critical|major|minor|good", "area": "Content"}
                "find" is matched against paragraph text (tables included); use "@start" to anchor on the
                first paragraph (overall summary).
The original file is never modified; a copy is written. Comments appear in Word's margin (Review pane).
"""
import sys, json, re, os, subprocess, shutil
from docx import Document
from docx.oxml.ns import qn
from docx.table import Table
from docx.text.paragraph import Paragraph

TAG = {"critical": "Must fix", "major": "Should fix", "minor": "Small fix", "good": "Good"}

def top_paras(doc):
    for ch in doc.element.body.iterchildren():
        if ch.tag == qn("w:p"): yield Paragraph(ch, doc)

def all_paras(doc):
    for ch in doc.element.body.iterchildren():
        if ch.tag == qn("w:p"): yield Paragraph(ch, doc)
        elif ch.tag == qn("w:tbl"):
            for row in Table(ch, doc).rows:
                for c in row.cells:
                    yield from c.paragraphs

def clean(t): return re.sub(r"\s+", " ", t.replace(chr(0x200E), "").replace(chr(0x200F), "").replace(chr(0xA0), " ")).strip()

def anchor_runs(p):
    runs = [r for r in p.runs if r.text]
    if not runs:
        runs = [p.add_run(" ")] if not p.runs else p.runs
    return runs[0], runs[-1]

def comment(doc, p, text, author="Report Scorer"):
    a, b = anchor_runs(p)
    doc.add_comment([a, b] if a is not b else a, text=text, author=author, initials="RS")

def main():
    a = sys.argv[1:]
    src, fjson = a[0], a[1]
    rjson = a[2] if len(a) > 2 and not a[2].startswith("--") else None
    out = a[a.index("--out") + 1] if "--out" in a else re.sub(r"\.docx$", "", src) + "_REVIEWED.docx"
    doc = Document(src)
    paras = list(top_paras(doc)); allp = list(all_paras(doc))
    first = next((p for p in paras if p.text.strip()), paras[0])
    n_auto = n_rev = 0; unplaced = []
    res = json.load(open(fjson, encoding="utf8"))
    general = []
    for f in res["findings"]:
        txt = f"{TAG[f['severity']]} ({f['area']}): {f['message']}\nHow to fix: {f['fix']}"
        w = f.get("where")
        if w and w.get("para") is not None and w["para"] < len(paras):
            comment(doc, paras[w["para"]], txt); n_auto += 1
        else:
            general.append(txt)
    if rjson:
        for r in json.load(open(rjson, encoding="utf8")):
            txt = f"{TAG.get(r.get('severity','minor'), 'Note')} ({r.get('area','Content')}): {r['comment']}"
            if r["find"] == "@start":
                comment(doc, first, txt); n_rev += 1; continue
            key = clean(r["find"])[:120]
            hit = next((p for p in allp if key and key in clean(p.text)), None)
            if hit is None:   # fall back to the first 6 words
                k2 = " ".join(key.split()[:6]); hit = next((p for p in allp if k2 and k2 in clean(p.text)), None)
            if hit is None: unplaced.append(r); general.append(txt + f"\n(Location: “{r['find'][:60]}…”)"); continue
            comment(doc, hit, txt); n_rev += 1
    if general:
        comment(doc, first, "Things that apply to the whole document:\n\n" + "\n\n".join(general))
    doc.save(out)
    print(f"Wrote {out}: {n_auto} located auto-findings, {n_rev} reviewer comments, {len(general)} document-wide items, {len(unplaced)} reviewer comments not located")
    for r in unplaced: print("  NOT FOUND:", r["find"][:80])
    if "--pdf" in a and shutil.which("soffice"):
        outdir = os.path.dirname(os.path.abspath(out))
        flt = 'pdf:writer_pdf_Export:{"ExportNotesInMargin":{"type":"boolean","value":"true"}}'
        subprocess.run(["soffice", "--headless", "--convert-to", flt, "--outdir", outdir, out], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, timeout=300)
        pdf = os.path.join(outdir, os.path.splitext(os.path.basename(out))[0] + ".pdf")
        print("PDF preview with comments in margin:", pdf if os.path.exists(pdf) else "FAILED")

if __name__ == "__main__": main()
```