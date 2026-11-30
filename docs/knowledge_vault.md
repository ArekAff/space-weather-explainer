# Knowledge vault: how agents look things up and keep it current

Arek keeps an Obsidian vault with the project's knowledge, built with the claude-obsidian plugin (decision
2026-11-30). This file says when agents use it and how to add new knowledge to it. The rule itself is in the root
`CLAUDE.md` ("How to work here").

## Where it is and what it holds

- Path: `C:\Users\areka\OneDrive\Pulpit\magisterka_wiki` (WSL: `/mnt/c/Users/areka/OneDrive/Pulpit/magisterka_wiki`).
  Outside the repo and not a git repository.
- Content (snapshot of 2026-11-30): the project docs and decisions, `knowledge/findings/`, the sources index and
  notes with one page per paper (`wiki/sources/papers/<key>.md`), the full text of all 67 PDFs, the advisor
  correspondence and the thesis table of contents. Navigation starts at `wiki/index.md`, `wiki/hot.md` (recent
  context) and `wiki/concepts/Literature map.md`. Evidence is tracked in `wiki/meta/ledgers/` (sources and claims).
- **Private.** It holds advisor e-mails, thesis material and copyrighted PDFs: never publish it, push it or copy its
  content into a tracked file (the same rules as `knowledge/advisor/` and `thesis/`).
- **Not an input of the platform.** It contains answer-key material (event-set rules, case studies of evaluated
  events). It must never become the RAG corpus or be read by `code/`.

## Looking something up

When a task needs what the project already knows (a decision, a design rule, a paper, a finding, what the advisor
asked for), ask the vault first instead of reading through `knowledge/` and `docs/` file by file:

- Use the skill `claude-obsidian:wiki-query` with the question (read-only; it answers from the vault pages and cites
  them). For a passage search over the full text of the papers, `claude-obsidian:wiki-retrieve` builds a local index
  first (untested in this project).
- Select the vault explicitly (`--vault` with the path above, or `CLAUDE_OBSIDIAN_VAULT`); never use the plugin folder.
- Then open the repo file the answer points to before acting on it. The repo is the source of truth for anything
  that changes: code, data, the event set, and any document edited after the vault's last ingest (see `wiki/log.md`).
  If the vault and the repo disagree, the repo wins; say so and include the file in the next ingest.
- Before a number goes into the thesis, check it in the PDF and note the page (paper pages say what was checked).

## Adding new knowledge (an indexing session)

New knowledge = a new or changed file in `knowledge/findings/`, `knowledge/sources/` (PDF, index row or notes),
`knowledge/advisor/`, `thesis/`, `docs/decisions.md`, `docs/open_questions.md` or another design document.

1. At the end of a task that added new knowledge, run the vault ingest as its own step after the task is done. If the
   session is long, tell Arek to start a new session with: "Ingest the new knowledge since <date> into the vault
   (docs/knowledge_vault.md)".
2. Find what is new: compare the repo files with the snapshot recorded in `wiki/log.md` and the source ledger titles
   (each records the repo path and snapshot date).
3. Follow the skill `claude-obsidian:wiki-ingest`. Copy the new files into the vault's `inbox/<batch>/`, freeze them
   with `capture apply` (dry run first), draft or update pages, and build one ingest bundle with both ledgers, the
   index (or the Literature map for papers), `wiki/log.md` and `wiki/hot.md`.
4. Run `workflow inspect`, show Arek the preview (inputs, changed pages, claims, contradictions, skipped items) and
   apply only with the approval hash he accepts. Never edit vault files with the editor tools.
5. Delete the `inbox/<batch>/` copies only after checking that each file has an identical copy in `.raw/captured/`.

## Practical notes (tested 2026-11-30)

- Vault writes work only under WSL (distro `Ubuntu`); native Windows is refused with `UNSUPPORTED_PLATFORM`.
  `/etc/wsl.conf` needs `[automount] options = "metadata"`, otherwise applies fail with `RESULT_DRIFT`. Run every dry
  run in WSL too: approval hashes bind the filesystem.
- Quoting bash through PowerShell into `wsl.exe` breaks; put commands in a `.sh` file and run
  `wsl.exe -d Ubuntu -- bash <file>`. From Git Bash, set `MSYS_NO_PATHCONV=1`.
- `capture` accepts single files (not folders) and not `.pptx` or `.xlsx`: store a labelled text extraction instead.
- PDFs: extract text with `pdftotext` (Git for Windows). Its output can contain surrogate pairs for math symbols,
  which the capture refuses as non-UTF-8: re-encode pairs and replace unpaired ones with U+FFFD before capture. Check
  that the paper's index title occurs in its text. For large batches pass `--max-total-bytes` and `--max-file-bytes`.
- Index links must be path-qualified (`[[wiki/concepts/X|X]]`); claim anchors must match a heading on the page.
- Repo documents share the independence key `space-weather-explainer-repo`; each paper has its own (`paper:<key>`).
