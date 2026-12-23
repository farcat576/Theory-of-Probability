# Theory of Probability v2.0

These are the scribed notes for _Theory of Probability_, taught by Dr. Manuj Mukherjee (Lectures 1 to 27) and Dr. Rahul Roy (Lectures 28 to 33).

### Code

The project can be compiled on a system supporting `latexmk` and `asymptote`,
with a sufficiently recent version of TeX Live.
Simply run `latexmk`.
On a system with nix, just run `nix build`.

_Pull requests are welcome!_
You can email corrections directly to me as well.

### Source layout

`Napkin.tex` is the main file. The chapters are in `tex/`, with one folder for each part of the book:

- `tex/frontmatter`: title page extras and preface
- `tex/part-1-starting-out`: Chapters 0 to 2
- `tex/part-2-basic-measure-theory`: Chapters 3 and 4
- `tex/part-3-lebesgue-measure-and-cantor-set`: Chapters 5 to 7
- `tex/part-4-basic-probability-theory`: Chapters 8 to 10
- `tex/part-5-random-variables-and-lebesgue-integral`: Chapters 11 to 13
- `tex/part-6-integration-and-convergence`: Chapters 14 to 16
- `tex/part-7-independence-and-convergence-of-random-variables`: Chapters 17 to 21
- `tex/part-8-appendix`: solutions to the problem sets

The shared setup is in `tex/preamble.tex`, `tex/macros.tex` and `tex/Qcircuit.tex`.

### Reference

The template is a direct rip-off of Evan Chen's [_Napkin_](https://web.evanchen.cc/napkin.html).

If you like their project and want to support Evan Chen,
you can consider [buying them a coffee](https://ko-fi.com/evanchen).

