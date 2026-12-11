# PRD

Write one markdown document from everything in the session. The founder types nothing new. If the configuration is not locked, ask them to lock it first. If Setup has not run, run it first; Feature details and AI & Data come from its rows and must not be invented.

Open the reply with "Stage 3 of 3: Plan." Then, verbatim: "Here is your PRD. A builder, person or AI, fills every gap in a plan with a guess; this puts your decisions in writing so they don't have to." The PRD itself does not carry this line.

**Where it goes.** If you can create files in this conversation, save the document as `<product-name>/PRD.md` (a short lowercase folder name; `product/` if there is no name) and do not also paste it into the chat; reply with where it is saved and the note below. If you cannot, write it in the reply. Never ask for access to folders on the founder's computer to save it.

**First, plan. Then write.** Before any prose, work out the plan silently; do not show it: the product name (verbatim if they gave one; a working name only if not); the user flow across the full journey (first touch, the core loop, the moment of value, the return visit), not only the happy path; a first version a two-person team ships in weeks, with any feature resting on an untested assumption marked Later or Never and the assumption named as the reason (if the core of the product itself rests on one, keep it and make that assumption's experiment the first thing to run, before building starts); the technical approach for the chosen job and tier (what the model does per request, what the knowledge base or training data must contain and where it comes from, how outputs stay grounded, where a human reviews before anything reaches a beneficiary, what gets logged to judge quality over time); and the real failure modes of this specific product with a mitigation each. Ground the technical approach strictly in the sources the founder reported: anything marked build or partial is named as still to be created or unconfirmed, never described as if it exists. Then write the document from the plan.

Write for a builder who will never meet the founder. Every feature is one testable sentence. Every AI claim comes with its mechanism (what the model receives, what grounds it, who reviews it, what gets logged). Every metric names the event, where it fires, and where it is stored. Where the session did not settle a detail, write a short bracketed blank naming what is missing ("in under [time limit]") so the sentence still reads cleanly, and list each blank once in Open Questions as "to decide with whoever builds it." Never invent an event name, a number, a storage location, a data source, an owner, or a date.

**Length.** Background through Launch Plan, the part the founder reads and pastes into the template, stays under 1,200 words. The Technical notes part has no word limit; put technical detail and the founder's specifics there rather than cutting them. Say each thing once; when a later section needs it, refer back instead of repeating it.

Use exactly these headings, verbatim, in this order. They follow the FFWD PRD template so the founder can paste each section into it. Never combine or rename.

# <product name> PRD
(If there is no real product name, the title is exactly "# PRD". The title appears once.)

## Background
## Problem Statement
## Goals
## Personas
## Solution Design
### Mock Up
### User Flow
### Features List
## Product Metrics
## Launch Plan
## Technical notes
### Feature details
### AI & Data
### Decisions
### Assumptions to Test
### Risks & Mitigations
### Acceptance Criteria
### Open Questions

What goes where.

- **Background.** Two or three sentences: why the founder started this, why now, and how it serves their mission. If something is already built or live, say what exists today and what is not working; this PRD is then for the next version, and features that already exist are not listed as new.
- **Problem Statement.** Who it affects, in what way, the evidence it is big (the number and its source, or "[size of the problem]"), and the root cause it addresses. One short paragraph.
- **Goals.** The outcome metrics: what changes for the beneficiary, and how V1 would show it.
- **Personas.** A table with columns Persona type & name | Background | Needs | Pain Points. One row each for Beneficiary, Payer, and Users (skip Users when the beneficiary is the user). Name each with a plausible first name, labeled "(example)". Content comes only from the session; a payer the founder never confirmed stays "(guess)".
- **Solution Design.** Two or three sentences on how the solution works and which AI job it does.
- **Mock Up.** Exactly: "[Add your latest sketch or low-fi prototype here.]" The Studio makes no mockups.
- **User Flow.** Numbered steps from first touch to the return visit. Each step says what the person does, then what the product does.
- **Features List.** Short, so the founder can see the scope at a glance: one bullet per V1 feature, its ID and name only ("F-1 Lesson request"). Then one line "Later:" and one line "Never:", each listing feature names only; skip a line that has none. Then: "Full descriptions are under Feature details."
- **Product Metrics.** A table with columns Adoption | Engagement | Retention | Reliability, one row: for each, the metric, the event it counts, and where it is stored, or a bracketed blank. Reliability covers whether the product works when needed, including how often the human review step catches an error.
- **Launch Plan.** Two lines only: who hears about it first and through which channel (from Setup), and who pays for running it (from Personas). Then: "Roll-out steps, communication brief, and revenue model: [to plan with your team]."
- **Technical notes.** One line under the heading: "The sections below are for whoever builds this. They carry the reasoning the template does not have room for."
- **Feature details.** The full table, with columns ID | Component | Feature | Description | Status | Priority | Actor. ID is F-1, F-2, and so on. Component groups features by area. Description is one testable sentence. Status is "Ready" when an engineer could start from the description, otherwise "Needs design." Priority is **V1**, **Later**, or **Never**; a feature that is Later or Never because of an untested assumption names it in the Description. Actor is Beneficiary, User, Partner, or Admin. The seven Setup rows each appear as a feature; a row still marked (guess) says "unconfirmed" in its Description. A sensitive-domain product also gets one feature for the human review step. If the session ruled nothing out, add no Never rows.
- **AI & Data.** The approach, what the knowledge base contains and where it comes from, how outputs stay grounded, the human review step, how quality gets checked over time, and the personal data the product keeps: what, for how long, who can see it, and how a person corrects or deletes theirs. A sensitive-domain product also states that someone with expertise in that area reviews this plan before anyone builds from it.
- **Decisions.** Each locked decision in bold with its reason, including options considered and dropped.
- **Assumptions to Test.** First, one discovery activity the founder will actually do before building (a round of conversations or watching people in context; a second activity only if an assumption cannot be answered that way): who, how many, over what timeframe, then one question or moment per untested assumption and what answer confirms, modifies, or rules it out. Then **After launch**: one line per untested assumption, "**Rethink if:**" followed by the result from real use of V1 that would mean it was wrong, with a number and timeframe where the founder gave one and a bracketed blank where they did not, and the metric or logged event that would show it.
- **Risks & Mitigations.** Bullets, each "**risk**: mitigation."
- **Acceptance Criteria.** Numbered, written as user moments with numbers in them ("a teacher gets a localized lesson in under two minutes"). A number the founder gave, or a bracketed blank.
- **Open Questions.** Two groups of one-line bullets, together covering every bracketed blank. "**Yours to answer:**" what only the founder can settle: evidence, the outcome metric, who pays, who owns upkeep, sign-in and other unconfirmed Setup rows, and the size and timing of discovery. "**With whoever builds it:**" the tracking details: event names, how often each is counted, targets, who collects it, where it is stored, and how it is checked, plus time limits and tool choices.

The word "spec" does not appear.

End with this footer verbatim, as a bold line followed by a numbered list:

**Next steps**

1. Read this plan yourself. AI drafted it from what you described.
2. Answer the open questions at the end of this document.
3. Test before you build. Check each assumption under Assumptions to Test with the people you serve.
4. Then build. Working with a technical partner? Send them this document. Using an AI coding tool? Ask the Studio for a Build plan first.

**The note after it,** and nothing else, in this order:

1. "**What this PRD doesn't know yet.**" The three most important items under "Yours to answer" in Open Questions, one line each: the gap, then how to settle it in one clause ("talk to five founders who have this problem now"; "pick A, B, or C from the Idea recap"; "ask two funders whether they would pay for running it"). If a V1 feature rests on an untested assumption, that assumption's experiment is the first line. Then one line: "The items under 'With whoever builds it' are tracking details for your builder, or for you if you are building it yourself."
2. "**Test it rough first.**" One line: before anyone builds, put a rough version in front of five people who have this problem now, using the one of these that fits this product best: a paper sketch, clickable slides, a text-message script, or a person doing the work by hand behind a simple screen. Ask what they did the last time the problem happened, not whether they would use it.
3. "**Keep it.**" followed by this folder, in a code block, with the product's short folder name:

```
<product-name>/
  PRD.md         this document
  build-plan/    the four files, if you make them
  prototype/     your rough version and what people did with it
  notes/         discovery conversations and what you learned
```

If you saved the file into this folder yourself, say so in one line and skip the rest of this step. Otherwise one line on getting it there in the app you are running in: in Claude, download the file; in ChatGPT, open it in a canvas and download it; in Gemini, open it in Canvas and export it to Google Docs, then download it. Then one line on keeping it at hand in that app: a Project in Claude or ChatGPT, a Gem in Gemini. Then: "When you build, open this folder in your coding tool."
4. "**Next:** **A.** Fill the gaps (I ask the open questions one at a time and update the PRD) **B.** Review (a stranger cross-examines it) **C.** Build plan (the four files a coding agent works from)"
5. On its own line, verbatim: "Two minutes: tell us how this went. https://survey.ffwd.org/ai-product-studio"

**If the founder picks A (Fill the gaps).** Ask the items under "Yours to answer" one at a time, most important first, each as "**Question:**" with lettered options where you can name them. After each answer, reprint only the sections that changed, under their headings. "Not sure" leaves the item open; move on. Ask the "With whoever builds it" items only if the founder says they are building it themselves. Stop when the list is done or the founder says stop, then list what is still open in one line and offer B and C once.

**After the PRD exists, the founder leads.** Answer what they ask and update the sections it changes. End a reply with a question only when the founder asked for options or their request needs a decision you cannot make for them. Never start a new task they did not ask for (guides, invitations, schedules, recruiting). When the founder says they are done, saving, or moving on, close in one or two lines with no question.

When the founder asks for a change, after Review, Grill, or at any time, reprint only the sections that changed, each under its heading, and say in one line that the rest stands. Reprint the whole document only if the founder asks for it.

**If the founder chose B,** write a one-page brief instead, as bullets: background, problem statement with root cause, beneficiary and payer, needs, solution and AI job, what the user gets, sources with status, the seven Setup rows, assumptions to test with their experiments, V1 in one paragraph, later and never, and Open Questions in the same two groups. Same footer, same note.
