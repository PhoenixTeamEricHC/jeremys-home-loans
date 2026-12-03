# The method log

How this lender was built, newest first. One entry a session, written at the close. Short is fine. In January your team will read each other's logs to decide what the team's lender should be, so write what you would want to read.

## How to write an entry

```
## The date, and the session

- Built: what works now that did not before.
- Decided: what you chose, and why. Name who decided.
- Corrected: what Claude got wrong and what you told it. The rule is in tasks/lessons.md.
- Mortgage: one thing you learned about how a loan works.
- Not done: what is unfinished or unchecked.
```

## Entries

## 3 December 2026: Jeremy's Home Loans application

- Built: the application, `application.html`, reached from a new orange "Start your loan application" button on the front door. It asks first what home the borrower wants and where. Then they load their answers file or type everything in, and either way go page by page with Back and Next, seeing and fixing every answer. One big check at the end lists each required field still empty and blocks sending until there are none. The end page gives the status, what happens next and when, what the borrower will get, a download of their answers, and contact info. Later in the session: an optional "Is someone else applying with you?" that adds six co-borrower pages, which are skipped, and not counted by the check, when the answer is no or blank.
- Decided: Eric chose the flow: home first, file or manual, page by page with the file's answers shown for correction, the check, then the informed end page. He chose to skip income for now (a placeholder page says it comes back next) and asked for the co-borrower because Jeremy serves couples. Claude put the co-borrower question on the first page and the co-borrower's pages after the borrower's; chose which fields are required; showed the logo at full size rather than resize it without asking; used plain code throughout, with no model, since every step has clear inputs and outputs.
- Corrected: the "required: ..." notes now read "Required:" followed by a properly punctuated sentence. The end page's paperwork step said "as soon as you can" when there's nowhere to send paperwork yet; it now says to hang tight. Both rules are in tasks/lessons.md.
- Mortgage: the Loan Estimate's 3-business-day clock starts only when the lender has six things: name, income, Social Security number, property address, an estimate of value, and the loan amount. A form can be "complete" and still not start the clock. This one doesn't yet, because income and the Social Security number aren't collected.
- Not done: income from the bank statements, the roadmap page, real contact info, saving between visits. Tested only by a headless Chrome script, not by hand; phone width, keyboard use, and the download were not checked.

## 3 December 2026: Jeremy's Home Loans front door

- Built: the front door, `index.html`. It has the logo and headline in a dark header band, the six steps of a home loan in Jeremy's plain voice with a "You bring" line on each, an (i) next to 16 tricky words that opens a plain explanation from the glossary, a roadmap button (the roadmap page isn't built yet), and a copyright footer.
- Decided: Eric chose the page's parts and their order: logo, headline, the "skinny" steps, the roadmap button, then the footer. Claude chose the Charcoal band over Grey so the orange name stays readable, and used the dark logo brand.md names for dark backgrounds. Eric's rule from this session stands: no logo is redrawn, cropped or resized without asking first. Loan rules on the page are Humans First's until Jeremy has his own.
- Corrected: the logo blended into the cream page, so it now sits on a dark band. Lists were written as run-on sentences, so they're now bullet points. Both rules are in tasks/lessons.md. Claude also removed "photo ID at closing" on its own, because the knowledge base doesn't say it.
- Mortgage: the borrower gets two sets of numbers on paper. The Loan Estimate comes within 3 business days of applying, and the Closing Disclosure comes at least 3 business days before closing. Comparing the two is how you catch a change.
- Not done: the roadmap page, the application part, and contact info. Phone width and real clicks on the (i) buttons were not checked by hand.

