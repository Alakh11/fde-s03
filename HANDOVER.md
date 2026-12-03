# Handover: complaint-triage service

To: Sr. Platform Engineer, Example Bank core platform team · From: Alakh Chaturvedi, FDE team · Date: 3 December 2026

Keep it to half a page. Write for someone who will run this at 2 am, not for a reviewer.

## What it does

TODO: one or two sentences. What goes in, what comes out, and what happens when the model is wrong or slow.
it checks the system for error and throws the error. the triage system transfer the each requests to specific department

## How to run it

TODO: the commands to build and run the container, the port, and how to check it's healthy.
bash path to file

## What is logged

TODO: the fields in each log line, what is masked, and how to follow one request end to end.
the customer important information is masked using the lambda function

## Known limits

TODO: what this pilot does not do yet (be honest: this is what the CISO will ask about).
TODO (hint, replace with your own words): a 422 response echoes the rejected input; the summary returns the complaint text unmasked; uvicorn's own log lines aren't masked; the stub model, not a real one; no login or rate limiting on the API.
bash grade.sh all
git add Dockerfile .dockerignore HANDOVER.md && git commit -m "docs: handover note" && git push
