# The plan

## NEXT: start here

Rewrite this block at the end of every session, so that you, a teammate, or Claude can start from it cold.

- **Where it stands:** Jeremy's Home Loans has a front door (`index.html`) and an application (`application.html`). Double-click either to open. The front door's orange "Start your loan application" button, next to "See the full roadmap", leads to the application. The application:
  - asks first what home the borrower wants and where, plus an optional "Is someone else applying with you?";
  - lets them load `borrower/application-answers.json` or type it in, and either way walks every page with Back and Next so they can check and fix each answer;
  - has pages for about you, where you live now, your work, income (a placeholder: "This part comes back next"), what you own, what you owe, the home and the loan, and the declarations;
  - adds six co-borrower pages only if they answered Yes; otherwise those pages are skipped and the check ignores them;
  - ends with one big check that lists every required field still empty and won't let them send until there are none;
  - finishes on a page with the status, what happens next and when, what they'll get, a "Save a copy of my answers" download, and contact info.
  Loan rules are still Humans First's (`knowledge/humans-first-guidelines.md`).
- **What is next:** income. Work out Stella's monthly qualifying income from the 12 raw bank statements in `borrower/documents/bank-statements/` by the guidelines (leave out transfers between her own accounts and deposits she can't explain, apply the 50 percent expense factor, divide by 12), and check the result against `borrower/stella-bright.json`. It replaces the income placeholder page. Then the roadmap page (`roadmap.html`).
- **What is open, and who owns it:**
  - Eric: real contact info. The end page uses made-up 614-555-0100 and hello@jeremyshomeloans.example. The front door's footer still has none.
  - Eric: how Jeremy collects the Social Security number. The form doesn't ask for it, and the end page says it's "still to come".
  - Eric: which fields are required. Claude chose: everything except the home's address, the business phone, and the notes box; rent only if renting.
  - Eric: an overall timeline ("about X weeks"). The end page gives only the knowledge base's clocks: Loan Estimate within 3 business days, a decision within 30 days of a complete application, the Closing Disclosure at least 3 business days before closing.
  - Eric: co-borrower rules. Does a co-borrower have to be self-employed, or live in the home? How is the income of a co-borrower with an employer checked? Nothing in the knowledge base says, so the form allows anything and warns about nothing.
  - Eric: whether the small field tags should read "Required" with a capital. The "Required:" sentences were fixed; the one-word tags were left lowercase.
  - Eric: whether the logo may be shown smaller on the application's pages. It is at full size (500 x 300) on every page, because resizing needs his OK.
  - Eric (from last session): whether Jeremy keeps Humans First's rules; the wording "a business license or a letter from your accountant".
  - Nothing is saved between visits. A refresh starts the application over; "Save a copy" and loading that file again is the only way back.
  - The roadmap button still leads to `roadmap.html`, which doesn't exist yet.
- **What was not checked by hand:** everything was checked by a headless Chrome script (Claude in Chrome wasn't connected), not by clicking in a real browser. Not checked at all: the phone-width layout of the application, keyboard-only use, the "Save a copy" download actually saving a file, and loading a file that includes a co-borrower.

## Done by hand

Anything you did by hand that Claude could have done. If something is on this list twice, make it a rule in `CLAUDE.md` or a script.

- 

## Work

- [ ] Session 1, in class: Humans First's front door, and the start of Stella's application
- [ ] Before session 2: my own lender, with its name and brand, its front door, and the application part
  - [x] Brand (`brand.md`) and logos
  - [x] Front door (`index.html`)
  - [ ] Roadmap page
  - [x] Application part (income still a placeholder)
  - [x] Optional co-borrower in the application
  - [ ] Income from the bank statements
- [ ] Before session 2: read Anthropic's report "Working with AI"
