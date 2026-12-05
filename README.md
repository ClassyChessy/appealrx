# AppealPath

A plain-language guide to appealing a denied medicine: which process applies, what to send, to whom, and by when. Built using Claude Opus 5.5. 

**Status:** prototype with sample content. Not legal or medical advice. Rules last reviewed December 1, 2026.

## What is in this folder

| File | What it is |
| --- | --- |
| `workflow.yaml` | **The flowchart.** The path finder's questions, each coverage's appeal steps in order, denial reasons, info pages and the appeal letter. The site and its flowchart page are both drawn from this file. |
| `site.yaml` | The words around the flowchart: site name, settings, button labels and headings, home page searches, sample letter details, privacy page. |
| `index.html` | The app: layout, styles and React code. It holds no content. |
| `vendor/` | React, ReactDOM, Babel, js-yaml (reads the YAML files), Mermaid (draws the flowchart) and the Figtree font, stored here so the site contacts no outside servers. Licenses are in `vendor/licenses/`. |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are. |
| `.gitignore` | Keeps secrets (`.env`) and local clutter out of the repository. |

## How workflow.yaml is laid out

Every box on the flowchart is a named block. The name (its **id**, such as `aca_internal`) is the word before the colon that opens the block. Everything indented under it is that box's information.

```yaml
coverages:
  aca:                                  # a coverage
    name: Job-based or Marketplace plan
    steps:                              # in order: if step 1 is denied, go to step 2
      aca_internal:                     # a step
        title: Internal appeal
        here: true                      # "You are probably here"
        file_within: 180 days
        days: 180                       # the deadline calculator uses this
        buttons:
          - write_letter: internal appeal   # letter builder, RE line asks for an internal appeal
        same_time_as:
          - step: aca_external
            only_if: {urgent: "yes"}    # shown as "file at the same time" when urgent
```

| Section | What it holds |
| --- | --- |
| `start` | The first question of the path finder. |
| `path_finder` | Questions (`type: question`) and the result page they lead to (`type: result`). A question's `next:` is where every choice goes unless a choice has its own `next:`. A choice's `set:` is the answer it records. |
| `coverages` | One block per kind of coverage, with `steps`, `good_to_know`, `forms` and `sources`. |
| `reasons` | Denial reasons: the `argument` shown on the result page and the `letter_line` used as point 1 of the letter. |
| `pages` | Short info pages that search can open. |
| `letter` | The appeal letter, written out the way it prints. |

### Buttons: the actions the site knows how to do

Put any of these in a `buttons:` list. Add `label: ...` on the next line to change a button's wording.

| Button | What it does |
| --- | --- |
| `- write_letter: internal appeal` | On a step: opens the letter builder for that step, filled in with everything the reader has already answered. The wording goes into the RE line. |
| `- write_letter` | Anywhere else: the same, for the step marked `here: true`. |
| `- find_path` | Opens the path finder, keeping any answers so far. |
| `- find_path: {coverage: aca}` | Opens the path finder with those answers already filled in. |
| `- go: urgent` | Opens the info page or coverage guide with that id. |
| `- link: https://...` | Opens an outside page. Needs a `label:`. |

These are the only actions; anything new the site should *do* needs code. Anything new it should *say*, ask or offer does not.

### Conditions

The answers are `coverage`, `reason` and `urgent` (`"yes"` or `"no"`), plus anything a question you add sets. `only_if` works on choices, steps, callouts and `same_time_as`:

```yaml
only_if: {urgent: "yes"}            # only when that answer was given
only_if: {coverage: [aca, erisa]}   # either answer counts
only_if: {reason: offlabel, child: "yes"}   # both must hold
```

In the letter, lines between `{if urgent=yes}` and `{end}` appear only when that holds. `{if coverage=aca,erisa}` means either coverage. Conditions can test `coverage`, `reason`, `urgent`, `step` or any answer.

### Example: add a question

Insert a block in `path_finder`, then point an earlier question's `next:` at it:

```yaml
  q_child:
    type: question
    ask: Is the patient under 18?
    next: your_path
    choices:
      - label: "Yes"
        set: {child: "yes"}
      - label: "No"
        set: {child: "no"}
```

and in `your_path`, a callout only for that case:

```yaml
    callouts:
      - only_if: {reason: offlabel, child: "yes"}
        text: "**Off-label use in a child:** attach the pediatric studies and the compendium listing."
```

### Editing tips

- Indent with spaces, two per level. Never tabs.
- Text that contains a colon followed by a space, or starts with a symbol such as `*` or `{`, must be in `"double quotes"`.
- Ids must be unique and use only letters, numbers, `_` and `-`.
- `editor_note:` is for you. The site never shows it; boxes whose note says VERIFY are colored on the flowchart page.
- `**double asterisks**` make words bold where the site allows it. Words in `{curly braces}` are filled in by the site; keep them when you reword.

## Two ways to edit

**On GitHub (quickest for small changes).** Open `workflow.yaml` in the repository, click the pencil icon, edit, and commit. The site and its flowchart page update within a minute or two of the commit.

**On the flowchart page (best for checking a change before it goes live).** Open the site at `#flowchart` (the "Flowchart" link at the bottom of every page).

1. Click any box to see everything in it and its line number.
2. Click **Edit this box** to jump to its lines in the editor. The chart redraws as you type, and any mistake is listed with its line number.
3. Click **Try these edits on the site** to use the whole site with your edits. A blue bar shows you are trying edits; "Show the saved version" switches back.
4. Click **Download workflow.yaml**, then replace the file in the repository (Add file → Upload files, or the pencil icon and paste).

Edits on the flowchart page live only in that browser tab until you download them. The page warns you before closing a tab with unsaved edits.

**Mistakes.** If a file has a problem the site can work around (a step with a word in `days:`, a button pointing at an id that does not exist), the site still loads and shows a yellow bar; the flowchart page lists each problem with its line. If a file cannot be read at all (usually an indentation or quoting mistake), the site shows the file name, the line and the reason, and links to the flowchart page.

## Previewing on your computer

Browsers will not load the YAML files when `index.html` is opened by double-clicking. Start a small local server in this folder instead:

```
python3 -m http.server 8000
```

then open http://localhost:8000 (and http://localhost:8000/#flowchart for the flowchart). On Windows, use `py -m http.server 8000`. Stop it with Ctrl+C.

## Notes

- The page translates its own code in the browser (Babel), which adds about a second to the first load on phones. A one-command build step can remove that before a public launch. Mermaid (2.7 MB) loads only on the flowchart page.
- The flowchart page is public on the deployed site, like the YAML files themselves in a public repository. Edits made there stay in the visitor's own browser and change nothing on the site.
- No license file is included, so default copyright applies: others may view the code on GitHub but may not reuse it. Add a LICENSE file if you want that to change.
- Never commit API keys or patient information. If a secret is ever committed, treat it as exposed even after deleting it.
