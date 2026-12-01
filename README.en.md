# Ref-to-PPTX

A presentation Skill for Codex and other agents. It designs pages from a visual reference and your content, builds an HTML preview first, then exports an editable PPTX and checks the result.

[What changed](CHANGELOG.md) · [中文说明](README.md)

## Install

1. [Download the ZIP](https://codeload.github.com/forguse/ref-to-pptx-skill/zip/refs/heads/main), unpack it and name the folder `ref-to-pptx`. Keep `SKILL.md` and the files beside it.
2. In Codex, copy the whole folder into `~/.agents/skills/` for every project or `.agents/skills/` for one project. Other clients that support Agent Skills import the folder their own way. See [Installing a Codex Skill](https://developers.openai.com/codex/skills).
3. Check that **Python 3.12+** and **Node.js 20+ (with npm)** are installed, then run the one-shot setup inside the `ref-to-pptx` folder.

   ```sh
   python scripts/setup.py
   ```

   On Windows with the Python Launcher use `py -3` in place of `python`. On macOS or Linux where only `python3` exists, use `python3`.

The setup script installs whatever dependency is missing. The preview prefers an Edge or Chrome it can launch locally and reuses an installed Playwright Chromium; if no usable browser is found it installs Chromium through Playwright. Installing dependencies needs a network connection, and a failed download can be retried by running the same command again.

If things are already installed or something failed, run the check on its own to see which piece is missing or will not start.

```sh
python scripts/setup.py --check
```

**PPT Master 6.9.0 or later is required.** Setup reuses a compatible version it finds and downloads the official 6.9.0 otherwise. If you have a newer one it does not find, point at it with `python scripts/setup.py --check --ppt-master "<PPT Master folder>"`. The same `--ppt-master` argument works for the export, or set `PPT_MASTER_SKILL_DIR` so later commands pick it up. Point it at the folder that holds `SKILL.md`.

If setup cannot download PPT Master from GitHub, download the ZIP in a browser, save it as `vendor/ppt-master-b243a950e9f85998705551fb1b77c6459573ff39.zip` inside the Skill folder and run `python scripts/setup.py` again. [Official 6.9.0 ZIP](https://codeload.github.com/hugohe3/ppt-master/zip/b243a950e9f85998705551fb1b77c6459573ff39)

## First run

**Upload the reference before you start.** Attach the PDF, PPTX or screenshot you want the layout to follow, together with the content for this deck: an outline, a paper or a script. Without a reference, upload one first and then start the layout. The `reference.pdf` in older examples is only the example file name for a reference you supply yourself.

> Use $ref-to-pptx to turn the outline I uploaded into a 6-page report. Take layout and type scale from my reference and let each page follow its own content. Give me the HTML preview first, and the editable PPTX once I approve it.

<a name="quick-start"></a>

## Command line

Run these from the Skill folder once setup is done. For the later `python`, use the interpreter the check reported. If setup created a `.venv`, run it directly — `& .\.venv\Scripts\python.exe` in Windows PowerShell, `./.venv/bin/python` on macOS or Linux — no activation needed. Install any special fonts from the reference that the deck needs.

### 1. Build and check the HTML preview

Have the Skill save the visual specification, the page-by-page outline and the SVG sources. Assuming the authoring config is `work/authoring/deck.json`:

```sh
python scripts/build_html.py --spec work/authoring/deck.json --out work/my-deck
node scripts/render_check.cjs --out work/my-deck
```

Open `work/my-deck/preview.html` in a browser. The check saves a screenshot of every page under `work/my-deck/screenshots/`. Add `--channel msedge`, `--channel chrome` or `--channel chromium` to choose the browser. If Linux reports missing browser system libraries, install the ones it names and run the check again. [Linux browser dependencies](https://playwright.dev/docs/browsers#install-system-dependencies)

### 2. Export the editable PPTX

Look at each page's HTML screenshot and write down what you see for that page in `work/html-observations.json`. The file is UTF-8, keyed by page number, for example `{"1":"Cover title and body share a left edge; the subtitle is fully readable."}`. The Skill can also do this step from the real screenshots.

```sh
python scripts/review_gate.py record --out work/my-deck --stage html --file work/html-observations.json
python scripts/export_pptx.py --out work/my-deck --pptx work/my-deck/slides.pptx
```

### 3. Check what was exported

Open `work/my-deck/slides.pptx` next to the HTML preview and compare fonts, line breaks, image cropping and positions. To keep a full review record, export the actual PPTX pages as numbered screenshots — `01.png`, `02.png` and so on — and register them through the verification flow. Some agent environments also provide a PPTX renderer. [Verifying the exported PPTX](references/runtime.md#verify-the-actual-pptx)

## Templates and references

- [Research deck layouts](template/research/) come with the full PDF and a contact sheet of representative pages. Pick a layout from the preview, then give the PDF to the Skill as the visual reference.
- The [page layout guide](references/page-prototypes.md) is the written typography reference for the Skill and for readers: how text and images share a page, when to use which, and how to check it. Research results, for example, can sit side by side for comparison, while a travel cover can carry the title on one keynote image.
- [Research template credits](TEMPLATE-CREDITS.md) record the authors, DOI and licence of the papers used.

## Licence and credits

The Skill's scripts and documentation are [MIT licensed](LICENSE). Separately published templates may carry their own licences.

Thanks to Hugo He for PPT Master. The Skill uses it to export editable PowerPoint and keeps its upstream licence, attribution and checks. The dependency lock file records where the official 6.9.0 download comes from. [PPT Master](https://github.com/hugohe3/ppt-master) · [Dependency lock](references/dependency-lock.json)

Community link: [LINUX DO](https://linux.do/)
