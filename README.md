# Custom Typst snippets for use in Sublime Text

Typesetting documents, letters, reports, or even books in [Typst] is not as verbose as LaTeX, but certainly error-prone, given the need for strict syntax. A handful of [Sublime Text][st] snippets provided in this repository try to reduce this tedium to as low as practicable.

Here's how to use snippets (i.e. tab triggers) like, e.g., `apdx` + <kbd>tab</kbd> inserts an appendix block.

This repository contains the following custom snippets:

| Snippet  | Inserts                 |
| -------- | ----------------------- |
| `apdx`   | appendix block          |
| `bib`    | BibTeX entry            |
| `cod`    | python code file        |
| `ctb`    | CSV table               |
| `fig`    | figure block            |
| `fgg`    | figures block in grid   |
| `fgr`    | figure (rotated) block  |
| `file`   | file                    |
| `hd`     | set heading no.s        |
| `letter` | letter block            |
| `lnk`    | url and link label      |
| `ltmpl`  | letter template         |
| `lscape` | set page to landscape   |
| `note`   | note block              |
| `ntmpl`  | note template           |
| `pb`     | page break              |
| `ref`    | reference block         |
| `tbl`    | table block             |
| `toc`    | TOC block               |

Slide pack snippets (for [polylux]-based presentations):

| Snippet  | Inserts                 |
| -------- | ----------------------- |
| `sp`     | slide pack block        |
| `sptmpl` | slide pack template     |
| `ts`     | title slide             |
| `tc`     | TOC slide               |
| `ss`     | section title slide     |
| `s1`     | slide, single column    |
| `s2`     | slide, two columns      |

Some custom snippets (scope specific):

| Snippet | Inserts                    |
| ------- | -------------------------- |
| `dwg`   | Insert a PDF drawing       |
| `knote` | Insert kent note block     |
| `kcov`  | Insert kent note cover     |
| `ktmpl` | Insert kent note template  |
| `loc`   | Insert location figure     |
| `mrk`   | Insert markup dwg rotated  |
| `p1`    | Insert custom fig in grid  |
| `pdfr`  | PDF pages in a range       |
| `strep` | Insert fig cf repair(s)    |
| `t1`    | Insert fig in tiled layout |

These snippets work when the file under edit is set as a Typst file from the pull-up menu in the status bar. (Suggest installing [Typst package][tp].)

## What are snippets and how do they work?

The concept of a snippet is simple. Think of a block of pre-formatted text (i.e., a template) that one needs to use often. One can of-course type or copy-paste such blocks of text repeatedly the hard way, or one could instead assign such common blocks of text with an abbreviated keyword, which in turn calls the entire block of text. To ensure such blocks do not accidentally appear while typing the actual content of the note, paper, or report, a trigger is required. The trigger in this case is a <kbd>tab</kbd> key.

## How to add these snippets to Sublime Text

This is done in two steps, viz., (a) add a repository and then (b) activate it. The how to is described below.

1. From _Tools > Command Palette..._ type _Add Repository_, and in the input box, enter `https://github.com/ckunte/typst-snippets-st`
2. From _Tools > Command Palette..._ type _Install Package_, and in the result list, type `typst-snippets-st` and select the thus found package.

(If ST has no access to the internet, then download the repo folder, and park it under _Preferences > Browse Packages.. > User_. Upgrading package requires re-downloading the folder and replace the old with the new in the location above.)

## How to upgrade 

From _Tools > Command Palette..._ type _Upgrade Package_, and select one of the two options presented (i.e., _Package Control: Upgrade Package_ or _Package Control: Upgrade/Overwrite All Packages_).

## Custom build

A custom build file (e.g. like below: `Typst-Cyg.sublime-build`) can be added under _Settings > Browse packages > User_, with file path edited to suit:

```json
{
    "shell_cmd" : "typst compile \"$file_name\"",
    "selector" : "source.typ",
    "path" : "C:\\Users\\ckun\\misc\\cyg\\bin;$path",
    "working_dir" : "$file_path"
}
```
Then From _Tools > Build system_, select _Typst-Cyg_. This will enable building (with Ctrl+B) from source to output (i.e. from .typ to .pdf file) from within Sublime Text.

[Typst]: https://typst.app
[st]: https://www.sublimetext.com "Text editing done right."
[tp]: https://packagecontrol.io/packages/Typst
[polylux]: https://typst.app/universe/package/polylux
