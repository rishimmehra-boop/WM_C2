# Tools and Techniques in Wealth Management: Learning Companion

AI-enabled learning companion for **Chapter 2: Tools and Techniques in Wealth Management** of *Wealth Management and Financial Planning Analytics*.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Source of the Claude artifact. It has no `<html>`/`<head>` wrapper because the artifact host adds one when publishing. |
| `site/index.html` | Standalone copy for any web host, such as GitHub Pages. |

## What's inside

- Full chapter (sections 2.1–2.6): the skills built on TVM, the five decision areas, inflation, nominal, real, effective and flat rates, the Rules of 72 and 69, compounding, discounting and annuities, six Excel-solved cases, and wealth management tools
- Overview: ₹1 lakh compounded and discounted on an interactive timeline, the start-early comparison, and every review comment in one place
- Rate Lab: Fisher's real rate, effective rate by compounding frequency, the true cost of a flat-rate loan, and the accuracy of the doubling rules (TP5)
- TVM Workbench: FV, PV, PMT, RATE and NPER computed exactly as Excel does, with the formula to type, a balance chart, a yearly schedule and every worked example in the chapter (TP3, TP6)
- Case Studio: Ashwin's FD and SIP, Yugam's car loans, Manan's expenses, Rahul and Anjali's home goal, and Aamir's retirement, each checked against the book
- Decision Desk: FD vs structured product and the lottery (TP2), tax deferral and 0% financing (TP1), insurance need, starting early, fee drag (TP7), and house vs stocks (TP4)
- The chapter's 11 MCQs, AI-generated extra questions, the 7 thought-provoking questions, and an AI tutor grounded in the chapter

## Review comments on the printed chapter

Corrections and clarifications appear as blue comments beside the relevant section, lab or question:

- §2.3.4: the flat-rate rule 2Fn ÷ (n + 1) gives 28.52%; the true rate on the EMIs is 23.97% a year (26.79% effective).
- Case 2.5.3: at the loan's own 10% both EMI streams are worth exactly ₹8,00,000. Fortune Bank is cheaper only if the borrower's money earns less than 10%; lower total interest alone is not the reason. The inputs table also carries a stray "pmt ₹2,00,000" and an 11% PVIFA formula.
- Case 2.5.6: step 2 says 20 years but uses 10; expenses drawn at the start of each year need ₹36,92,558 at 65 and ₹8,60,361 today, against the book's end-of-year ₹35,88,533 and ₹8,36,123.
- Case 2.5.2: the second question (expenses at 60) is not answered: ₹15,48,048 a year.
- §2.3.2: Fisher spelling; 7% nominal and 3% inflation give 3.88% real, not 4%.
- §2.3.6, Case 2.5.1, Figure 2.7, §2.6 and MCQs 3, 4 and 11: a compounding clarification, FD compounding frequency, a placeholder caption, "four heads" vs five, typos and placeholders.

## AI features

The AI tutor runs only when the page is opened as a Claude artifact. On any other host, such as GitHub Pages, everything else works, and the tutor answers by searching the chapter text instead of calling the AI.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under *Source*, choose **Deploy from a branch**. Select the `main` branch and the `/ (root)` folder.
3. The companion is then live at `https://<user>.github.io/<repo>/site/`.
