# Voice of Customer Copilot (concept demo)

A simple web tool idea that turns hundreds of scattered customer comments into clear themes, each backed by real quotes, so a Product Manager can decide what to fix first.

**Live demo:** https://aashibajpai19.github.io/Voice-of-Customer-Copilot/

**PRD:** add the PRD link here

## What the demo does
- Upload a CSV (or use the built-in sample of skincare reviews)
- Data check: empty, junk, duplicate and malformed rows, plus email/phone masking, with kept and removed counts
- Themes with count, share and sentiment split
- Evidence view: real quotes with date and source, each checked for an exact match against the uploaded file
- Flag a wrong theme, mark a theme as acted on with a note, export themes and quotes

## What is real and what is a stand-in
- Real: data check, exact-quote verification, flags, notes, formula-safe export
- Stand-in: themes and sentiment use simple keyword rules instead of AI. Theme accuracy is not yet measured.
- Not built: near-duplicate detection, merge suggestions, Hinglish accuracy testing, file downloads

Everything runs in the browser. Your file is never uploaded anywhere.

## Status
Concept stage. The demo has not been tested with PMs yet. User interviews come first (see PRD section 9).

Built by Aashi Bajpai.
