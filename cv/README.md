# CV source

| File | What it is |
|---|---|
| `saugat-pandey-cv.tex` | All CV content. Edit this. |
| `spcv.sty` | Layout, fonts, colours, and the entry commands. |
| `saugat-pandey-cv.pdf` | Compiled output. |
| `.latexmkrc` | Tells `latexmk` to use LuaLaTeX. |

## Build

```sh
cd cv
latexmk saugat-pandey-cv.tex      # or: lualatex saugat-pandey-cv.tex (run twice)
```

Needs LuaLaTeX (or XeLaTeX). The fonts, Inter and IBM Plex Mono, ship with TeX Live and Overleaf.
On Overleaf, upload both `.tex` and `.sty`, then set the compiler to LuaLaTeX.

## Adding things

```latex
\cvsection{New Section}                       % numbered automatically
\cvsub{Small label}

\entry{2027}{\what{Title}, Place\\ \sub{grey second line}}
\row{2027}{One-line item}

\pub{2027}{P7}{Paper title}{\me, Coauthor}{Venue}
    {\award{Best Paper Award}\doi{10.xxxx/yyyy}\arxiv{2501.00000}\acc{25}}
    % leave the year {} for later papers in the same year

\score{Effectiveness}{6.67}{6.11}             % course rating vs dept. average

\row{2026}{IEEE VIS\recog{Highly Useful Review, 2026}}   % reviewing recognition
```

Colours and sizes live at the top of `spcv.sty`; they match the website palette.
