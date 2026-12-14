# Yeobaek · PPT Translator User Guide (v1.6.0)

> Windows 10 / 11 64-bit. Interface languages: 中文 / English / 한국어.
> This guide is rewritten for the current `feature/v1.6.0` interface; old release-note history is no longer included.

This tool translates Korean / English (and other languages) into Simplified Chinese (target configurable) for
PowerPoint, PDF, Word and Hangul (HWP / HWPX) files, and writes new output files. **Your input files are not
modified unless you enable "move originals into translated".**

Feedback / issues: **https://github.com/Sanshui258/PPT-Translator-Releases/issues**

---

## 1. Highlights in v1.6.0

- **Sample tutorial + interface tour + local demo**: try all built-in samples without an API key or Base URL, offline.
- **Glossary**: groups, TSV import/export, candidate term extraction from input files.
- **Advanced mode as a second page**: a 5-step wizard with rules, per-level fonts (Heading 1/2/3 and Body each with font, size, bold) and live preview; step 2 precomputes box positions in the background, step 5 finalizes terms and reuses those values.
- **Documents**: Word (`.docx` / `.doc`) and Hangul (`.hwpx` / `.hwp`) are replaced in place, preserving formatting.
- **Try one page + pre-run cost estimate**: see results with very few calls before translating everything.
- **No console window**: source builds use `start_gui.vbs` / `start_gui.bat`; only the CLI build keeps a console.

---

## 2. Launch & installation

### Packaged build

- Installer: run `PPT_Translator_Setup_*.exe`, then launch from Start menu / desktop.
- Portable: unzip and double-click `PPT_Translator.exe`.
- CLI: `PPT_Translator_CLI.exe` for batch / automation.

The packaged GUI has no console. Upgrades keep `.env`, `cache/`, `reports/`, `logs/`, `input/`, `output/` and other personal data.

### Source build (Windows + Python)

- Recommended: double-click `start_gui.vbs` (fully hidden console).
- Or `start_gui.bat` (now uses `pythonw`; no lingering black console).
- Or run `python main.py --gui` in your own terminal (that terminal stays open by design).
- If PySide6 is unavailable, the app falls back to the legacy Tkinter UI; set `GUI_BACKEND=qt|tk|auto` to force a backend.

### Input formats & local requirements

| Input | Handling | Needs installed |
|---|---|---|
| `.pptx` | Hybrid (text first, auto vision when no editable text) / pure vision; optional in-place replace | PowerPoint for rendering, HoG and vision |
| `.ppt` | Converted to `.pptx` via PowerPoint first | PowerPoint |
| `.pdf` | Text layer written back per line; scans use vision; output `.pptx` | No Office; rendering uses built-in pypdfium2 |
| `.docx` | Word in-place replace (no Word needed) | Nothing |
| `.doc` | Converted by Word to `.docx`, processed, converted back | Word |
| `.hwpx` | Hangul in-place replace (no Hangul needed) | Nothing |
| `.hwp` | Converted by Hangul to `.hwpx`, processed, converted back | Hangul |

`.xls` / `.xlsx` / `.wps` / `.txt` / `.csv` / `.md` / `.rtf` etc. are skipped with a log notice and do not abort the batch.

---

## 3. Interface map (five steps)

The top bar shows: **① pick task → ② pick folders → ③ engine & key → ④ check language/fonts → ⑤ start**.

### Top bar

- **Try a sample**: opens automatically on first launch; inside you can load samples or start the **Interface tour**.
- **Advanced**: opens the second page — the 5-step wizard (rules, per-level fonts, pre-layout, terms).
- **Glossary**: enable/disable a glossary group, manage groups, extract candidate terms.
- **Theme**: Light / Dark.
- **Language**: 中文 / English / 한국어.

### Left: task, folders, model

**① Translation task** (one of three):

- **Word / 한글 documents**: `.docx` / `.doc` / `.hwpx` / `.hwp`; in-place, no layout.
- **PDF translation**: `.pdf`; text layer or scanned; outputs `.pptx`.
- **PPT translation**: `.pptx` / `.ppt`; hybrid or pure vision.

**② Target folders**: input (files to translate) and output (results); Browse / Open buttons. Unsupported files in the input folder are listed in the log. Dropping files into the window switches the task automatically.

**③ Engine & model**:

- **Engine**: `LLM API (recommended)`, `Google web translation`, `MyMemory web translation`.
- **Call the API for real**: checked = real model calls; unchecked = local test mode (offline, no API usage). Local test mode does not translate ordinary files; only the built-in local demo translates sample text.
- **Provider / Get key**: built-in provider rules auto-detect and normalize Base URLs.
- **Base URL / model name**; **Get models** fetches the list (vision models carry a `[V]` mark); **Test connection** checks the endpoint/key/model; **API key** is stored locally in `.env` (optionally remembered in `model_api/key_memory.json`).

**Processing mode (PPT task only)**:

- **Hybrid (text first, auto vision when missing)**: editable text uses text mode; image-only slides switch to vision.
- **Pure vision**: every page is rendered and read by a multimodal model (e.g. qwen-vl / gemini). Web engines cannot do vision.

**PDF task** also has **This PDF is a scan**: off = use the text layer; on = read every page as an image (needs a multimodal model).

**Word / Hangul task** also has:
- Document font size: keep / fixed / ratio;
- Translate images in the document: whether embedded images are also sent to a multimodal model.

### Right: language, style, layout, options

- **④ Translation language**: first/second source languages and target language. Default Korean + English → Simplified Chinese; all are editable.
- **Translation font & style**: font, size (pt), text color, color picker. Shared by all paths. Empty font = automatic by target language (Chinese → SimSun, English → SimHei, Korean → Malgun Gothic).
- **Font size strategy**: `fixed` (default 12pt) / `ratio` (source size × 7/16 with a configured floor).
- **Layout fineness (PPT only)**: 1/6 coarse, 1/8 standard, **1/10 fine (default)**, 1/12 extra fine. Finer blocks keep translations closer to the original.
- **Options**:
  - **Replace text in place (original to notes)**: PPT hybrid only; writes translations into the original text boxes and puts originals in slide notes; tables stay as-is.
  - **Move originals into translated after success**: on by default; originals move to `<input>/translated/`.
  - **Open output folder when done**: optional.
- **Context stats (API calls)**, **Run log** (Clear log available).

### Bottom action bar

**Start**; **Try one page** (first file, densest page, prints a cost estimate; PPT/PDF only); **Stop**; **Save settings**;
progress/status; **History**; **Open output folder**; **User guide** (opens this manual PDF).

---

## 4. First run: samples, interface tour, local demo

### Sample tutorial

Top-bar "Try a sample" shows six cards:

| Sample | Contents | Auto-set after loading |
|---|---|---|
| ① PPT hybrid | 3 Korean/English slides + a table | PPT / Hybrid |
| ② PPT in-place | Same file | PPT / Hybrid + in-place |
| ③ PPT pure vision | Image-only slides | PPT / Vision |
| ④ PDF text layer | English text-layer PDF | PDF / not a scan |
| ⑤ PDF scan | Two image-only pages | PDF / scan |
| ⑥ Word document | Korean/English paragraphs + table | Word / Hangul documents |

"Load sample" copies the file to `<input>/_tutorial/<sample>/` and sets task, mode, in-place/scan options.
"Open output folder when done" is turned off so the guided spotlight walks you through **Start** and then **Open output folder**.

### No API key / Base URL?

When the app detects API engine + missing key / Base URL / model, it automatically enters **local demo mode**:

- Unchecks "Call the API for real"; offline, no API usage.
- Sample text translations come from `samples/demo_translations.json`.
- Vision/scan samples use the built-in results and boxes in `samples/demo_vision.json`, so PPT pure vision and scanned PDF also work offline.
- The log and top banner explain that local demo mode is active.

> The local demo only covers built-in sample sentences. Other files in local test/demo mode use the source text as the "translation" to validate layout — they are not really translated. For real translation, fill Base URL / API key / model, then check "Call the API for real" again.

### Interface tour (7 steps)

The sample dialog's bottom **Interface tour** button dims the whole window and leaves a rounded spotlight cutout.
The spotlight animates smoothly between targets; the callout card has an arrow, progress (1 / 7), Back / Next / Skip.
It walks through: top tools → task → input/output folders → engine & model → language & fonts → Start → results.
Theme colors follow Light / Dark.

After loading a sample, single-step spotlights highlight **Start** and then **Open output folder**.

---

## 5. Models & API setup

### Three concepts

- **API key**: a secret from your model provider used to identify and bill calls.
- **Base URL**: the provider's API endpoint; the app detects the provider from it and normalizes common paths.
- **Model name**: the model to call, e.g. `qwen3.8-flash` (text) or `qwen3-vl-plus` (vision).

### Recommended setup

1. Engine → "LLM API (recommended)".
2. Pick a provider you already use, or enter its official Base URL.
3. "Get key" opens the provider console (or paste manually).
4. Enter the API key → "Get models" → pick a model.
5. "Test connection"; success → Save settings.
6. For image slides / scanned PDFs / document images, choose a model with vision support.

> **Do not use coding-plan endpoints**: many programming subscriptions (Zhipu, Kimi, etc.) forbid third-party tool calls and may reject or violate terms. Use pay-as-you-go API keys.

### Engines

- **LLM API**: full quality, glossary, vision, document images and context compaction.
- **Google / MyMemory web translation**: no key needed; emergency use only. No vision, no scans, no document images, lower quality/terminology consistency. Pure vision and related options are disabled when selected.
- **Local demo/test**: tutorial auto-demo; also via unchecking "Call the API for real" or ticking local demo in Advanced step 3. It does not translate ordinary files.

### Providers & models

- 47 built-in provider rules (Mindlogic, DeepSeek, Zhipu GLM, Alibaba DashScope, Kimi, OpenAI, Anthropic, plus many international and Korean providers). OpenAI-compatible and Claude Messages APIs supported; see `docs/PROVIDERS.md` for the list and official links.
- `[V]` in the model list marks vision models; `AI_API_DIALECT` can force `auto / openai / anthropic`.
- Failures show targeted advice for 401 / 403 / 404 / 429 / 413 / timeouts.

---

## 6. Translation, layout & output

### Three paths

- **PPT hybrid/text**: extract editable text boxes (including groups, SmartArt, chart titles/legends/axes, table cells) → translate → place near the original without covering it. Table cells are written back in place (no floating boxes).
- **PPT / PDF vision**: render pages → multimodal model extracts text and positions → place translations around recognized positions/blank blocks. PPT needs PowerPoint; PDF uses built-in rendering.
- **Word / Hangul**: paragraph-level in-place replacement; no layout/rendering; original fonts, images, tables, headers/footers are preserved. Paragraphs grow naturally when translations are longer.

### Outputs

- PPT / PDF: `<name>_zh.pptx` (PDF becomes a PPTX with page backgrounds).
- Word / Hangul: same format as input (`.docx → .docx`, `.hwp → .hwp`, etc.).
- Name conflicts: dialog lets you Overwrite / Rename (add a number) / Cancel; `OUTPUT_CONFLICT_POLICY` sets the default.
- Also typically `<name>_zh_review.html` (review report) and `reports/processing_report.json` (results, warnings, cache and token stats).
- Inputs stay unless "Move originals into translated" is enabled; then they move to `<input>/translated/`.

### Fonts, size & color

- Default font by target language: Chinese → SimSun, English → SimHei, Korean → Malgun Gothic; 12pt, bold.
- Size strategy: fixed or source × 7/16 with floor.
- Color/highlight configurable (`TRANSLATION_*`).
- In-place keeps original size by default (`INPLACE_FONT_SIZE_MODE=keep`); documents keep original size by default (`DOC_FONT_SIZE_MODE=keep`).

### Try one page & cost estimate

- "Try one page" uses the first file, picks the page with the most text, prints an estimate of calls/tokens, then runs it.
- PPT / PDF only; Word/Hangul disables the button.
- CLI `--dry-run` checks configuration without API calls; `--mock` validates layout locally.

### Cache & re-translation

- Translation memory is keyed by source text, model, glossary hash, etc.; repeated content is not billed again.
- CLI `--force` re-translates; cache hits appear in logs.
- Changing glossary group changes the glossary hash and re-translates affected sentences.
- Context stats show calls, input/output tokens, max prompt; batches are split automatically when over budget.

---

## 7. Glossary & candidate terms

### Top-bar Glossary menu

- No glossary / choose a group: writes the active group to `.env` `GLOSSARY_GROUP`.
- Manage glossary: opens the DeepL-style two-column editor.
- Extract candidate terms: finds repeated words/phrases in input files and writes `<output>/glossary_candidates.tsv` (no translation, no API).

### Glossary dialog

- Create groups, add/delete rows, edit source/target.
- Import/export TSV (three columns: source, target, count; two-column files also accepted).
- Saving validates empty translations etc.
- Priority: personal/group terms over the built-in base; `glossary/` is not committed to Git.

### Using terms

- Matching terms are injected into prompts and included in cache keys; most reliable on LLM API and document text paths.
- Web engines have limited glossary support; use the API engine for serious jobs.
- Advanced step 5 can list terms found in the document, re-extract candidates, edit translations, update the glossary, then re-layout with precomputed boxes.
- CLI: `--suggest-glossary`, `--term-min-count`, `--import-glossary`, `--glossary-group`; `.env`: `GLOSSARY_GROUP`, `GLOSSARY_SUGGEST=1`.

---

## 8. Advanced mode (second page, 5 steps)

Top-bar "Advanced" opens a separate second page; "Back to main" returns. A vertical step bar is on the left and **only the current step is shown**; Next stays locked until the previous step is complete.

1. **Read & extract**: choose a file (supported formats from the input folder), preview extracted elements, choose translation mode / PDF scan / in-place, and a preset glossary.
2. **Style & pre-layout**: edit filter rules and per-level fonts in the foreground while box positions are precomputed in the background:
   - Rules match top to bottom; actions: **Heading 1 / Heading 2 / Heading 3 / Skip / Body**;
   - Fonts for **Heading 1 / Heading 2 / Heading 3 / Body** each have font, size and bold, with live preview;
   - Load `.ttf` / `.ttc` / `.otf` fonts; import/export `advanced_profile.json`;
   - Precompute progress appears at the top; **in-place, Word/Hangul documents, pure vision/scans** are clearly marked and skipped;
   - Next is disabled while precomputing, but style editing remains available.
3. **Pick model**: Base URL / API key / model; local demo option; "Get models".
4. **Translate**: background run with live log; Next unlocks only after success.
5. **Confirm terms & layout**: lists terms found in this document; "Extract candidate terms again" → fill translations → "Update glossary" → "Confirm terms and lay out with precomputed boxes". Final layout reuses step-2 box positions on PDF-text / PPT-text paths.

**Scope**: per-level fonts/sizes mainly apply to new text boxes in PPT hybrid mode; PDF text lines auto-fit their font size; Word/Hangul keep original formatting; in-place and pure vision follow their own rules. Rules and heading tags apply to PPT/PDF text, speaker notes and Word document text; pure vision content is extracted live by the model.

`.env`: `ADVANCED_MODE=1`, `ADVANCED_PROFILE=advanced_profile.json`; CLI: `--advanced`, `--advanced-profile`.

---

## 9. Reports, cache, history & settings

- **Review report**: each successful output usually has `<name>_review.html`; `reports/processing_report.json` holds details/warnings. Check warnings such as "no translation boxes added".
- **History**: bottom "History" shows runs (time, files, mode, status, output paths) and translation memory (search, export CSV, delete/clear); `HISTORY_KEEP` controls retention.
- **Cache**: `cache/` keeps translation memory; corrupted caches are backed up and rebuilt with a log notice.
- **Settings**: "Save settings" writes the current UI settings to `.env`; unsaved UI changes may revert next launch.
- **Conflicts & archive**: conflict policy ask/rename/overwrite/skip; originals can be archived to `input/translated/`.
- **Large files**: auto split/merge over page/context thresholds; PowerPoint-dependent paths warn if rendering fails.

---

## 10. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Can I translate without an API key? | Built-in samples can: tutorial auto local demo, offline. Other files need API or web engines; local test does not really translate. |
| 401 / 403 | Bad/expired key or no model permission: regenerate the key and confirm the model is enabled. |
| 404 | Wrong Base URL: use the official address; the app attempts to normalize provider paths. |
| 429 / timeout / SSL | Rate limit or network: lower `MAX_CONCURRENCY`, retry later, raise `AI_TIMEOUT_SEC`, check proxy/network. |
| 413 request too large | Images are auto-scaled on 413; if still failing, compress or check provider limits. |
| Vision/scan says an image model is required | Current model is text-only: switch to a `[V]` multimodal model (qwen-vl, gemini); web engines have no vision. |
| "Folder contains PDFs, must use pure vision" | Legacy batch guard; current recommendation is to switch to the PDF task, which handles text-layer vs scan per file. |
| Get models returns empty | Key may lack permission or the provider has no `/models`; type the model name manually and Test connection. |
| PPT output fails/hangs | Rendering, HoG, vision and `.ppt` conversion need PowerPoint; make sure Office opens the file, close leftover POWERPNT processes. |
| `.doc` / `.hwp` asks for Word / Hangul | Only legacy binary formats need local Word/Hangul for conversion; `.docx` / `.hwpx` do not. |
| HWP/HWPX formulas not translated | Formulas (수식) are not in normal text runs; text, images/tables/paragraphs are replaced. |
| Translations pile up in a corner | Increase `LAYOUT_NEAR_BLOCK_RADIUS` / `LAYOUT_MIN_BLOCK_RATIO`, set `LAYOUT_BLOCK_ORIGIN=top-right`, choose a finer layout level. |
| A small window with a title bar appears | Old native tooltip quirk on Windows; current versions use an in-window tooltip. Restart with `start_gui.vbs` / `start_gui.bat`. |
| Black console window appears | Use `start_gui.vbs` / `start_gui.bat`; packaged GUI has no console. A terminal you opened yourself stays. |
| Switch Chinese/English/Korean | Top-right Language switches instantly and saves `GUI_LANG`. |
| The manual mixes languages | The PDF contains Chinese, English and Korean parts; jump to the part you need. |
| My original files disappeared | Successfully translated originals are moved to `input/translated/` by default; uncheck "Move originals..." or look there. |
| History/cache problems | Cache is backed up/rebuilt on corruption; history is in `reports/history/` and can be exported/deleted. |

If still stuck: post the **log error lines** (mask keys), latest `logs/` content, input format, page count and mode to Issues.

---

## 11. CLI & environment (advanced)

### Common commands

```text
PPT_Translator_CLI.exe --file input\sample.pptx                 # single file
PPT_Translator_CLI.exe --input-dir input --output-dir output    # batch
PPT_Translator_CLI.exe --mode vision --force                    # vision, ignore cache
PPT_Translator_CLI.exe --mode hybrid --no-proofread             # hybrid, no proofreading
PPT_Translator_CLI.exe --inplace-replace --file a.pptx          # in-place replace
PPT_Translator_CLI.exe --pages 1-3                              # pages 1-3 only
PPT_Translator_CLI.exe --dry-run                                # check only, no API/writes
PPT_Translator_CLI.exe --mock                                   # local test: source as translation
```

Source builds: replace `PPT_Translator_CLI.exe` with `python main.py`. Other flags:
`--file`, `--input-dir`, `--output-dir`, `--pages`, `--mode auto|hybrid|text|vision`, `--vision`, `--force`, `--dry-run`, `--mock`, `--proofread/--no-proofread`, `--inplace-replace/--no-inplace-replace`, `--on-conflict`, `--archive/--no-archive`, `--font`, `--font-size`, `--font-size-mode`, `--color`, `--highlight`, `--glossary-group`, `--suggest-glossary`, `--import-glossary`, `--advanced`, `--advanced-profile`. See `--help` for the full list.

### Common `.env` keys

| Key | Default | Meaning |
|---|---|---|
| `AI_API_KEY` | empty | API key; never commit or share |
| `AI_BASE_URL` | DashScope compatible URL | Provider endpoint |
| `AI_MODEL` | `qwen3.8-flash` | Default text model; use multimodal for vision |
| `MT_ENGINE` | `api` | `api` / `google` / `mymemory` |
| `SOURCE_LANG_1/2` | `ko` / `en` | Source languages |
| `TARGET_LANGUAGE` | `zh-CN` | Target language |
| `PROCESSING_MODE` | `hybrid` | PPT hybrid / pure vision |
| `PDF_MODE` | `auto` | `auto` / `text` / `vision` |
| `INPLACE_REPLACE` | `0` | 1 = in-place replace |
| `TRANSLATE_NOTES` | `0` | 1 = translate speaker notes (original kept, translation appended) |
| `AI_PROOFREAD` | `0` | 1 = AI proofreading (off by default to save calls; CLI `--proofread`) |
| `MAX_CONCURRENCY` | `4` | Model/HoG concurrency; PowerPoint COM rendering is serial |
| `TRANSLATION_FONT` / `TRANSLATION_FONT_SIZE` / `TRANSLATION_FONT_SIZE_MODE` | auto / 12 / `fixed` | Translation font, size, strategy |
| `INPLACE_FONT_SIZE_MODE` | `keep` | In-place size strategy |
| `DOC_FONT_SIZE_MODE` | `keep` | Word/Hangul size strategy |
| `GLOSSARY_GROUP` / `GLOSSARY_SUGGEST` | empty / `0` | Active group / write candidate TSV in batch |
| `ADVANCED_MODE` / `ADVANCED_PROFILE` | `0` / `advanced_profile.json` | Advanced mode and profile |
| `ARCHIVE_TRANSLATED` | `1` | Move originals to `input/translated/` |
| `OUTPUT_CONFLICT_POLICY` | `ask` | `ask` / `rename` / `overwrite` / `cancel` |
| `GUI_THEME` | `system` | `system` / `light` / `dark` |
| `GUI_LANG` | `zh` | `zh` / `en` / `ko` |
| `HISTORY_KEEP` | `200` | History run snapshots kept |

More layout/context/prompt/vision settings are documented in `.env.example`.

---

## 12. Privacy & license

- **Privacy**: no built-in API key; keys/settings live locally in `.env` / `model_api/`. Text is sent to the provider or free web translator you choose; check their data policies. No telemetry is uploaded.
- **Local data**: `cache/`, `reports/`, `logs/`, `input/`, `output/` are local. Delete `.env`, `model_api/`, `logs/`, `cache/` before sharing the program folder.
- **License & disclaimer**: distributed for personal / non-commercial use (see `LICENSE`); commercial use and resale are prohibited. AI translations may contain errors/omissions; verify before publishing or formal use.
- This project is a pure Vibecoding (AI-assisted improvisational development) product with limited engineering optimization and testing; use with judgment.

> Feedback: **https://github.com/Sanshui258/PPT-Translator-Releases/issues**
