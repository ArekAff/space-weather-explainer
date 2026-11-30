# A private Obsidian vault now holds the project knowledge, and claims from the literature notes were checked against the papers' full text

- Date: 2026-11-30
- Found by: agent (Claude), while building an Obsidian knowledge vault from the repository with the claude-obsidian
  plugin, on Arek's request
- Status: current

## What was checked and how

- Built a vault at `C:\Users\areka\OneDrive\Pulpit\magisterka_wiki` (outside the repo, not a git repository) from
  the project docs, `knowledge/`, `knowledge/advisor/`, `thesis/` and all 67 PDFs in `knowledge/sources/`. Files were
  copied into the vault's `inbox/` and frozen by SHA-256; the repo was only read.
- Text of every PDF was extracted with `pdftotext` (Git for Windows). Each paper's index title was searched in its
  own text to confirm the right file.
- Numbers and statements used in the finding notes of 2026-11-15 to 2026-11-18 were searched in the extracted full
  text. Page numbers were not recorded.

## Result

- All 67 PDFs match their index rows. `griffin2025` is the Space Weather Workshop 2025 abstract page and prints no
  title (the index title comes from the file name).
- Confirmed in the full text: Starlink 38 of 49 (`fang2022`, `dang2022`; `baruah2024`: 11 of 49 survived, space
  weather "alone was not responsible"); PPP up to 70 m (`younas2025`); `nykiel2024` zone maxima 23.06 m (60–75°N) and
  0.42 m (45–60°N); `poniatowski2020` mean RMS 0.37 / 0.26 / 0.58 m; `jacobsen2025` service unavailable for TM04 for
  37 h; `horne2021` SKYNET 4E and "no major increase in electron flux"; `lee2018` factor 79 (18 March) and 1,203
  (19 March); `green2017` 20 % of >2300 anomalies (secondary, Wade 2012) and about one million dollars per review
  board; `lohmeyer2013` 26 anomalies; `berger2023` over 2,500 objects lost in 1989; `temmer2021` CC BY 4.0;
  `vallis2026` Figure 3 is 12 November 2025 (TEST storm B108).
- Confirmed absences: `parker2024` has no statement about a two-day restart of collision avoidance (the survey
  `swag2024survey` has "at least 2 days"); neither the survey nor `griffin2025` contains "RTK" or "downtime" (event
  B080); the NOAA scales page uses "drag" only at G2 and G3.
- `griffin2025`: losses USD 12,000–17,000 per farm and USD 53 M–1.29 bn across 12 Midwestern states; an initial
  estimate of USD 500 M is mentioned.
- Not confirmed: the mapping of the `krauss2024` Table 1 decay values (6.5, 4.0, 9.0, 15.0 m) to B049, B054, B055 and
  B067 (the table flattens in the extracted text); `sun2025` "worst days 1 and 9 May" and `jacobsen2016` "RTK fails at
  the highest ROTI" were not found with the phrasings searched (untested, not refuted).
- Tooling: the plugin writes only under WSL (Ubuntu) with the `metadata` mount option; Git Bash `pdftotext` emits
  surrogate pairs for math symbols in some papers (fixed before freezing).

## What it means for the project

- No decision follows; nothing was added to `docs/decisions.md`. The event set was not changed.
- The vault holds the advisor correspondence, the thesis material and the article PDFs, so it is private like
  `knowledge/advisor/` and `thesis/`: never publish it or put it under a public git remote.
- The vault is a reading and writing aid for Arek, not part of the platform: it must not be used as the RAG corpus,
  because it contains answer-key material (case studies of evaluated events, the event-set rules).
