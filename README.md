# AppealRx Path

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
        where_to_send:                  # shown on the Send page
          to: Your plan's appeals department
          find_it: Your denial letter, in the part that explains how to appeal.
          ways: [fax, mail, portal]
```

| Section | What it holds |
| --- | --- |
| `start` | The first question of the path finder. It is also the main thing on the home page: picking an answer there opens the path finder with that answer filled in. |
| `path_finder` | Questions (`type: question`), the result page they lead to (`type: result`), and help boxes (`type: help`: a `title:`, some `text:` and `buttons:`, used by "Not sure" and "Something else" on the first question). A question's `next:` is where every choice goes unless a choice has its own `next:`. A choice's `set:` is the answer it records. |
| `stages` | The reader's plan, in order: Find your path, Write your letter, Send it, After you send. Each stage page shows these as numbered steps at the top, with Back and Next buttons pinned to the bottom of the screen. Each stage's `next:` is its Next button's wording; the Send stage holds the checklist (`include:`) and the proof advice (`proof:`); the After stage holds `if_yes:` and `if_silent:`. |
| `coverages` | One block per kind of coverage, with `steps`, `good_to_know`, `forms` and `sources`. Each step has a `where_to_send:` block: who gets it (`to`), where the reader finds the address (`find_it`), the `ways` it can be sent, and, only when they are the same for everyone, the exact contacts (`address`, `fax`, `portal`, …). `letter_to:` and `reviewer: true` address the letter to an outside reviewer instead of the plan. The comment above `coverages:` lists every field. |
| `reasons` | Denial reasons: the `argument` shown on the result page and the `letter_line` used as point 1 of the letter. |
| `pages` | Short info pages that search can open. |
| `best_bets` | The hand-picked "Start here" card at the top of search results. Each bet lists the `words:` that trigger it and either `start:` (answers to fill into the path finder, `{}` for none) or `page:` (an info page), with an optional `title:` and `why:`. When several match, the longest phrase wins. Leave out searches that could mean two things. |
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
| `- go: home` | Opens the home page and clears the path finder's answers. Used by the help boxes. |
| `- search: ""` | Opens the search page, empty. `- search: step therapy` opens it with those words searched. |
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