# Fieldwork • After applying

[Open the live prototype](https://fieldwork-next-step.joshuasekyerecobblah.chatgpt.site)

## Run locally
 Open `index.html` directly in a browser. No installation, account, network, or API key is needed. Run `node test.cjs` for a simulated interaction test with a minimal DOM stub.

## Try the three situations
- Arcwell Labs invited a follow-up after March 12. Draft a note, change it, save it and reopen it.
- Juniper Works hasn't closed applications. Plan a March 23 status check.
- Tidal Circuit wants an interview response today. Replace the bracketed text with a decision before saving. Check Due today, then undo a saved action in Applications.

## Product decisions
A status alone cannot answer whether to follow up. Two Reviewed applications need different actions based on employer messages. Each suggestion includes its reason and the employer's original note below. The alternative ideas were evaluating relocation costs and explaining qualification matches. Uncertainty after applying can recur for every role, even when the student already knows the job is a good fit.

All names, messages, dates and roles are invented. The demo date is fixed at March 15, 2027. The app uses a manually assigned scenario per role, with no message analysis or account connections. Per-role state lives in memory so a reviewer can reload to repeat the demo. No messages are sent or reminders scheduled. Due today tracks planning tasks. Saving a draft completes the drafting step only.

## AI and review
OpenAI ChatGPT (Codex) wrote the prototype, simulated tests and initial README. The agent was asked to keep data fictional, use no real account data, let the student decide what to say, and keep publication under human control. An initial AI-generated relocation calculator was discarded because the student chose uncertainty after applying. A proposed interview reply was left incomplete so the tool cannot assume availability.

## How to test the idea
Compare the share of students who correctly choose whether to wait, follow up, or reply within 30 seconds with and without the suggestion. Check whether they can cite the detail in the recruiter note that informed their choice.
