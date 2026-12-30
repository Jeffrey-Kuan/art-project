# Art Project

Drawings made with TikZ. GitHub Actions builds them with the npm-based Ximera
toolchain (`tex4npm`), which turns each TikZ picture into an SVG on a web page.

    src/art/main.tex       the drawing
    src/art-project.tex    the course ("xourse") file that lists it
    src/preamble.tex       shared macros

The build setup (`.github/`, `latex/`, `static/`, `package.json`) is copied
from the ximera-sandbox repository.

Every build attaches the finished site to its run as a download named
`website` (Actions tab, open the run, look under Artifacts).
