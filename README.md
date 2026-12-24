# Firm-Level Determinants of Corporate Valuation Across U.S. Industries

Eli Mullin

This work follows from the final project I submitted for the Advanced Track of ECON 326 (Econometrics II) at the University of British Columbia.

I examine how revenue growth, operating margin and financial leverage are associated with ln(EV/Revenue) across eight U.S. industries. Using data on 2,317 publicly listed firms, I test whether the relationship between profitability and valuation differs above and below break-even and across industries. I also examine whether firms on a list compiled from three AI-focused ETFs trade at different valuation multiples.

- [Research paper](Valuation.pdf)
- [R analysis](analysis.html)

Download the HTML file and open it in a browser to view the code, results and figure. Select **Code → Download Rmd** to obtain the editable R Markdown file.

### Reproducing the results

The analysis starts with the 2,801 complete records exported from LSEG Workspace on November 28, 2026. The licensed workbook is excluded from this repository. With access to the same export, place `corporate_valuation_data.xlsx` beside the R Markdown file and knit to HTML in RStudio.

The AI extension also reads a private list of 66 instrument codes from the file named in Setup. If it is missing, those regressions are skipped. The HTML includes the full results.

I used R 4.6.0 with `readxl`, `dplyr`, `car`, `lmtest`, `sandwich`, `ggplot2`, `knitr` and `rmarkdown`.

I used ChatGPT to assist with the Python data extraction script and ETF matching, and Codex to assist with the econometric analysis, verification and editing.
