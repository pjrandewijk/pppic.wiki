# PP-PIC/pppic

PP-PIC/pppic is a Python port of [dpic 2025.08.01](https://www.ece.uwaterloo.ca/~aplevich/dpic/) restricted to _only_ one output format, [PSTricks](https://www.ctan.org/pkg/pstricks-base) (i.e. `dpic -p`). From pppic's workflow tests, the output is effectively the same as dpic's, but it differs in output formats (i.e. it _only_ produces [PSTricks](https://www.ctan.org/pkg/pstricks-base) output), speed, and a few safety behaviours.

| | [dpic](https://gitlab.com/aplevich/dpic) |  pppic |
|---|---|---|
| Origin | J. D. Aplevich, C with a bison grammar; latest commit 31 July 2025 | Port of that release: grammar and actions from , lexer and macro handling from , PSTricks output from `pst.c`, bounding boxes from `backend.c` |
| Install | Compiled `.exe` (the IT stumbling block) | One Python 3 file, standard library only |
| Output formats | 11: LaTeX picture, PSTricks, TikZ/PGF, SVG, PDF, PostScript (raw and psfrag), MetaPost, mfpic, pict2e, eepic, xfig | PSTricks only. PDF, PNG and SVG come from LaTeX (MiKTeX or TeX Live) via [m4cmpy](https://github.com/pjrandewijk/m4cmpy) |
| Language | Full pic plus dpic extensions | The same: macros with dpic's argument rules, `for`/`if`, `exec`, , `copy`, arrays, colours, splines, `chop`, `with … at`, env variables, /`.PS` width |
| Shell commands (`sh`) | Allowed; `-z` disables `sh` and `copy` | Always ignored, with a warning |
| `copy "file"` | Allowed | Allowed (needed for `dpictools.pic`) |
| `print … > file` | Writes the file | Ignored, with a warning; plain  still works |
| `rand()` | C library generator | Python generator seeded 0, so random-looking diagrams differ from dpic's |
| Errors | dpic's own messages | Different wording, with a snippet of the text near each error. It reports every error found and keeps going, and `m4cm_lite` then refuses to produce output |
| Speed | Compiled C, very fast | Most diagrams 0.1–0.5 s; the heaviest loop-generated plots (`trochoid`, `saw_pwm_sine`) take 10–17 s |
| Licence | BSD | Thus implied BSD aswell |

> [!NOTE]
> The reason [m4cmpy](https://github.com/pjrandewijk/m4cmpy) is used to post-process the [Circuit Macros](https://www.ece.uwaterloo.ca/~aplevich/Circuit_macros/)'s [PSTricks](https://www.ctan.org/pkg/pstricks-base) output from pppic, so that LaTeX can be utilised to process all figure text and mathematical equation etc. inside the diagrammes.