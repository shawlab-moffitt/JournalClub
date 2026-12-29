# Journal Club

Each paper is one HTML page with short background chapters and a game about the key findings. Play it before the group discusses the paper.

## Papers

| Well | Paper | Game |
| --- | --- | --- |
| A1 | Kuramitsu S, Ohno M, Fujita M. Antigen-experienced NK-T cells: integrating new insights and exploring therapeutic potential in cancer immunotherapy. *Front Immunol* 2026;17:1877232. [doi](https://doi.org/10.3389/fimmu.2026.1877232) | [papers/aenk-t-cells.html](papers/aenk-t-cells.html) |

## Files

- `index.html` is the home page. It draws a 24-well plate with one well per paper.
- `papers.js` lists the papers. The home page reads it.
- `papers/` holds one self-contained page per paper. Fonts and code are inside each file, so a page also works offline.

## Add a paper

1. Put the new page in `papers/`.
2. Copy the entry in `papers.js`, then change the well, titles, citation, DOI and file name.
3. Add a row to the table above.

## Publish with GitHub Pages

In the repository, open Settings, then Pages. Choose "Deploy from a branch", then the `main` branch and the root folder.

## Credits and license

The code is under the BSD 3-Clause license. See `LICENSE`.

Paper content belongs to its authors. The A1 game adapts Figures 1, 3 and 4 of Kuramitsu et al. 2026, which is open access under [CC BY](https://creativecommons.org/licenses/by/4.0/). The drawings are redrawn and simplified. The level 4 numbers are invented for play.

The embedded fonts, Gabarito and Atkinson Hyperlegible Next, are under the SIL Open Font License.

These games are for teaching. They are not clinical guidance.
