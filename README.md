# Medical Claims

A Mac app for people who file their own health insurance claims.

It started with my parents. Their plan dropped the hospital system they use but agreed to keep reimbursing them as if it were in network, on one condition: every claim gets filed by hand. That meant a steady stream of bills, receipts, statements and insurer letters, and a lot of remembering what had been sent, what came back and what was still owed. That's a lot to keep straight in your eighties. I built Medical Claims to keep track of all of it, so they can easily reconcile what they've paid with what the insurance has paid back and see at a glance what still needs doing.

It's built to be safe for them, too: their records stay on their own Mac, anything with a Social Security, card or bank account number gets caught before an AI sees it, and nothing changes in the tracker without their OK.

## What it does

- **Keeps one tracker for everything.** Every visit, charge, payment, claim and reimbursement lives in a spreadsheet you own: an Excel file on your Mac, or a Google Sheet in your own account.
- **Checks files before anything else reads them.** Drop a bill or a photo of a receipt into the Inbox folder. The Mac reads it on its own, looks for Social Security, card and bank account numbers, and holds back anything that needs covering up first.
- **Lets an AI assistant do the reading, with you in charge.** Claude (or Perplexity) reads the cleared files and suggests what to add or change in the tracker. Nothing changes until you approve it in the app.
- **Shows where each claim stands.** Each visit moves through clear steps: files, claim packet, sent, the insurer's answer, paid back, done.
- **Helps when a claim comes back wrong.** "Fix this claim" walks you through an appeal, or a correction request when the bill has the wrong code or diagnosis, and keeps an eye on the deadline.
- **Reminds you what's next.** Follow-ups and appeal deadlines go into Google Calendar or Apple Calendar, and the Overview screen lists what's waiting on you this week.
- **Fits around the way you already work.** Point it at folders where you already keep paperwork. Payment references are set out ready to match in Quicken.

## Built to be easy to read

Wording is plain, buttons intuitive, every screen says what to do next, and Help explains each part in everyday terms, including how to get records from a patient portal like MyChart. The person filing is often the one who finds small text hardest. Text size is a choice on the first screen, View › Zoom changes it any time, and the whole app grows together, from headings to buttons. 

## Safety and privacy

There's no server and no account with us. Your files stay on your Mac or in your own cloud storage, the tracker is yours, and the safety check runs on the Mac. The AI assistant only sees files you've cleared. Once a day the app checks a small public file for the newest version number, and nothing about you is sent with it.

- **Sensitive numbers are caught first.** Before any file reaches the AI assistant, the Mac checks it on its own for Social Security, card and bank account numbers, and holds it back until they're covered up. Originals are never changed; the app covers numbers on a copy.
- **Your records stay yours.** There's no server and no account with us. Files stay on your Mac or in your own cloud storage, and the tracker is your own Excel file or Google Sheet.
- **You approve every change.** The assistant suggests; the app shows each suggested change to the tracker, and nothing is written until you approve it.
- **Nothing is sent for you.** The app prepares claim packets, appeals and letters, but you decide what goes to the insurer and when.
- **Mistakes can be undone.** The app backs up the tracker before any larger change, and removed rows are kept on their own tab with the reason.
- **The update check is anonymous.** Once a day the app reads a small public file holding the newest version number, and nothing about you is sent with it.

## Under the hood

- SwiftUI app for macOS 14 and later
- Python engine for the tracker (openpyxl for Excel, the Sheets API for Google)
- Apple's on-device text recognition for scans and photos
- Instructions for Claude and Perplexity that ship with the app and stay in step with it

## Status

In daily use by one family. It isn't currently for sale (yet). If you have complex claims, please contact me to request the app while in Beta. 
More at [mymedclaims.com](https://mymedclaims.com).
