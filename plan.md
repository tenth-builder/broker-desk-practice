# Plan: "What to send me" page (send-me.html)

Status: PLAN ONLY. Nothing has been built. I will not build until you say "go".

## What the page will hold

One page, one file, same plain look as your checklist page. It is for a client buying a home.

1. **Heading and a short welcome line** in plain words. Example: "What to send me for your home purchase."
2. **The list of documents.** Only documents named in your `conditions.md` go on it:
   - A pay stub for each borrower, dated within 30 days of the application.
   - A gift letter from the person giving the gift, saying it is a gift with no repayment, plus proof the gift funds are in the borrowers' account 15 days before closing.
   - Any other document: blank lines marked "to be filled in by you", for you to add.
3. **A booking link placeholder.** A clearly marked empty spot, for example "[Your booking link goes here]". It will not be a working link and will not point to any website. You paste the real one in later.
4. **One closing line** that says this page is information only, not an approval and not a promise of funding. It will say nothing about rates, and no legal or tax advice.

## Which file changes

- **New file: `send-me.html`.** This is the only file the build creates.
- No other file is touched. That includes `index.html`, `checklist.html`, `conditions.md` and `README.md`.
- This plan itself is the one other new file: `plan.md`.

## What the page must not contain

- No form, no boxes to type in, no upload button, no sign-in.
- No client names, addresses, SIN, birth dates, or account or file numbers.
- Nothing that sends, saves or uploads anything. No connection to the internet.
- No outside fonts, scripts, trackers, images or links to other sites (system fonts only).
- No rates, no fees, no lender conditions or dates that are not in `conditions.md`.
- No promise of approval. No legal or tax advice.

## Questions for you before I build

1. **The document list.** You asked for "the documents a purchase file needs." Your folder only gives me two client documents: pay stubs and the gift letter with proof of funds. Common items like photo ID, tax papers or bank statements are not in your files, so I will not add them. My plan is to leave blank lines for you to type them in. Do you want that, or will you give me the full list?
2. **The gift letter line.** `conditions.md` names "Priya's parents" and "$40,000." The page is meant for any client. I suggest the generic wording "the person giving the gift" and no dollar amount. Okay?
3. **The appraisal and the 5 March date.** The appraisal is arranged at the borrowers' cost, not something the client sends. The 5 March date belongs to this one practice file. I suggest leaving both off the page. Okay?
4. **A link from the home page.** Without one, a client can only reach `send-me.html` by typing its address. Adding a link means changing `index.html`. I will do that only if you say yes.

## How you check it by hand once it is live

Your site is published from this repo with GitHub Pages (see `README.md`), so the page will be at your site address followed by `/send-me.html`.

1. Open that address in your browser. The page should load with no sign-in.
2. Read the document list. Compare each item word for word with `conditions.md`. Nothing should be on it that is not in that file.
3. Find the booking spot. It should be plain text saying where the link goes. Click it: nothing should happen and no new site should open.
4. Look for anything a client could type into, click to upload, or sign in with. There should be none.
5. Search the page (Cmd+F) for "%", "rate", "approved", "guarantee". Only the closing line's "not a guarantee of funding" wording should appear.
6. Shrink the browser window narrow, like a phone. The text should still be readable with no sideways scrolling.
7. Open `index.html` and `checklist.html`. They should look exactly as before.
8. In a terminal in this folder, run `git status`. It should list only `send-me.html` and `plan.md` as new (plus `index.html` only if you said yes to question 4).

## When I finish building

I will list every file I made or changed and what each one does, then walk you through the checks above.
