# Security Compliance Evidence Automation

A screen that shows a company which security documents are ready, missing or out of date before a customer review or a SOC 2 or ISO 27001 audit.

[Live demo](https://security-compliance-evidence-automa.vercel.app). This is a demonstration with invented data. It has not been used in an audit.

![Dashboard with readiness percentages and the list of the main gaps](docs/screenshot.png)

## How it works

1. The screen lists 24 security requirements and the documents linked to each one.
2. It works out how ready each area is, and marks documents that are too old.
3. A reviewer approves a document, asks for changes or rejects it.
4. The gaps page lists what is missing, who owns it and what to do next.
5. Each decision goes into a log where every line is linked to the one before, so later changes can be detected.

## Try it

```bash
npm install
npm run dev
```

Then open `http://localhost:3000`. No database is needed for the screens.

## Built with

Next.js, React, TypeScript, Drizzle ORM and Neon PostgreSQL.

## What works and what doesn't

- Works: readiness, gaps, reviewer decisions and the linked log, all on sample data.
- It does not collect documents automatically, despite the name.
- The live demo does not save anything: its log API answers 404. To save the log you need your own Neon database. Even then, only the log is saved, not the status of each document.
- The small "db" label next to a new log line can appear even when saving failed.
- The log does not notice a changed reviewer note, or missing last lines.
- The security package is only a preview: no file is produced.
- The API has no login: do not expose it.

More: [technical details](docs/DETAILS.md).
