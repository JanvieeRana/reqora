# Reqora

**Turn one pasted project request into an editable brief, without guessing.**

- Live site: https://janvieerana.github.io/reqora/
- Source code: https://github.com/JanvieeRana/reqora
- Testing log: [TESTING.md](TESTING.md)
- Event: CodeAstra India 2026, National Hackathon (WeCodeCoders), problem statement "BriefReady"
- Team: Vishavdeep Kaur (team leader) and Janvi Rana. Unstop team name: vishavkaur01

## The problem

Freelancers and small teams often get project requests as one-line chat or email messages, such as "Build a modern website quickly." They do not say how many pages are needed, what the site must do, who provides the content, or what "quickly" means. If the builder guesses, the client and builder expect different results.

## What Reqora does

1. You paste one project request.
2. Reqora shows the original text with the matched phrases underlined (straight underline: stated clearly, wavy underline: vague wording).
3. Every point is labelled **Confirmed**, **Unclear** or **Missing**. Confirmed and Unclear points quote the exact phrase from the request.
4. For each Unclear or Missing point it asks a question, and the user can type the client's answer. The answer turns the point into a Confirmed one.
5. It generates three editable boxes: a **project brief**, a **deliverables checklist**, and a prioritised list of **questions for the client**. The brief and checklist use only confirmed details. Everything else says **To be confirmed**.
6. Each box has a Copy button. The whole result can be downloaded as a `.md` file or printed or saved as a PDF.

## How to use it

Open the live site, paste a request (or click one of the three examples), and click **Review request**. To run it locally, download `index.html` and open it in any browser. No installation is needed.

## Architecture and technical decisions

Reqora is a single static file, `index.html`, containing the page, the styles and the logic. There is no server, no database and no network request.

```
Pasted text
   |
   v
analyze(text)  --- uses --->  CATS (what counts as a clearly stated value)
   |                          VAGUE (vague words and the question each one triggers)
   v
list of points: { category, status, quote, position, question }
   |
   +--> render(): highlighted original text + review list
   +--> buildBrief() / buildChecklist() / buildQuestions()
```

Main decisions:

- **Fully rule-based, no AI model.** The problem statement says gaps should be clarified, not invented by a tool. With fixed rules every label can be traced to a rule and a quoted phrase, and the tool cannot make up a detail.
- **11 decision categories.** What to build, pages/screens, features, timeline, budget, who provides what, constraints, who it is for / purpose, technology/hosting, look and feel, and revisions/done. Each category has a priority weight, used to order the client questions.
- **Labelling rule.** Confirmed means a concrete value was found. Unclear means a vague or approximate wording was found (for example "ASAP", "around $800", "tomorrow"). Missing means nothing was found for an important decision.
- **Briefs use only Confirmed points.** This is what stops assumptions appearing as facts.
- **Client answers.** A typed answer to a question becomes a Confirmed point marked "[client reply]".
- **Relevance rules.** For design-only requests (logo, poster, video) the pages, features and technology questions are skipped. For a landing page the pages question is skipped.
- **Privacy.** Text is processed in the browser only. Nothing is stored or sent.
- **Safe display.** Pasted text is inserted as plain text, never as HTML.
- **Accessibility.** Labels are written as text with an icon (not colour alone), visible keyboard focus, form labels, a polite status message, a responsive layout and light and dark modes.

## Tools, libraries, APIs and data

- HTML, CSS and plain JavaScript only.
- No external libraries, APIs, AI models, datasets or templates. System fonts are used.
- Hosting: GitHub Pages.

### AI assistance disclosure

An AI assistant (Claude, by Anthropic) helped us write the code of `index.html`, this README and the testing log, and helped us plan the project. We tested the live site ourselves, decided which problems to fix, and uploaded and published the changes. The rules in the code are plain JavaScript that we can read and explain.

## Testing and progress

We tested the live site with realistic requests and recorded every result in [TESTING.md](TESTING.md). Janvi tested 15 requests and Vishavdeep tested 2 more. Most of Janvi's tests found a real problem, which was fixed and then checked on the live site. Examples:

- "Make me a logo..." was asked about pages, features and technology. These questions are now skipped for design-only requests.
- "Budget around $800" was marked Confirmed. Approximate budgets are now Unclear.
- "Need it by tomorrow" was marked Confirmed. Relative dates are now Unclear.
- "I'll send my photos" was missed. "I'll" and "we'll" are now recognised.
- "cleaner" and "better" were not flagged. Comparative words are now flagged.
- "book appointments" was missed as a feature. Booking phrases are now recognised.

Feedback from other users: [add here: how many people tried it and what they said, or delete this line]

### Progress against our Round 1 plan

Our Round 1 plan named three improvements:

1. **Bigger rule dictionaries:** done in part. The lists were extended after every test (features, vague words, purposes, budgets, dates).
2. **Export:** done. Download as `.md`, and print or save as PDF.
3. **Accessibility:** basics done (see above). More testing planned.

## Team contributions

Planned roles (from our Round 1 plan): Vishavdeep Kaur, team leader, rule engine and content logic. Janvi Rana, front end, testing and documentation.

What each of us did in Round 2:

- **Janvi Rana:** created and published the repository and the live site, tested 15 requests, found the problems listed in the testing log, uploaded each fix, and prepared the documentation.
- **Vishavdeep Kaur:** tested the live site with two requests (A and B in the testing log) and reported the results. [Vishavdeep: add any other work you did, such as commits, or delete this line]

## Known limitations

- Rule-based detection depends on the word lists. Unusual wording can be missed or filed under the wrong category.
- Some phrases are not yet recognised as vague (for example "works smoothly"), and a purpose without "for" in front of it (for example "a clinic booking website") is missed.
- A word can appear twice if it fits two categories (for example "work on mobile" as a feature and as a constraint).
- A place the product will live (for example "clinic website") can be listed as a second thing to build.
- Only English is supported.

## Roadmap (Round 3 and after)

- More vague performance words ("smoothly", "seamless", "efficient") and purpose phrases without "for".
- Fix the gaps found in requests 14 and B (for example "booking system", "choose a time slot", "works smoothly").
- Brief templates for different project types.
- Compare an updated request with the previous one and show what changed.
- A shareable page where the client can answer the questions directly.
- Hindi and Punjabi support.
