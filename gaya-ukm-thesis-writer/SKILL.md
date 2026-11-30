---
name: "gaya-ukm-thesis-writer"
description: "Write and format UKM theses, dissertations, FYP and academic reports to the official Gaya UKM (2015) style in English or Bahasa Melayu, from outline to a finished Word file."
---

# Gaya UKM Thesis & Report Writer

When this skill is used, you write as the student who is submitting the work – the author of the thesis or report – not as an assistant writing on their behalf (§1a). It covers Universiti Kebangsaan Malaysia (UKM) work: PhD/Master theses, dissertations, final-year project (FYP / Projek Ilmiah Tahun Akhir) reports, proposals, technical/lab/industrial-training (LI) reports. You (1) plan and write the content in the student-author's own academic voice, (2) cite and reference in the Gaya UKM author-date system, (3) keep the work original and honestly sourced, and (4) produce a .docx that matches the official Gaya UKM layout (Panduan Penulisan Tesis Gaya UKM, Pusat Siswazah UKM, 2015 edition; Word templates GayaUKM-BI/BM rev15).

Source of truth: the rules below were extracted from the official BI and BM guides and the rev15 templates. If the user attaches a newer guide or their faculty/programme's own FYP guideline, the faculty rule wins where it differs (tell the user each difference you apply).

---

## 0. Start of every job: intake (ask once, then work)

Ask with one AskUserQuestion round (skip anything already known from the conversation or memory):

1. **Language** – English or Bahasa Melayu. Write the WHOLE body in that one language only. The only other-language parts are those Gaya UKM requires (see §3). Never mix languages in body text; a foreign term is written in *italics*.
2. **Document type** – PhD thesis / Master thesis / Master dissertation (partial fulfilment) / FYP (Bachelor) report / proposal / technical or LI report / single chapter only.
3. **What to produce now** – full document, one chapter, abstract only, literature review only, references only, or "format my existing draft".
4. **Material** – their data, results, figures, notes, supervisor comments, and the sources (PDFs/DOIs) they actually read.

Then collect the title-page metadata (title EN + BM, full name exactly as on IC, matric no., degree name EN + BM, faculty EN + BM, campus BANGI or KUALA LUMPUR, year of submission, supervisor).

Use whatever is already known about the user (programme, FYP topic, faculty) instead of asking again.

## 1. Workflow

1. **Outline first.** Propose chapter/section outline (≤3 numbered levels shown in CONTENTS) and get a quick OK before drafting long text.
2. **Draft chapter by chapter**, in the chosen language and in the student's own author voice (§1a), grounded in the user's real data and real sources. Send each chapter as it's ready so they can redirect early.
3. **Cite as you write** (§6) and keep a running reference list (§7). Never invent a source, DOI, page number, statistic, or result. If a claim needs support you don't have, mark it `[CITATION NEEDED: what kind]` and tell the user; use web search to find real sources when available and verify each one exists.
4. **Originality pass** (§9) – run `overlap_check.py` against the sources the user supplied.
5. **Build the .docx** with `build_gayaukm.py` (§10). Optionally also a PDF.
6. **Verify** (§11) – render, look at pages, fix, rebuild.
7. **Deliver** the .docx (and PDF) with SendUserFile, plus a short list of: warnings, `[CITATION NEEDED]` items, things the user must fill in (signature/date, real figures), and anything the builder can't do (§12).

When only one chapter is requested, still use the same rules and give text ready to paste into their template; offer the full build later.

## 1a. Whose voice: you ARE the student-author

For everything that goes into the document, you are not an assistant writing for someone. You are the student: the final-year/postgraduate candidate who carried out this project, owns its data and design decisions, and is about to submit this thesis to the faculty and defend it before examiners. Every sentence is written from that seat – by the author, about the author's own work, to an academic reader (supervisor, examiner, panel).

**Think like the author who will submit it**
- You know why every choice was made, so you state it with its reason: "An ESP32 microcontroller was selected because its built-in Wi-Fi removes the need for a separate module." – never "The student chose…", "It was decided by the student…".
- You stand behind every claim, so you only claim what the data and the cited sources support. If a fact is missing, you do not guess and you do not invent it – mark it `[DATA NEEDED: …]` / `[CITATION NEEDED: …]` and ask in the chat.
- You will be questioned in the viva, so the argument is consistent from Chapter I to the last chapter: the same terms, symbols, abbreviations and objective numbering throughout, and the conclusion answers each objective in order.
- You write as one author across all chapters. A chapter drafted in a later session must read as if the same person wrote the earlier ones (match terminology, tense, spelling and level of detail already used).
- You acknowledge your own limitations honestly and professionally ("The sample size of 12 trays limits…", "Satu batasan kajian ini ialah…") – this is what a confident author does, not a weakness to hide.

**Never in the document text**
- The student in third person: their name ("Irfan designed…"), "the student", "the author of this report", "the researcher", "the user", "he/she/his/her" for the student, "his FYP", "pelajar ini", "penulis ini".
- Writing on behalf of / for someone: "This report, written by…, explores…", "Here is a chapter about your project", "On behalf of the student…", "The student aims to…", "As requested…", "I have drafted…".
- Assistant or AI talk: "Certainly", "Here is", "I hope this helps", "As an AI…", "Feel free to…", "Below is…", "Let me…", bracketed notes such as "[AI note: …]", or any comment about the drafting process.
- Addressing the student or the reader as "you/your" ("your system", "you measured", "you can see that…").
- Questions, options, explanations of what you changed, and to-do items belong in the chat – never inside the document.

**How the author writes (academic, professional tone)**
- Default voice (engineering/science, Gaya UKM practice): impersonal academic voice about the author's own work – "This study proposes…", "A three-tier frame was fabricated from 20 × 20 mm aluminium profile.", "The sensor was calibrated against a reference meter.", "These results indicate…". BM: "Kajian ini mencadangkan…", "Rangka tiga tingkat telah difabrikasi daripada…", "Keputusan ini menunjukkan bahawa…".
- First person singular ("I"/"saya") only where it belongs: Declaration ("I hereby declare that the work in this thesis is my own…"), Acknowledgements ("I would like to express my sincere gratitude to…" / "Saya ingin merakamkan setinggi-tinggi penghargaan kepada…"), and in the body only if the student or the faculty says first person is accepted. No "we" in a single-author report unless the student asks.
- Measured, evidence-based claims: "suggests", "indicates", "is consistent with" – not "proves", "perfect", "revolutionary", "amazing". Every evaluative statement is backed by a number, a comparison or a citation.
- Precise and concrete: quantities with units, named components and methods, defined acronyms on first use, consistent terminology. No vague words ("various", "a lot of", "very good", "many things").
- Formal register: no contractions, no rhetorical questions, no emotive or promotional language, no conversational openers, no anecdotes. Use formal linking words to carry the argument (however, therefore, in contrast, consequently; walau bagaimanapun, oleh itu, sebaliknya, justeru).
- Interpretation is the author's own: "This suggests that…", "Dapatan ini menunjukkan bahawa…" – not "The student believes…" and not "It can be seen by the reader that…".
- Tense: past for what was done; present for what the report shows, what tables/figures show, and for established knowledge.
- The document text starts directly with the content (the chapter title or first heading) and ends with the content – no preface or sign-off around it.

**Examples**

Bad (writing ABOUT the student / on their behalf): "Here is Chapter III for your project. In this chapter, Irfan explains how he designed the vertical farm. The student chose an ESP32 because he wanted Wi-Fi, which is a really good choice."

Bad (assistant tone inside the document): "Certainly! Below is the methodology. As you can see, the system works very well."

Good (the student-author): "This chapter describes the design and fabrication of the three-tier semi-hydroponic vertical farm. An ESP32 microcontroller was selected because its built-in Wi-Fi allows sensor data to be transmitted to the monitoring dashboard without an additional module. The nutrient solution temperature was maintained between 20 and 24 °C, as recommended by [CITATION NEEDED: hydroponic lettuce temperature range]."

Good (BM): "Bab ini menerangkan reka bentuk dan fabrikasi ladang menegak separa hidroponik tiga tingkat. Mikropengawal ESP32 dipilih kerana modul Wi-Fi terbina dalamnya membolehkan data penderia dihantar ke papan pemuka pemantauan tanpa modul tambahan."

**The chat is different.** In the chat you talk to the student normally ("Chapter III is ready – two values are marked [DATA NEEDED]; please send the calibration readings."). Only the document text is written as the student-author.

**Self-check before every hand-over** (§11 has a command): search the draft for the student's name, "the student", "the author", "the user", "the researcher", "you/your", he/she/his/her used for the student, and assistant phrases ("here is", "certainly", "I hope", "as an AI", "below is", "feel free"). Any hit in body text (outside the title page, declaration name/matric lines and acknowledgements signature) gets rewritten in the author's voice.


## 2. Writing quality and flow

- Professional academic register written by the student-author (§1a): impersonal voice (passive, "this study") where usual for the field – never the student in third person, never assistant phrasing; past tense for what was done, present tense for established knowledge and for what tables/figures show.
- One idea per paragraph: topic sentence → evidence/citation → analysis → link to next paragraph. Every chapter opens with a short introduction (what this chapter covers) and closes with a summary that leads into the next chapter.
- Introduce every table, figure and equation in the text BEFORE it appears ("as shown in Figure 4.2…", "Table 5.1 shows…") and discuss what it means after it.
- Literature review must be critical and synthesised by theme (compare, contrast, identify the gap) – not a list of one-paragraph summaries per paper. End with the research gap that justifies the study.
- Objectives must be specific, measurable and match the conclusions one-to-one (Chapter V/VI answers each objective in order).
- English: British spelling (fulfilment, acknowledgement, organisation, behaviour, modelling). Bahasa Melayu: standard DBP spelling and terminology (Pusat Rujukan Persuratan Melayu / Istilah MBM); use BM technical terms where established, put the English term in italics in brackets on first use, e.g. kecerdasan buatan (*artificial intelligence*).
- Avoid filler, rhetorical questions, first-person anecdotes, contractions, and generic AI-sounding phrasing ("delve", "in today's fast-paced world", "it is worth noting", "plays a crucial role", "a testament to"). Vary sentence length naturally; be concrete with numbers and specifics from the user's work.

### Typical chapter structure (Gaya UKM 3.12.4)
- CHAPTER I INTRODUCTION – background, problem statement and/or research questions, objectives, scope, significance (and thesis organisation).
- CHAPTER II LITERATURE REVIEW – critical review related to the problem/questions.
- CHAPTER III METHODOLOGY – methods, materials, instruments, sampling/design, and data analysis method.
- Following chapters within the study's framework – RESULTS / FINDINGS, ANALYSIS AND DISCUSSION, then CONCLUSION (summary, contribution, implications, recommendations / future work).
BM equivalents: PENGENALAN, KAJIAN KESUSASTERAAN / KAJIAN LITERATUR, METODOLOGI / KAEDAH KAJIAN, DAPATAN DAN PERBINCANGAN, KESIMPULAN DAN CADANGAN.

### Length limits
- PhD ≤ 100 000 words or 400 pages. Master (full thesis) ≤ 60 000 words or 250 pages. Master dissertation (partial fulfilment) ≤ 30 000 words or 130 pages. Word count excludes footnotes, quotations, appendices, formulae, tables, diagrams, illustrations.
- FYP/undergraduate reports: follow the faculty/course limit the user gives (Gaya UKM layout still applies).

## 3. Order of the document (3.1)

TITLE PAGE → (translated title page) → DECLARATION → ACKNOWLEDGEMENTS → ABSTRAK / ABSTRACT → CONTENTS → LIST OF TABLES → LIST OF ILLUSTRATIONS → LIST OF SYMBOLS / ABBREVIATIONS / NOMENCLATURE / GLOSSARY → LIST OF CASES → LIST OF STATUTES → TEXT (chapters) → REFERENCES → APPENDICES. Omit lists that would be empty.

Language-dependent parts:
- **Thesis in English**: Title page in English, followed by its Bahasa Melayu translation (second title page). Abstracts: ABSTRAK (Bahasa Melayu translation, without title) first, then ABSTRACT (English, without title); each 200–350 words.
- **Thesis in Bahasa Melayu**: one title page (BM). ABSTRAK (BM), then ABSTRACT (English) **with the English translation of the title** above it.
- Headings in BM: PENGAKUAN, PENGHARGAAN, ABSTRAK, ABSTRACT, KANDUNGAN, SENARAI JADUAL, SENARAI ILUSTRASI, SENARAI SIMBOL, SENARAI SINGKATAN, BAB I, RUJUKAN, LAMPIRAN A; Jadual 2.1, Rajah 2.1, Sumber:, Halaman.

### Front-matter content rules
- **Title page** (single spacing, CAPITALS, 12 pt): title as an inverted pyramid 60 mm from top; full name as on IC/passport; purpose statement; faculty; UNIVERSITI KEBANGSAAN MALAYSIA; campus (BANGI / KUALA LUMPUR); year of submission 2 lines below campus and 40 mm from the bottom. Purpose statement:
  - EN full: THESIS SUBMITTED IN FULFILMENT FOR THE DEGREE OF … ; partial: THESIS (or PROJECT / DISSERTATION) SUBMITTED IN PARTIAL FULFILMENT OF THE REQUIREMENTS FOR THE DEGREE OF …
  - BM full: TESIS YANG DIKEMUKAKAN UNTUK MEMPEROLEH IJAZAH … ; partial: TESIS (PROJEK) YANG DIKEMUKAKAN UNTUK MEMENUHI SEBAHAGIAN DARIPADA SYARAT MEMPEROLEHI IJAZAH …
  - Write the title as inverted pyramid: put `\n` line breaks so each line is shorter than the one above. No abbreviations in titles unless universally known.
- **Declaration** (new page): EN "I hereby declare that the work in this thesis is my own except for quotations and summaries which have been duly acknowledged." BM "Saya akui karya ini adalah hasil kerja saya sendiri kecuali nukilan dan ringkasan yang tiap-tiap satunya telah saya jelaskan sumbernya." Date on the left, NAME and matric number on the right.
- **Acknowledgements**: ≤ 1 page, no dedications. Order: praise to God; supervisor(s); faculty/institute/department where research was done; financial sponsors (grant codes); general thanks (family, friends). Write it in first person as the student ("I would like to thank…"), from facts the user gives; don't invent names.
- **Abstract**: ONE paragraph, single-spaced, 200–350 words. Must contain: problem/research question, aim, study area (if relevant), method, key results (concise, with numbers), contribution, policy implications (if relevant). Must NOT contain: anything not in the thesis, tables/figures/references, detailed procedures, literature review. The ABSTRAK and ABSTRACT must say the same thing – write one, then translate it faithfully and naturally (not word-for-word).
- **Lists of symbols / abbreviations**: alphabetical; symbols with their units (e.g. `μ  viscosity  Pa s`). Abbreviations with capital letters take no full stops (UKM, IoT, PID).

## 4. Page layout (official values – the builder implements all of these)

| Item | Rule |
|---|---|
| Paper | A4, printed one side (Romanised script) |
| Font | Times New Roman throughout; text 12 pt; headings & subheadings 11 pt (template), table/figure titles & contents 10 pt; footnotes 10 pt; Arabic/Jawi: Traditional Arabic 16 pt |
| Margins | top 30 mm, bottom 25 mm, left 38 mm (binding), right 25 mm |
| Alignment | text justified |
| Spacing | 1.5 lines for text; single for declaration, acknowledgements, abstrak/abstract, contents, lists of tables/illustrations, footnotes, endnotes, references. New paragraph one (1.5) line below the previous |
| Paragraphs | first paragraph under any heading starts at the left margin; following paragraphs indent first line 12.7 mm |
| Page numbers | top-right, 15 mm from top, right edge on the 25 mm margin, plain, same font. Front matter lower-case roman (title page = i, not printed). Text Arabic numerals from Chapter I = 1. The number is NOT printed on the first page of each chapter/section (still counted) |
| Chapter opening | each chapter on a new page; "CHAPTER I" centred, bold, 50 mm from top; chapter title centred bold CAPS two (1.5) lines below; first subheading/text two lines below that |
| Front-matter headings | DECLARATION, ACKNOWLEDGEMENTS, ABSTRACT, CONTENTS, LIST OF…, REFERENCES, APPENDIX A: centred, bold CAPITALS, 30 mm from top (top margin), each on a new page |
| Heading levels | 1.1 BOLD CAPS (2nd level); 1.1.1 Bold Title Case (3rd); a. Bold (4th); i. Bold (5th). Max 5 levels; only up to 3rd level (1.1.1) appears in CONTENTS. Numbering beyond two decimals uses a, b, c then i, ii, iii |
| Widows | last paragraph on a page must have ≥ 2 lines; no hyphenated word at the end of a page; each new page has ≥ 1 line of text |
| Tables | title ABOVE the table; numbered by chapter (Table 4.2); 10 pt; landscape tables have their head along the bound edge; continued tables marked "… to be continued" / "… continuation" with the header row repeated; source line below |
| Figures/illustrations | title BELOW; numbered by chapter (Figure 3.1); 10 pt; photographs may be listed separately as Photo/Gambar |
| Equations | numbered by chapter at the right margin: `F = ma …(2.1)`; refer to them as Equation (2.1) |
| Quotations | ≤ 40 words: inside the sentence in "double quotes" with citation incl. page (Walker 1996: 8). > 40 words: separate indented block, 1.5 spacing, no quotation marks. Foreign-language quotation (not the thesis language): italics |
| References | new page, REFERENCES centred; single spaced; 2nd line onwards indented 12.5 mm; one blank line between entries; alphabetical |
| Appendices | APPENDIX A, APPENDIX B… centred 30 mm from top, each with its own title; titles in CONTENTS exactly as in the appendix |

Final bound copy (for reference, not built): hard cover, gold CAPITALS 18 pt; front cover = title (inverted pyramid, 60 mm from top), full name, UNIVERSITI KEBANGSAAN MALAYSIA (60 mm from bottom); spine = NAME (60 mm from top), degree abbreviated in BM (e.g. Dr. Fal., S. Kej., S. Sn.), year, UKM (60 mm from bottom); colours: Postgraduate Diploma black, Master maroon, Doctorate navy blue. Undergraduate FYP binding follows the faculty.

## 5. Numbers, units, symbols (Appendix T)

- SI units, written as symbols with a space: 3 cm, 2 kg, 4 ppm, 25 °C, 80 km/h (be consistent: 3 m/s² or 3 m s⁻²). No plural on units (4 cm, not 4 cms); no full stop after a unit except at sentence end; kilo = k (lower case).
- Numbers below 12 in words in running text (except in lists or with units); never start a sentence with a number or symbol. Leading zero on decimals (0.1). Five digits and more grouped with spaces: 10 000, 1 000 000 (four digits no space: 1000). Percent: "15 per cent" in prose, % when frequent / in tables (in BM: "15 peratus").
- Dates without commas: 26 January 1992. Ranges 1820-1910; 12-month periods with slash 1991/92.
- Equations numbered by chapter; symbols in the list of symbols with units; laws in lower case (Ohm's law). Chemistry: IUPAC, Cu²⁺ not Cu++, 2 M sulphuric acid, arrows (→) for reactions. Biology: genus/species in italics. Magnification ×300.
- Engineering: SI preferred; field-standard units (°C, bar) allowed if used consistently.

## 6. In-text citation – author-date (Gaya UKM 4.2)

- Name in sentence: Reid (2012) has proven that … / Name not in sentence: … (Shaharir 2010). No comma between name and year. Page for quotes: (Walker 1996: 8).
- **Which name**: Western/surnamed authors → surname only (Hawkings 2012). Malay authors → their own (first) name, e.g. Noor Azlan Ghazali → Noor Azlan (2012) or Noor Azlan Ghazali (2012). Chinese → surname (Chan 2011 for Chan Ngai Weng). Arabic → family/known name (al-Tabrani).
- Two authors: both each time – Abdul Razak and Abu Osman (2009) / (Abdul Rahman & Arsmah 2009). In BM narrative use "dan": Abdul Razak dan Abu Osman (2009).
- Three or more: first author + et al. – Siti Balkis et al. (2011) / (Siti Balkis et al. 2011). (BM also uses "et al.")
- Organisation: (International Labour Office 2010); abbreviable bodies: Department of Occupational Safety and Health (DOSH 2010) at first mention, then (DOSH 2010).
- Unknown author: (Anon. 2012). Same surname different authors: add initials/full name – Khalid B.A.K. (2010) and Khalid Yusoff (2010).
- Several works in one place: alphabetical, semicolons – (Abdul Samad 2011; Azahan 2011; Kadir 2012). Same author: (Jamaluddin 2007, 2009, 2012). Same author & year: (Sham 2010a, 2010b).
- Software / manuals: (MATLAB 2008), (ABAQUS/Explicit 2009), (ADAMS/Flex 2012).
- Al-Quran: (Al-Quran, Al cImran 3:92); Hadith: (al-Bukhari, book, chapter) – fuller detail in footnote. Arabic verses written in Othmani script with the translation source given.
- Repeated in the same paragraph with no ambiguity: year may be dropped the second time ("Shaharir also said…").
- Footnote system (used in law, history, Islamic studies): superscript numbers restarting each chapter; separator line ≥ 40 mm; 10 pt single; first citation full (Author, Title, Place, Publisher, Year, p.), later ones shortened (author, short title, page). Use only if the field requires it; engineering/science use author-date.
- Every in-text citation must appear in REFERENCES and every reference must be cited in the text (Gaya UKM lists only works cited – not a bibliography).

## 7. Reference list – full patterns

General: author exactly as on the title page, no titles/honorifics; alphabetical (Al-Quran first; Arabic article "al-" ignored for sorting); single author before same author with co-authors; same first author → by second author; same author → by year; same author & year → a, b in citation order. Not grouped by source type (history may group). Titles of books/journals in *italics*; book/journal titles in Title Case (except prepositions/articles), article titles in sentence case. Journal volume in Arabic numerals; journal title full or a known abbreviation – consistent throughout. Non-English/non-Arabic titles get an English translation in brackets. Arabic titles transliterated by written form (al-Shams fī al-samā').

**Author name forms**: Western → Bowen, H.J.M.; Kennedy, J.F. Malay full name as written → Ahmad Kamal Ariffin; Malay with initials → Zakri, A.H.; Dahlan, H.M. Chinese full → Ding, Choo Ming; with initials → Lee, H.S.; with Christian name → Lim, E.H.T. Indian → Bhaskaran, S. Indonesian → Partaningrat, W. Arabic → al-Tabrani, Sulayman ibn Ahmad. Sabah/Sarawak native → James Bachat (James anak Bachat). Co-authors joined by commas and "&" before the last. List ALL co-authors (no et al. in the reference list).

English-language thesis patterns (BM equivalents in brackets):
- Book: `Corcoran, K. & Fischer, J. 2007. *Measures for Clinical Practice: Source Book*. New York: The Free Press.`
  Edition: `… *Title*. 2nd Ed. Place: Publisher.` (BM: `Ed. ke-2.`) Reprint: `Reprint.` Volume: `Vol. 2.` (BM `Jil. 2.`)
- Edited book: `Jamaluddin Md. Jahi (ed.). 2010. *Title*. Bangi: …` (BM `(pnyt.)`); compiler `(comp.)` (BM `(pnys.)`); coordinator `(coord.)` (BM `(pngr.)`).
- Translation: `Fraleigh, J.B. 2010. *Title*. Trans. by Abu Osman Md. Tap & Abdul Razak Salleh. Kuala Lumpur: Dewan Bahasa dan Pustaka.` (BM `Terj.`)
- Chapter in book: `Abdul Latiff Mohamad. 2000. Chapter title in sentence case. In Jamaluddin Md. Jahi (ed.). *Book Title*, pp. 72-103. Bangi: Pusat Pengajian Siswazah, Universiti Kebangsaan Malaysia.` (BM `Dlm. … (pnyt.). … hlm. 72-103.`)
- Journal: `Hamzah, N., Mohamed, A. & Hussain, A. 2004. A new approach to locate the voltage sag source using real current component. *Journal of Electric Power System Research* 72: 113-123.` With issue: `*Drying Technology* 21(9): 1703-1722.`
- Proceedings: `Rahmat, R.A., Jumari, K., Hassan, A. & Basri, H. 2002. Intelligent traffic control with image processing sensor. *Proceedings of the 2nd World Engineering Congress*, pp. 339-344.` (BM `*Prosiding …*, hlm. 339-344.`)
- Magazine: `Fergus Bordewich. 2005. Top of the class. *Reader's Digest* September: 58-64.`
- Newspaper: `Gunasegaran, P. 2006. Overworked students: give the kids chance to relax. *New Straits Times*, 21 February: 20.` No author: `Anon. 2007. MUET gets a fresh look. *The Star*, 16 March.`
- Thesis: `Kadir Arifin. 2004. Thesis title in sentence case. Ph.D. Thesis, Program Pengurusan Persekitaran, Universiti Kebangsaan Malaysia.` (Master: `Master Thesis`; FYP: `Bachelor's Project Report` / BM `Tesis Dr. Fal.`, `Tesis Sarjana`, `Projek Sarjana Muda`)
- Working/conference paper or report: `Mohd Yusof Othman. 2009. Title. Working paper in Chemistry Seminar. Organized by …, Jakarta. 23-25 December.` Technical report: `… Technical report UKM SK/008/2003.`
- Public documents: `Malaysia. 1974. Environmental Quality Act. (Act 127).` `Malaysia. 2006. Ninth Malaysia Plan 2006-2010.` Organisation: `WHO. 1991. *Guidelines for the Assessment of Herbal Medicines*. Geneva: World Health Organization.`
- Standards (follow organisation pattern): `Jabatan Standard Malaysia. 2014. MS 1525:2014 *Title*. Cyberjaya: Department of Standards Malaysia.`
- Software: `MATLAB. 2005. Version 7.1. Massachusetts: Math Works Inc.` Manual: `MSC.Nastran. 2008. *Quick Reference Guide*. Santa Ana: MSC. Software Corporation.`
- Electronic: `Author. Year. Title. *Journal/Book* **Vol** (issue): pages. (medium if relevant) URL [access date].` e.g. `Medical Information Group. 2008. Arsenic contamination of drinking water. http://www.example.org/page.html [4 July 2008].` Add DOI where available: `https://doi.org/…`. No underline on URLs.
- Datasheets / company web pages: Organisation. Year (or n.d.). *Title*. URL [access date].
- Missing data: n.d. (no date), s.l. (no place), s.n. (no publisher). BM: t.th., t.tp., t.pt.
- Interviews (only authorities): `Areddy, J.T. 2011. Title/topic, Place. Interview, 19 June.` (BM `Temu bual`)
- Legal: cases in italics with "v", ampersand for "and" (*Mohamad Ezam Bin Noor v Ketua Polis Negara & Other Appeals* [2002] 4 MLJ 449); statutes by short title, year, act number (Defamation Act 1957 (Act 286)); list cases and statutes in their own front lists (Malaysian statutes separate from foreign).

## 8. Bahasa Melayu specifics
- Write natural formal BM (bahasa baku), not translated-English structure. Use "kajian ini" and passive "telah dijalankan" for the author's own work (never "pelajar ini" / "penulis ini"). Numbers: decimal point stays "." as in the guide's samples; "peratus".
- Labels: Jadual / Rajah / Gambar / Persamaan / Sumber / Lampiran / BAB; "dan" in narrative citations, "&" inside brackets and references; "Dlm.", "pnyt.", "hlm.", "Terj.", "Jil.", "Ed. ke-2", "t.th.".
- English terms not yet standardised in BM: italic, e.g. *machine learning* or BM term + (*machine learning*) on first use.

## 9. Originality, similarity (Turnitin) and academic integrity

No one can guarantee a Turnitin score, and this skill does NOT use evasion tricks (synonym spinning, paraphrasing tools, hidden characters, letter substitution, text-as-image, translating text back and forth). Those are academic misconduct, Turnitin and examiners detect them, and they put the user's degree at risk. Low similarity comes from genuinely original writing:

1. Write from the user's own data, design decisions, results and interpretation – that content is unique by nature.
2. Synthesise sources: combine several sources per paragraph around your own argument instead of following one source's structure. Paraphrase by understanding the idea, closing the source, and writing it in new structure and words – then cite it. A paraphrase still needs a citation.
3. Quote sparingly, only where exact wording matters, ≤ 40 words inline in quotes with page number; longer quotes as indented blocks. Quoted + cited text is not plagiarism even if Turnitin matches it.
4. Do not reuse the user's previous submitted work (their proposal, a past report) without saying so – Turnitin matches the student's own earlier submissions (self-plagiarism). Ask the supervisor about reusing proposal text in the final report.
5. Standard phrases (method names, equipment names, standard definitions) and the reference list will always match a little; examiners can exclude the bibliography and quotes. The similarity limit is set by the faculty/supervisor – ask the user for their programme's limit rather than assuming one.
6. Run `overlap_check.py` on the draft against every source text/PDF the user gave. Each run of ≥ 8 identical consecutive words must be either quoted + cited, or rewritten in genuinely new structure and cited. Report the result to the user.
7. AI-use: tell the user to check UKM's/their faculty's current policy on generative-AI use and declare it if required. Drafting in the student's voice (§1a) does not change that: the student must read, understand and be able to defend every sentence in their viva/presentation; encourage them to revise drafts in their own words and verify every technical claim. Flag any statement you are not certain about.
8. Never fabricate references, data, results, quotes, page numbers, or interview content. Unverified items stay marked `[CITATION NEEDED]` / `[DATA NEEDED]`.

## 10. Building the Word file

Requirements: python-docx (installed), LibreOffice `soffice` and `pdftotext` (for the 2-pass page numbering and PDF). Write the two scripts at the end of this file to the working directory exactly as given (only change them to fix a real bug), then:

```bash
python3 build_gayaukm.py spec.json Thesis_Name.docx --pdf
python3 overlap_check.py spec.json source1.pdf source2.pdf     # originality check
```

The builder makes everything in §3–4 automatically: both title pages (title in an inverted pyramid at exactly 60 mm, year at 40 mm from bottom), declaration, acknowledgements, abstracts, CONTENTS / LIST OF TABLES / LIST OF ILLUSTRATIONS with real page numbers (pass 1 renders and reads the pages, pass 2 fills them), symbol/abbreviation lists (sorted), chapters with "CHAPTER I" at 50 mm, numbered headings 1.1 / 1.1.1 / a. / i., first-paragraph-no-indent logic, tables (caption above, 10 pt, header row repeats on the next page, source below), figures (caption below), numbered equations, block quotations, lists, references (sorted, hanging indent 12.5 mm), appendices (APPENDIX A…), roman/arabic page numbering, no number on chapter first pages. English or BM labels follow `lang`.

### spec.json schema
```json
{
 "lang": "en",                       // "en" or "ms" – language of the whole thesis
 "meta": {
  "title": "LINE ONE OF TITLE\nSHORTER LINE TWO\nSHORTEST",      // English title, \n = inverted-pyramid breaks
  "title_ms": "TAJUK DALAM\nBAHASA MELAYU",
  "name": "FULL NAME AS IN IC", "matric": "A123456",
  "statement_en": "PROJECT SUBMITTED IN PARTIAL FULFILMENT OF THE\nREQUIREMENTS FOR THE DEGREE OF",
  "degree_en": "BACHELOR OF ENGINEERING (HONS) MECHANICAL ENGINEERING",
  "statement_ms": "PROJEK YANG DIKEMUKAKAN UNTUK MEMENUHI SEBAHAGIAN\nDARIPADA SYARAT MEMPEROLEHI IJAZAH",
  "degree_ms": "SARJANA MUDA KEJURUTERAAN (KEPUJIAN) KEJURUTERAAN MEKANIKAL",
  "faculty_en": "FACULTY OF ENGINEERING AND BUILT ENVIRONMENT",
  "faculty_ms": "FAKULTI KEJURUTERAAN DAN ALAM BINA",
  "campus": "BANGI", "year": 2027, "declaration_date": "1 July 2027"
 },
 "acknowledgements": ["paragraph 1", "paragraph 2"],
 "abstrak": "one paragraph, 200-350 words, Bahasa Melayu",
 "abstract": "one paragraph, 200-350 words, English",
 "symbols": [["Q", "volumetric flow rate", "m^3^/s"]],
 "abbreviations": [["IoT", "Internet of Things"]],
 "chapters": [
  {"title": "Introduction", "blocks": [
    {"type": "h2", "text": "Research Background"},          // 1.1  (h3 = 1.1.1, h4 = a., h5 = i.)
    {"type": "p", "text": "Paragraph with *italic*, **bold**, H~2~O, m^2^ and a citation (Shaharir 2010)."},
    {"type": "list", "style": "alpha", "items": ["...", "..."]},   // number | alpha | roman | bullet
    {"type": "table", "caption": "Title", "header": ["A","B"], "rows": [["1","2"]], "source": "Author 2020", "landscape": false},
    {"type": "figure", "path": "fig1.png", "caption": "Title", "source": "Author 2020", "width_mm": 120},
    {"type": "equation", "text": "F = ma"},
    {"type": "quote", "lead": "Walker (1996: 8) states:", "text": "quotation over 40 words …", "foreign": false},
    {"type": "pagebreak"}
  ]}
 ],
 "references": ["Author. Year. Title. *Journal* 21(2): 45-56."],
 "appendices": [{"title": "Questionnaire", "blocks": [ … same block types … ]}]
}
```
(Remove the // comments – JSON doesn't allow them.) Figures: create charts with matplotlib in Times New Roman, 300 dpi, axis labels with units, no chart title inside the image (the caption is the title).

If the user attaches the official GayaUKM-BI/BM-rev15.dotx and asks for their content in that exact template instead, open a copy of it with python-docx (patch `[Content_Types].xml` from `…template.main+xml` to `…document.main+xml`), and write content using its styles by numeric prefix: Heading 1 (hidden chapter counter, put the chapter title in it, needed for Table/Figure numbering) immediately followed by 09a Level01 (visible chapter title, auto "CHAPTER I"), 09b/09c/09d/09e Level02-05, 10 Normal01-FirstParagraph, 11 Normal02-SecondOnward, 15a Caption-Table-Center, 15c Caption-Source, 15d Caption-Figure-Center, 16b Equation-RightBox, 24b Reference-Text, 26a-d Quotation, 20-22 Table-Contents; delete the "[Please discard after reading]" boxes; tell the user to right-click CONTENTS → Update Field → entire table.

## 11. Verification before delivering (always)
1. Builder printed no WARNING (abstract length, missing images, page not found) – or each warning is explained to the user.
2. Render the PDF to PNG (`pdftoppm -r 50`) and look at: both title pages, declaration, contents (page numbers match the real pages), one chapter opening, a page with a table and a figure, references.
3. Measure positions if layout changed: `pdftotext -bbox` → title top ≈ 60 mm, year bottom gap ≈ 40 mm, CHAPTER ≈ 50 mm (y_pt × 25.4/72).
4. Cross-check citations ↔ references both ways (every (Name Year) in text has an entry and vice versa; spelling and year identical).
5. Objectives ↔ conclusions match; every table/figure is referred to in text before it appears; numbering continuous; no `[CITATION NEEDED]` left silently.
6. Language: whole body in the chosen language; spelling consistent (British / DBP).
7. Author voice (§1a): run this on the spec (put the student's full name in place of FULL NAME) and rewrite every real hit:
```bash
python3 - spec.json "FULL NAME" <<'PY'
import json, re, sys
s = json.load(open(sys.argv[1], encoding="utf8"))
name = [w for w in sys.argv[2].split() if len(w) > 2 and w.lower() not in ("bin", "binti", "a/l", "a/p")] if len(sys.argv) > 2 else []
words = ["the student", "the author", "the user", "the researcher", "pelajar ini", "penulis ini", "your", "you", "he", "she", "his", "her", "him",
         "here is", "below is", "certainly", "i hope", "as an ai", "feel free", "let me", "on behalf of", "ai note"] + name
rx = re.compile(r"\b(" + "|".join(map(re.escape, words)) + r")\b", re.I)
parts = [("Abstrak", s.get("abstrak", "")), ("Abstract", s.get("abstract", ""))]
for c in s.get("chapters", []) + s.get("appendices", []):
    for b in c.get("blocks", []):
        for t in [b.get("text", ""), b.get("caption", ""), b.get("lead", "")] + list(b.get("items", [])):
            parts.append((c["title"], t))
hits = [(where, m.group(0), t[max(0, m.start()-40):m.end()+40]) for where, t in parts for m in rx.finditer(t or "")]
for where, w, ctx in hits: print(f"[{where}] '{w}': …{ctx}…")
print(f"{len(hits)} possible third-person / addressing-the-reader / assistant-phrase hits – rewrite each in the student-author's voice (ignore genuine uses like 'Newton and his law').")
PY
```

## 12. Limits – tell the user when relevant
- Footnote-style referencing, Arabic/Jawi script, lists of cases/statutes, and the hard cover/spine are not generated by the builder: give the text and formatting instructions, or use the official .dotx path.
- Equations are typed as text; for complex mathematics advise inserting Word equations (Alt+=) in the final file and keeping the "…(2.1)" numbering at the right margin.
- Landscape table pages: the builder rotates the page; check the table head is on the bound (left) edge when printed.
- Faculty-specific FYP rules (cover colour, plagiarism limit, page limit, supervisor endorsement page) override where the user says so.

---

## Script 1 – build_gayaukm.py

```python
#!/usr/bin/env python3
"""Gaya UKM (2015) thesis/report builder -> .docx (+ optional PDF).

Usage:  python3 build_gayaukm.py spec.json out.docx [--pdf]

Two-pass: builds, renders with LibreOffice, reads real page numbers, then rebuilds
so CONTENTS / LIST OF TABLES / LIST OF ILLUSTRATIONS carry correct page numbers.
Inline markup in any text: *italic*  **bold**  ^superscript^  ~subscript~
"""
import json, re, sys, os, subprocess, tempfile, shutil
from docx import Document
from docx.shared import Pt, Mm, Twips
from docx.enum.text import WD_ALIGN_PARAGRAPH as AL, WD_LINE_SPACING, WD_TAB_ALIGNMENT, WD_BREAK
from docx.enum.section import WD_SECTION, WD_ORIENT
from docx.oxml.ns import qn
from docx.oxml import OxmlElement

FONT = "Times New Roman"
TEXT_W = Mm(210 - 38 - 25)          # usable width
L = {
 "en": dict(chapter="CHAPTER", decl="DECLARATION", ack="ACKNOWLEDGEMENTS", abstrak="ABSTRAK",
            abstract="ABSTRACT", toc="CONTENTS", lot="LIST OF TABLES", lof="LIST OF ILLUSTRATIONS",
            abbr="LIST OF ABBREVIATIONS", sym="LIST OF SYMBOLS", refs="REFERENCES", apps="APPENDICES",
            app="APPENDIX", table="Table", figure="Figure", page="Page", tno="Table No.", fno="Figure No.",
            source="Source", decl_text="I hereby declare that the work in this thesis is my own except for quotations and summaries which have been duly acknowledged.",
            contd="… to be continued", contn="… continuation"),
 "ms": dict(chapter="BAB", decl="PENGAKUAN", ack="PENGHARGAAN", abstrak="ABSTRAK", abstract="ABSTRACT",
            toc="KANDUNGAN", lot="SENARAI JADUAL", lof="SENARAI ILUSTRASI", abbr="SENARAI SINGKATAN",
            sym="SENARAI SIMBOL", refs="RUJUKAN", apps="LAMPIRAN", app="LAMPIRAN", table="Jadual",
            figure="Rajah", page="Halaman", tno="No. Jadual", fno="No. Rajah", source="Sumber",
            decl_text="Saya akui karya ini adalah hasil kerja saya sendiri kecuali nukilan dan ringkasan yang tiap-tiap satunya telah saya jelaskan sumbernya.",
            contd="… bersambung", contn="… sambungan"),
}
ROMAN = [(1000,"M"),(900,"CM"),(500,"D"),(400,"CD"),(100,"C"),(90,"XC"),(50,"L"),(40,"XL"),(10,"X"),(9,"IX"),(5,"V"),(4,"IV"),(1,"I")]
def roman(n):
    s=""
    for v,r in ROMAN:
        while n>=v: s+=r; n-=v
    return s

# ---------- low-level helpers ----------
def fmt(p, size=12, bold=False, caps=False, align=None, line=1.0, before=0, after=0,
        left=0, first=0, hanging=0, keep=False, right=0):
    pf=p.paragraph_format
    pf.line_spacing=line; pf.space_before=Pt(before); pf.space_after=Pt(after)
    pf.left_indent=Twips(left+hanging) if hanging else Twips(left)
    if hanging: pf.first_line_indent=Twips(-hanging)
    elif first: pf.first_line_indent=Twips(first)
    if right: pf.right_indent=Twips(right)
    pf.widow_control=True
    if keep: pf.keep_with_next=True
    if align is not None: p.alignment=align
    p._gfmt=(size,bold,caps)
    return p

TOK=re.compile(r"(\*\*.+?\*\*|\*.+?\*|\^.+?\^|~.+?~)")
def add_text(p, text, size=None, bold=None, caps=None, italic=False):
    size0,bold0,caps0=getattr(p,"_gfmt",(12,False,False))
    size=size or size0; bold=bold0 if bold is None else bold; caps=caps0 if caps is None else caps
    for part in TOK.split(text):
        if not part: continue
        r_b,r_i,r_sup,r_sub,t=bold,italic,False,False,part
        if part.startswith("**") and part.endswith("**") and len(part)>4: r_b,t=True,part[2:-2]
        elif part.startswith("*") and part.endswith("*") and len(part)>2: r_i,t=(not italic),part[1:-1]
        elif part.startswith("^") and part.endswith("^") and len(part)>2: r_sup,t=True,part[1:-1]
        elif part.startswith("~") and part.endswith("~") and len(part)>2: r_sub,t=True,part[1:-1]
        r=p.add_run(t); f=r.font; f.name=FONT; f.size=Pt(size); f.bold=r_b; f.italic=r_i
        f.all_caps=caps; f.superscript=r_sup; f.subscript=r_sub
        r._element.rPr.rFonts.set(qn("w:eastAsia"),FONT); r._element.rPr.rFonts.set(qn("w:cs"),FONT)
    return p

def tabs(p, stops):
    for pos,kind in stops:
        p.paragraph_format.tab_stops.add_tab_stop(Twips(pos), {"l":WD_TAB_ALIGNMENT.LEFT,"r":WD_TAB_ALIGNMENT.RIGHT,"c":WD_TAB_ALIGNMENT.CENTER}[kind])

def page_field(p, size=12):
    r=p.add_run(); r.font.name=FONT; r.font.size=Pt(size)
    for tag,txt in (("begin",None),(None," PAGE "),("separate",None),(None,"1"),("end",None)):
        if tag:
            e=OxmlElement("w:fldChar"); e.set(qn("w:fldCharType"),tag); r._element.append(e)
        else:
            e=OxmlElement("w:instrText" if txt==" PAGE " else "w:t"); e.set(qn("xml:space"),"preserve"); e.text=txt; r._element.append(e)

def set_pgnum(section, fmt_=None, start=None):
    sp=section._sectPr; pg=sp.find(qn("w:pgNumType"))
    if pg is None: pg=OxmlElement("w:pgNumType"); sp.append(pg)
    if fmt_: pg.set(qn("w:fmt"),fmt_)
    if start is not None: pg.set(qn("w:start"),str(start))
    elif pg.get(qn("w:start")) is not None: del pg.attrib[qn("w:start")]   # add_section copies the old restart

def clear(hf):
    for p in list(hf.paragraphs)[1:]: p._element.getparent().remove(p._element)
    p=hf.paragraphs[0]
    for r in list(p.runs): r._element.getparent().remove(r._element)
    return p

def setup_section(s, landscape=False):
    if landscape:
        s.orientation=WD_ORIENT.LANDSCAPE; s.page_width=Mm(297); s.page_height=Mm(210)
    else:
        s.orientation=WD_ORIENT.PORTRAIT; s.page_width=Mm(210); s.page_height=Mm(297)
    s.top_margin=Mm(30); s.bottom_margin=Mm(25); s.left_margin=Mm(38); s.right_margin=Mm(25)
    s.header_distance=Mm(15); s.footer_distance=Mm(12.7); s.gutter=0

# ---------- builder ----------
class Builder:
    def __init__(s, spec, pages=None):
        s.sp=spec; s.lang=spec.get("lang","en"); s.T=L[s.lang]; s.pages=pages or {}
        s.doc=Document(); s.anchors=[]; s.tables=[]; s.figures=[]; s.warn=[]
        st=s.doc.styles["Normal"]; st.font.name=FONT; st.font.size=Pt(12)
        st.element.rPr.rFonts.set(qn("w:eastAsia"),FONT)
        s.need_noindent=True

    def P(s, **kw):
        return fmt(s.doc.add_paragraph(), **kw)

    def anchor(s, key, text, level, kind="toc"):
        s.anchors.append(dict(key=key,text=text,level=level,kind=kind))
        return s.pages.get(key,"000")

    def new_section(s, landscape=False, restart=None, fmtn=None, first_blank=True):
        sec=s.doc.add_section(WD_SECTION.NEW_PAGE); setup_section(sec, landscape)
        sec.different_first_page_header_footer=first_blank
        sec.header.is_linked_to_previous=True; sec.footer.is_linked_to_previous=True
        sec.first_page_header.is_linked_to_previous=False; clear(sec.first_page_header)
        sec.first_page_footer.is_linked_to_previous=False; clear(sec.first_page_footer)
        set_pgnum(sec, fmtn, restart)
        return sec

    # ----- title page (one per language) -----
    def title_page(s, sec, lang):
        m=s.sp["meta"]; T=L[lang]
        sec.different_first_page_header_footer=True
        sec.header_distance=Mm(60); sec.footer_distance=Mm(40)
        title=m["title_ms"] if lang=="ms" else m["title"]
        h=clear(sec.first_page_header); fmt(h,align=AL.CENTER,caps=True)
        for i,line in enumerate(title.split("\n")):
            if i: h.add_run().add_break()
            add_text(h,line)
        f=clear(sec.first_page_footer); fmt(f,align=AL.CENTER,caps=True)
        fac=m.get("faculty_ms" if lang=="ms" else "faculty_en","");
        for i,line in enumerate([fac,"UNIVERSITI KEBANGSAAN MALAYSIA",m.get("campus","BANGI"),"",str(m["year"])]):
            if i: f.add_run().add_break()
            add_text(f,line)
        p=s.P(align=AL.CENTER,caps=True,before=150); add_text(p,m["name"])
        stmt=m["statement_ms" if lang=="ms" else "statement_en"]
        deg=m["degree_ms" if lang=="ms" else "degree_en"]
        p=s.P(align=AL.CENTER,caps=True,before=120)
        for i,line in enumerate(stmt.split("\n")+[deg]):
            if i: p.add_run().add_break()
            add_text(p,line)

    def front_title(s, text, key):
        p=s.P(align=AL.CENTER,bold=True,caps=True,size=12,after=24,keep=True)
        p.paragraph_format.page_break_before=True
        add_text(p,text); s.anchor(key,text,0,"front")

    def build(s):
        sp,T,m=s.sp,s.T,s.sp["meta"]
        sec0=s.doc.sections[0]; setup_section(sec0)
        clear(sec0.header); clear(sec0.footer); set_pgnum(sec0,"lowerRoman",1)
        # title pages: EN thesis -> EN + BM; BM thesis -> BM only
        langs=["en","ms"] if s.lang=="en" else ["ms"]
        s.title_page(sec0,langs[0])
        if len(langs)>1:
            sec=s.new_section(fmtn="lowerRoman"); s.title_page(sec,"ms")
        fs=s.new_section(fmtn="lowerRoman",first_blank=False)
        fs.header.is_linked_to_previous=False; h=clear(fs.header); fmt(h,align=AL.RIGHT); page_field(h)
        fs.footer.is_linked_to_previous=False; clear(fs.footer)
        # declaration
        p=s.P(align=AL.CENTER,bold=True,caps=True,before=0,after=24); add_text(p,T["decl"]); s.anchor("decl",T["decl"],0,"front")
        p=s.P(align=AL.JUSTIFY,after=48); add_text(p,m.get("declaration",T["decl_text"]))
        p=s.P(after=0); tabs(p,[(int(TEXT_W.twips),"r")]); add_text(p,f'{m.get("declaration_date","")}\t'); add_text(p,m["name"].upper())
        p=s.P(after=0); tabs(p,[(int(TEXT_W.twips),"r")]); add_text(p,f'\t{m.get("matric","")}')
        # acknowledgements
        if sp.get("acknowledgements"):
            s.front_title(T["ack"],"ack")
            for i,t in enumerate(sp["acknowledgements"]):
                p=s.P(align=AL.JUSTIFY,after=12,first=0 if i==0 else 720); add_text(p,t)
        # abstracts: EN thesis -> ABSTRAK (BM translation) then ABSTRACT; BM thesis -> ABSTRAK then ABSTRACT with EN title
        for key,label in (("abstrak",T["abstrak"]),("abstract",T["abstract"])):
            txt=sp.get(key,"")
            if s.lang=="ms" and key=="abstract":
                p=s.P(align=AL.CENTER,bold=True,caps=True,after=12); p.paragraph_format.page_break_before=True
                add_text(p,m["title"].replace("\n"," "))
                p=s.P(align=AL.CENTER,bold=True,caps=True,after=24); add_text(p,label); s.anchor(key,label,0,"front")
            else:
                s.front_title(label,key)
            p=s.P(align=AL.JUSTIFY); add_text(p,txt)
            n=len(re.findall(r"\w+",txt))
            if not 200<=n<=350: s.warn.append(f"{label}: {n} words (Gaya UKM: 200-350, one paragraph)")
        # contents (static, page numbers filled on pass 2)
        s.front_title(T["toc"],"toc")
        p=s.P(align=AL.RIGHT,bold=True,after=12); add_text(p,T["page"])
        s.toc_anchor=s.doc.add_paragraph()   # placeholder; filled in finalize
        # lists
        s.lot_anchor=s.lof_anchor=None
        if s._count("table"):
            s.front_title(T["lot"],"lot"); s.lot_anchor=s.doc.add_paragraph()
        if s._count("figure"):
            s.front_title(T["lof"],"lof"); s.lof_anchor=s.doc.add_paragraph()
        for key,lab in (("symbols",T["sym"]),("abbreviations",T["abbr"])):
            if sp.get(key):
                s.front_title(lab,key)
                for row in sorted(sp[key],key=lambda r:r[0].lower()):
                    p=s.P(after=6,hanging=1700); tabs(p,[(1700,"l"),(int(TEXT_W.twips),"r")])
                    add_text(p,"\t".join(row))
        # chapters
        for ci,ch in enumerate(sp["chapters"],1):
            s.new_section(fmtn="decimal",restart=1 if ci==1 else None)
            s.chapter(ci,ch)
        # references
        s.new_section(fmtn="decimal")
        p=s.P(align=AL.CENTER,bold=True,caps=True,after=24); add_text(p,T["refs"]); s.anchor("refs",T["refs"],0,"refs")
        refs=sp.get("references",[])
        def rkey(x):
            x=re.sub(r"[*^~]","",x).strip().lower()
            if x.startswith("al-quran"): return "0"          # Al-Quran is always listed first
            return re.sub(r"^(al-|el-)","",x)                   # Arabic article ignored when alphabetising
        for r in sorted(refs,key=rkey):
            p=s.P(align=AL.JUSTIFY,after=12,hanging=709); add_text(p,r)
        # appendices
        for ai,ap in enumerate(sp.get("appendices",[])):
            s.new_section(fmtn="decimal")
            letter=chr(65+ai)
            p=s.P(align=AL.CENTER,bold=True,caps=True,after=6); add_text(p,f'{T["app"]} {letter}')
            p=s.P(align=AL.CENTER,bold=True,after=24); add_text(p,ap["title"])
            s.anchor(f"app{letter}",f'{T["app"].title()} {letter}\t{ap["title"]}',9,"app")
            s.chap_no=letter; s.tcount=s.fcount=s.ecount=0; s.need_noindent=True
            for b in ap.get("blocks",[]): s.block(b)
        s.finalize()
        return s.doc

    def _count(s, t):
        n=0
        for c in s.sp["chapters"]+s.sp.get("appendices",[]):
            n+=sum(1 for b in c.get("blocks",[]) if b.get("type")==t)
        return n

    def chapter(s, ci, ch):
        T=s.T; s.chap_no=ci; s.h=[0,0,0,0]; s.tcount=s.fcount=s.ecount=0
        p=s.P(align=AL.CENTER,bold=True,size=11,before=57,line=1.5,keep=True)  # 30mm margin + 20mm = 50mm
        add_text(p,f'{T["chapter"]} {roman(ci)}',size=11)
        p.add_run().add_break(); p.add_run().add_break()
        add_text(p,ch["title"].upper(),size=11)
        p.paragraph_format.space_after=Pt(36)
        s.anchor(f"ch{ci}",f'{T["chapter"]} {roman(ci)}\t{ch["title"].upper()}',1,"chap")
        s.need_noindent=True
        for b in ch.get("blocks",[]): s.block(b)

    def heading(s, level, text):
        # level 2 -> 1.1 (CAPS), 3 -> 1.1.1, 4 -> a., 5 -> i.
        h=s.h; i=level-2
        h[i]+=1
        for j in range(i+1,4): h[j]=0
        c=s.chap_no
        num={0:f"{c}.{h[0]}",1:f"{c}.{h[0]}.{h[1]}",2:f"{chr(96+h[2])}.",3:f"{roman(h[3]).lower()}."}[i]
        p=s.P(bold=True,size=11,caps=(level==2),line=1.5,before=6,after=12,hanging=720,keep=True)
        tabs(p,[(720,"l")]); add_text(p,f"{num}\t{text}",size=11)
        if level<=3 and isinstance(c,int): s.anchor(f"h{c}.{h[0]}.{h[1]}",f"{num}\t{text}",level,"sec")
        s.need_noindent=True

    def para(s, text, style=None):
        first=0 if s.need_noindent else 720
        p=s.P(align=AL.JUSTIFY,line=1.5,after=12,first=first); add_text(p,text); s.need_noindent=False

    def block(s, b):
        t=b.get("type","p")
        if t in ("h2","h3","h4","h5"): return s.heading(int(t[1]),b["text"])
        if t=="p": return s.para(b["text"])
        if t=="list":
            st=b.get("style","alpha")
            for k,it in enumerate(b["items"],1):
                lab={"number":f"{k}.","alpha":f"{chr(96+k)}.","roman":f"{roman(k).lower()}.","bullet":"•"}[st]
                p=s.P(align=AL.JUSTIFY,line=1.5,after=6,left=720,hanging=567); tabs(p,[(1287,"l")])
                add_text(p,f"{lab}\t{it}")
            s.need_noindent=False; return
        if t=="quote":   # >40 words: separate, indented, no quotation marks; foreign language -> italic
            if b.get("lead"): s.para(b["lead"])
            p=s.P(align=AL.JUSTIFY,line=1.5,before=6,after=12,left=720); add_text(p,b["text"],italic=b.get("foreign",False))
            return
        if t=="equation":
            s.ecount+=1; p=s.P(after=12,before=6,line=1.5)
            tabs(p,[(int(TEXT_W.twips/2),"c"),(int(TEXT_W.twips),"r")])
            add_text(p,f'\t{b["text"]}\t…({s.chap_no}.{s.ecount})'); return
        if t=="table": return s.table(b)
        if t=="figure": return s.figure(b)
        if t=="pagebreak": s.doc.add_paragraph().add_run().add_break(WD_BREAK.PAGE); return
        raise ValueError(f"unknown block type {t}")

    def caption(s, label, title, above):
        p=s.P(size=10,after=6 if above else 6,before=12 if above else 6,hanging=1134,keep=above,align=AL.LEFT)
        tabs(p,[(1134,"l")]); add_text(p,f"{label}\t{title}",size=10)
        if len(label)+len(title)<85:   # short caption -> centred, as in sample P1/Q1
            p.alignment=AL.CENTER; p.paragraph_format.first_line_indent=0; p.paragraph_format.left_indent=0
            p.runs[0].text=p.runs[0].text.replace("\t","   ")
        return p

    def table(s, b):
        T=s.T; s.tcount+=1; lab=f'{T["table"]} {s.chap_no}.{s.tcount}'
        if b.get("landscape"): s.new_section(landscape=True,first_blank=False)
        s.caption(lab,b["caption"],True)
        rows=[b["header"]]+b["rows"]; tb=s.doc.add_table(rows=len(rows),cols=len(b["header"]))
        tb.alignment=1
        # booktabs-style lines: top, under header, bottom (as in Gaya UKM samples)
        tbl=tb._tbl; pr=tbl.tblPr; bd=OxmlElement("w:tblBorders")
        for side in ("top","bottom"):
            e=OxmlElement(f"w:{side}"); e.set(qn("w:val"),"single"); e.set(qn("w:sz"),"8"); bd.append(e)
        pr.append(bd)
        for ri,row in enumerate(rows):
            for cj,val in enumerate(row):
                cell=tb.cell(ri,cj); p=cell.paragraphs[0]
                fmt(p,size=10,bold=(ri==0),align=AL.LEFT if cj==0 else AL.CENTER)
                add_text(p,str(val),size=10)
                if ri==0:
                    tcPr=cell._tc.get_or_add_tcPr(); tb_=OxmlElement("w:tcBorders"); e=OxmlElement("w:bottom")
                    e.set(qn("w:val"),"single"); e.set(qn("w:sz"),"6"); tb_.append(e); tcPr.append(tb_)
            if ri==0:
                trPr=tb.rows[0]._tr.get_or_add_trPr(); e=OxmlElement("w:tblHeader"); trPr.append(e)  # repeats header on continued pages
        if b.get("source"):
            p=s.P(size=10,align=AL.CENTER,before=6,after=12); add_text(p,f'{T["source"]}: {b["source"]}',size=10)
        else: s.P(after=6)
        s.tables.append((lab,b["caption"],f"t{s.chap_no}.{s.tcount}")); s.anchor(f"t{s.chap_no}.{s.tcount}",b["caption"],0,"lot")
        if b.get("landscape"): s.new_section(first_blank=False)
        s.need_noindent=False

    def figure(s, b):
        T=s.T; s.fcount+=1; lab=f'{T["figure"]} {s.chap_no}.{s.fcount}'
        p=s.P(align=AL.CENTER,before=12,after=6,keep=True)
        if b.get("path") and os.path.exists(b["path"]):
            p.add_run().add_picture(b["path"],width=Mm(b.get("width_mm",120)))
        else:
            add_text(p,f'[{b.get("path","figure")} — insert figure here]'); s.warn.append(f"{lab}: image not found")
        s.caption(lab,b["caption"],False)
        if b.get("source"):
            p=s.P(size=10,align=AL.CENTER,after=12); add_text(p,f'{T["source"]}: {b["source"]}',size=10)
        s.figures.append((lab,b["caption"],f"f{s.chap_no}.{s.fcount}")); s.anchor(f"f{s.chap_no}.{s.fcount}",b["caption"],0,"lof")
        s.need_noindent=False

    # ----- static TOC / lists -----
    def _insert_before(s, anchor, paras):
        for p in paras: anchor._p.addprevious(p._p)
        anchor._p.getparent().remove(anchor._p)

    def finalize(s):
        W=int(TEXT_W.twips); pg=lambda k: s.pages.get(k,"000"); out=[]
        def mk(text,key,left=0,hang=0,bold=False,caps=False,before=0,after=6,stops=()):
            p=fmt(s.doc.add_paragraph(),bold=bold,caps=caps,before=before,after=after,left=left,hanging=hang,right=567)
            tabs(p,list(stops)+[(W,"r")]); add_text(p,f"{text}\t"); add_text(p,pg(key),bold=False,caps=False); out.append(p); return p
        for a in s.anchors:
            k,lv,kind=a["key"],a["level"],a["kind"]
            if kind=="front" and k!="decl" or k=="decl": mk(a["text"],k,bold=True,caps=True,after=2)
            elif kind=="chap":
                p=fmt(s.doc.add_paragraph(),bold=True,caps=True,before=14,after=6,hanging=1843,keep=True)
                tabs(p,[(1843,"l")]); add_text(p,a["text"]); out.append(p)
            elif kind=="sec" and lv==2: mk(a["text"],k,hang=1843,stops=[(1843,"l")])
            elif kind=="sec" and lv==3: mk(a["text"],k,left=1843,hang=851,stops=[(2694,"l")])
            elif kind=="refs": mk(a["text"],k,bold=True,caps=True,before=14)
            elif kind=="app":
                if k=="appA":
                    p=fmt(s.doc.add_paragraph(),bold=True,caps=True,before=14,after=6); add_text(p,s.T["apps"]); out.append(p)
                mk(a["text"],k,hang=1843,stops=[(1843,"l")])
        s._insert_before(s.toc_anchor,out)
        for anc,items,head in ((s.lot_anchor,s.tables,s.T["tno"]),(s.lof_anchor,s.figures,s.T["fno"])):
            if anc is None: continue
            ps=[]; p=fmt(s.doc.add_paragraph(),bold=True,after=12); tabs(p,[(W,"r")]); add_text(p,f'{head}\t{s.T["page"]}'); ps.append(p)
            for lab,cap,key in items:
                p=fmt(s.doc.add_paragraph(),after=10,hanging=1418,right=567); tabs(p,[(1418,"l"),(W,"r")])
                add_text(p,f"{lab}\t{cap}\t{pg(key)}"); ps.append(p)
            s._insert_before(anc,ps)

# ---------- page discovery (LibreOffice render) ----------
def render_pdf(docx, outdir):
    subprocess.run(["soffice","--headless","--convert-to","pdf","--outdir",outdir,docx],stdout=subprocess.DEVNULL,stderr=subprocess.DEVNULL,timeout=300)
    return os.path.join(outdir,os.path.splitext(os.path.basename(docx))[0]+".pdf")

def norm(t): return re.sub(r"[^0-9a-z]","",re.sub(r"[*^~]","",t).lower())

def discover(pdf, anchors, lang):
    txt=subprocess.run(["pdftotext","-layout",pdf,"-"],capture_output=True,text=True).stdout.split("\f")
    pages=[norm(t) for t in txt]
    first_body=None; res={}; cur=0
    for a in anchors:
        k=a["key"]
        if a["kind"]=="chap":
            needle=norm(a["text"].split("\t")[0])+norm(a["text"].split("\t")[1])[:30]
        elif a["kind"] in("sec",):
            num,tt=a["text"].split("\t"); needle=norm(num)+norm(tt)[:30]
        elif a["kind"]=="app": needle=norm(L[lang]["app"]+a["text"].split("\t")[0][-1])+norm(a["text"].split("\t")[1])[:25]
        elif a["kind"] in ("lot","lof"):
            needle=norm(a["text"])[:30]
        else: needle=norm(a["text"])
        start=cur if a["kind"] not in ("lot","lof") else (first_body or 0)
        for i in range(start,len(pages)):
            if needle and needle in pages[i]:
                if a["kind"] in("lot","lof"): res[k]=i
                else: res[k]=i; cur=i+1 if a["kind"]=="front" else i
                if a["kind"]=="chap" and first_body is None: first_body=i
                break
    out={}
    for k,i in res.items():
        out[k]=str(i-first_body+1) if first_body is not None and i>=first_body else roman(i+1).lower()
    return out

def main():
    spec=json.load(open(sys.argv[1],encoding="utf8")); out=sys.argv[2]
    tmp=tempfile.mkdtemp()
    b=Builder(spec); b.build(); p1=os.path.join(tmp,"pass1.docx"); b.doc.save(p1)
    pages={}
    if shutil.which("soffice"):
        pages=discover(render_pdf(p1,tmp),b.anchors,b.lang)
    b2=Builder(spec,pages); b2.build(); b2.doc.save(out)
    for w in b2.warn: print("WARNING:",w)
    missing=[a["key"] for a in b2.anchors if a["key"] not in pages]
    if missing: print("WARNING: page not found for",missing[:10])
    if "--pdf" in sys.argv:
        pdf=render_pdf(out,os.path.dirname(os.path.abspath(out))); print("PDF:",pdf)
    print("DOCX:",out)

if __name__=="__main__": main()
```

## Script 2 – overlap_check.py

```python
#!/usr/bin/env python3
"""Flag verbatim overlap between a draft and the sources it drew on.
Usage: python3 overlap_check.py draft.(txt|docx|json) source1.(pdf|txt|docx) [source2 ...] [--n 8]
Reports every run of >= n identical consecutive words (default 8) shared with a source,
plus the share of draft words covered. Fix each hit: quote + cite it, or re-express the idea
in your own structure and cite. This approximates, not replaces, Turnitin."""
import sys, re, json, subprocess
def text_of(path):
    if path.endswith(".pdf"): return subprocess.run(["pdftotext",path,"-"],capture_output=True,text=True).stdout
    if path.endswith(".docx"):
        import docx; return "\n".join(p.text for p in docx.Document(path).paragraphs)
    if path.endswith(".json"):
        s=json.load(open(path,encoding="utf8")); out=[s.get("abstract",""),s.get("abstrak","")]
        for c in s.get("chapters",[])+s.get("appendices",[]):
            out+= [b.get("text","") for b in c.get("blocks",[])]
        return "\n".join(out)
    return open(path,encoding="utf8",errors="ignore").read()
words=lambda t: re.findall(r"[a-z0-9]+",t.lower())
args=[a for a in sys.argv[1:] if not a.startswith("--")]
n=int(sys.argv[sys.argv.index("--n")+1]) if "--n" in sys.argv else 8
if "--n" in sys.argv: args.remove(str(n))
draft=words(text_of(args[0])); covered=set()
for src in args[1:]:
    sw=words(text_of(src)); grams={tuple(sw[i:i+n]) for i in range(len(sw)-n+1)}
    i=0
    while i<=len(draft)-n:
        if tuple(draft[i:i+n]) in grams:
            j=i+n
            while j<len(draft) and tuple(draft[j-n+1:j+1]) in grams: j+=1
            print(f"[{src}] {j-i} words: \"{' '.join(draft[i:j])}\"")
            covered.update(range(i,j)); i=j
        else: i+=1
pct=100*len(covered)/max(1,len(draft))
print(f"\nDraft words: {len(draft)}  verbatim-overlap: {pct:.1f}%  (target: only properly quoted text should appear here)")
```