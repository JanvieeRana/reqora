# Reqora testing log

Live site: https://janvieerana.github.io/reqora/
Repository: https://github.com/JanvieeRana/reqora
Testers: Janvi Rana (requests 1 to 15), Vishavdeep Kaur (requests A and B below)

How we test: we paste a realistic project request into the site, check whether each point is labelled correctly (Confirmed, Unclear or Missing), note any problem, fix the rules in `index.html`, commit, and test again on the live site in a private window.

---

## Request 1

**Request:** "Make me a logo for my startup."
**Date:** 5-6 December 2026
**Tested by:** Janvi

- **Found correctly:** "logo" (what to build) and "for my startup" (who it is for).
- **Problem:** The site asked about pages, features and technology, which do not apply to a logo.
- **Fix:** Those three questions are now skipped for design-only requests (logo, poster, brochure, video, presentation).
- **Result after the fix:** Missing dropped from 8 to 5.

## Request 2

**Request:** "I need a portfolio website, 4 pages, by 15 January. I'll send my photos."
**Date:** 6 December 2026
**Tested by:** Janvi

- **Found correctly:** portfolio website, 4 pages, deadline by 15 January.
- **Problem:** "I'll send my photos" was not recognised as a responsibility, so "Who provides what" showed as Missing.
- **Fix:** The rule now accepts "I'll" and "we'll" (straight and curly apostrophe).
- **Result after the fix:** Confirmed 4 to 5, Missing 7 to 6. "I'll send my photos" is Confirmed under "Who provides what".

## Request 3

**Request:** "Build an e-commerce store for handmade candles. Needs payment and a cart. Budget around $800."
**Date:** 6 December 2026
**Tested by:** Janvi

- **Found correctly:** e-commerce store, payment, cart.
- **Problem:** "around $800" was marked Confirmed even though it is only approximate.
- **Fix:** A budget that follows "around", "about", "approximately" or "roughly" is now Unclear, with a question asking for the real maximum.
- **Result after the fix:** Confirmed 4 to 3, Unclear 0 to 1. The brief now shows "Budget: To be confirmed".

## Request 4

**Request:** "Looking for someone to make a cool app ASAP."
**Date:** 6 December 2026
**Tested by:** Janvi

- **Found correctly:** "app" is Confirmed. "cool" is Unclear (look and feel). "ASAP" is Unclear (timeline).
- **Problem:** None. It worked as expected.

---

## Request 5

**Request:** "Can you design a poster for our college fest? Colours should be blue and white. Need it by tomorrow."
**Date:** 6 December 2026
**Tested by:** Janvi

- **Found correctly:** "poster", "for our college", and the pages, features and technology questions were correctly skipped.
- **Problem 1:** "Colours" and "blue and" were reported as two separate, incomplete points.
- **Problem 2:** "by tomorrow" was marked Confirmed even though it depends on the day the message was sent.
- **Fix:** Whole colour phrases are now matched. Relative dates (tomorrow, tonight, end of the month) are now Unclear.
- **Result after the fix:** Confirmed 5 to 3, Unclear 0 to 1. "Colours should be blue and white" is one Confirmed point, and "by tomorrow" is Unclear with a question asking for the exact date.

---

## Request 6

**Request:** "We need a dashboard to track sales, with charts and filters. Must work on mobile. Deadline is within 3 weeks."
**Date:** 6 December 2026
**Tested by:** Janvi

- **Found correctly:** "dashboard", "filters", "work on mobile", the timeline "within 3 weeks", and the constraint "Must work on mobile".
- **Problem 1:** "charts" was not found as a feature.
- **Problem 2:** "to track sales" was not recognised as the purpose, so the site still asked what the project was for.
- **Known limitation (not changed):** "work on mobile" appears twice, once as a feature and once inside the constraint.
- **Fix:** Added chart-related features (charts, graphs, order tracking, export, inventory, invoices, user accounts, profiles, comments, ratings). Phrases like "to track sales" or "to showcase my work" are now found as the purpose. The category is now named "Who it is for / purpose".
- **Result after the fix:** Confirmed 5 to 7, Missing 7 to 6. "charts" is a Confirmed feature and "to track sales" is Confirmed under "Who it is for / purpose".

---

## Request 7

**Request:** "Create a simple blog for my travel stories. Something like Medium but cleaner."
**Date:** 6 December 2026
**Tested by:** Janvi

- **Found correctly:** "blog" (what to build), "simple" flagged as Unclear.
- **Problem 1:** "cleaner" was not flagged as vague, so "Look and feel" wrongly showed as Missing.
- **Problem 2:** "blog" appeared twice, once as what to build and once as a feature.
- **Problem 3:** "for my travel stories" was not recognised as the purpose.
- **Problem 4:** "Something like" was quoted without the name it refers to.
- **Fix:** Comparative words (cleaner, simpler, nicer, prettier, sleeker, cheaper) are now flagged as vague. "Something like Medium but cleaner" is quoted in full, with a question about what to take from it (layout, features or style). "blog" is only a deliverable. Purposes such as "for my travel stories" are recognised.
- **Result after the fix:** Confirmed 2 ("blog" and "for my travel stories"), Unclear 2 to 3 ("simple", "Something like Medium but cleaner", "cleaner"), Missing 7 to 6. "Features" is now correctly Missing, because the client never listed any.

---

## Request 10

**Request:** "Revamp our company website. Make it better and more user-friendly."
**Date:** 7 December 2026
**Tested by:** Janvi

- **Found correctly:** "website" (what to build) and "user-friendly" flagged as Unclear.
- **Problem 1:** "and more" was flagged as vague, but in "better and more user-friendly" it only means "more user-friendly".
- **Problem 2:** "better" and "Revamp" were not flagged, although "make it better" needs a clarifying question.
- **Fix:** "and more" is only flagged when it ends a list (for example "photos, videos and more."). Words like better, improve, revamp, upgrade, enhance and refresh are now Unclear, with a question about what should change and how we will know it is better.
- **Result after the fix:** Confirmed 1 ("website"), Unclear 2 to 3 ("Revamp", "better", "user-friendly"), Missing 8. "and more" is no longer flagged.

---

## Request 8

**Request:** "Need a landing page for our product launch. Professional design. Budget is flexible."
**Date:** 6 December 2026 (problems found); fix checked on the live site on 7 December 2026
**Tested by:** Janvi

- **Found correctly:** "landing page" (what to build) and "Professional" flagged as Unclear.
- **Problem 1:** "Budget is flexible" was filed under "Revisions / done" with the question "How will we measure 'flexible'?", and the budget showed as Missing.
- **Problem 2:** "for our product launch" was not recognised as the purpose.
- **Problem 3:** The site asked "How many pages or screens are needed?" for a landing page, which is a single page.
- **Fix:** "Budget is flexible", "flexible budget", "negotiable" and "low budget" are now Unclear budget points, with a question about the real maximum. Purposes such as "for our product launch" are recognised. The pages question is skipped for landing pages.
- **Result after the fix:** Confirmed 1 to 2 ("landing page", "for our product launch"), Unclear 2 ("Budget is flexible", "Professional"), Missing 7 to 5. The pages question no longer appears.

---

## Request 9

**Request:** "Build a chatbot for our clinic website. It should book appointments. I will approve the final version."
**Date:** 7 December 2026
**Tested by:** Janvi

- **Found correctly:** "chatbot" (what to build), "I will approve the final version" (who provides what), and "for our clinic" (purpose).
- **Problem:** "book appointments" was not found as a feature, so "Features" showed as Missing even though the client named one.
- **Known limitation (not changed):** "website" is listed as a second thing to build, although here it only says where the chatbot will live.
- **Fix:** "book" followed by appointments, classes, tickets, rooms, tables, slots, sessions or orders is now recognised as a feature.
- **Result after the fix:** Confirmed 4 to 5 ("book appointments" is now Confirmed under Features), Missing 7 to 6.

---

## Request 11

**Request:** "I want a food delivery app with login, order tracking and online payment. Use Flutter. Launch by 1 March."
**Date:** 7 December 2026
**Tested by:** Janvi

- **Found correctly:** "app" (what to build), the features "login", "order tracking" and "payment", the deadline "by 1 March", and the technology "Flutter".
- **Problem:** None. It worked as expected (Confirmed 6, Unclear 0, Missing 6).
- **Known limitation (not changed):** "food delivery" describes what the app is for, but it is not recognised as the purpose, so "Who it is for / purpose" shows as Missing.

---

## Request A (tested by Vishavdeep)

**Request:** "Need an app for my gym, something like Cult.fit but cheaper. Members should be able to book classes and pay online. Launch soon, I'll share more details later."
**Date:** 8 December 2026
**Tested by:** Vishavdeep

- **Result:** Confirmed 4, Unclear 3, Missing 4.
- **Found correctly:** "app" (what to build), "book classes" and "pay online" (features), "for my gym" (purpose). "something like Cult.fit but cheaper", "soon" and "cheaper" were flagged as Unclear, each with a question.
- **Problem:** None. "I'll share more details later" was correctly not treated as a responsibility.

## Request B (tested by Vishavdeep)

**Request:** "Create a clinic booking website that works smoothly and is ready by 15 January."
**Date:** 8 December 2026
**Tested by:** Vishavdeep

- **Result:** Confirmed 3, Unclear 0, Missing 7.
- **Found correctly:** "website" (what to build), "booking" (feature), "by 15 January" (timeline).
- **Problem 1:** "works smoothly" was not flagged as vague, although it has no measurable meaning. It should be Unclear.
- **Problem 2:** "clinic" was not recognised as the purpose, because the request has no "for" before it.
- **Status:** Not fixed before the Round 2 deadline, to keep the submitted version stable. Both are on the Round 3 list (more vague performance words such as "smoothly", "seamless" and "efficient", and purpose phrases without "for").

---

## Request 12

**Request:** "Make a short promo video for Instagram, around 30 seconds. Two rounds of revisions included. Budget ₹5,000."
**Date:** 9 December 2026
**Tested by:** Janvi

- **Result:** Confirmed 4, Unclear 1, Missing 4.
- **Found correctly:** "promo video" (what to build), "₹5,000" (budget), "Two rounds of revisions" (revisions), "Instagram" (platform, filed under Technology / hosting). "around 30 seconds" was flagged as Unclear, with the question "Is 'around 30 seconds' the exact video length, or can the duration vary?". Timeline, who provides what, who it is for and look and feel were Missing, which is correct.
- **Problem:** None that needs a fix. "Instagram" is a platform, not a technology, so it is filed under a slightly wrong heading.

---

## Request 13

**Request:** "Need a website for my gym, few pages, low budget, quick turnaround."
**Date:** 9 December 2026
**Tested by:** Janvi

- **Result:** Confirmed 2, Unclear 3, Missing 5.
- **Found correctly:** "website" (what to build) and "for my gym" (purpose). "few pages", "quick" and "low budget" were flagged as Unclear, each with a question.
- **Problem:** None that needs a fix. Minor: the quote is "quick" and not the whole phrase "quick turnaround".

---

## Request 14

**Request:** "Build a booking system for my salon. Customers should choose a time slot. Hosting on AWS."
**Date:** 9 December 2026
**Tested by:** Janvi

- **Result:** Confirmed 4, Unclear 0, Missing 7.
- **Found correctly:** "booking" (feature), "for my salon" (purpose), "Hosting" and "AWS" (technology / hosting).
- **Problem 1:** "What to build" showed as Missing, although the request says "Build a booking system". The word "system" is not in the list of things to build.
- **Problem 2:** "choose a time slot" was not found as a feature.
- **Status:** Not fixed before the Round 2 submission, to keep the submitted version stable. Both are on the Round 3 list (add "system" and similar words to the deliverables, and more booking and selection phrases to the features).

---

## Request 15

**Request:** "Need a high-quality, scalable platform for students, etc."
**Date:** 9 December 2026
**Tested by:** Janvi

- **Result:** Confirmed 2, Unclear 3, Missing 6.
- **Found correctly:** "platform" (what to build) and "for students" (purpose). "etc.", "high-quality" and "scalable" were flagged as Unclear, each with a question.
- **Problem:** None. Minor: "high-quality" and "scalable" give two separate points under "Revisions / done", although both ask the same thing (how to measure it).
