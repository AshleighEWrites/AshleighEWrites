# Hi, I'm Ashleigh

I'm a painter, and I'm not a programmer. I built a team of AI bots to help run my art studio. When they keep doing the same task the same way, I turn it into code with tests, so it stays the same every time.

## What I've built

**[aefa-studio-tools](https://github.com/AshleighEWrites/aefa-studio-tools)** is four small tools, each with its own tests that run on every push:

- **[Living Canvas](https://github.com/AshleighEWrites/aefa-studio-tools/tree/main/living-canvas)** turns a painting photo into a slow reveal video in 16:9 and 9:16, then measures the files to check them.
- **[Email checker](https://github.com/AshleighEWrites/aefa-studio-tools/tree/main/email-checker)** checks outgoing studio email against a set of style rules and says PASS or FAIL with reasons.
- **[Code sender](https://github.com/AshleighEWrites/aefa-studio-tools/tree/main/code-sender)** is a spaced, capped Gmail send queue with a dry run mode that is on by default.
- **[Funnel tracker](https://github.com/AshleighEWrites/aefa-studio-tools/tree/main/funnel-tracker)** counts emails sent, replies and booked calls from a simple sheet.

## Stack

Python 3.11, Node.js, Google Apps Script, ffmpeg, pytest and GitHub Actions.

## How I work

- The bots handle judgment work. Anything repeated becomes code.
- Every tool has tests, and the tests use made-up data only.
- Anything that sends mail starts in dry run, and I read the log before I switch it on.
- Each repo has one job and a README that shows a real run.

## Find me

- Website: https://www.ashleighelizabethfineart.com/
- X: https://x.com/AshleighEWrites

Code in my repos is shared for viewing only. All rights reserved.
