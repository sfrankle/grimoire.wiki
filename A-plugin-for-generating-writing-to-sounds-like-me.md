Prior art for a grimoire plugin that trains an agent on a person's writing and then drafts in that voice.
Written December 2026, before any code, from seven public guides.

## The problem

Ask a model to help you write and it writes like a model.
It knows nothing about how you write, so it falls back on the average of its training data.
Every guide below solves this the same basic way: no retraining, just a written description of your voice that the model reads before it drafts.
They differ on what that description should contain and how to build it.

## Sources

| Source | What it is | Most useful idea |
|---|---|---|
| [Noren: How to train AI on your writing style](https://usenoren.ai/train-ai-on-your-writing-style) | Product guide, seven steps | Split the profile into a core voice and per-format sections; every rule should trace back to a line in a sample |
| [Teaching AI to Write Like Me](https://dev.to/eddieajau/teaching-ai-to-write-like-you-3aae) (dev.to) | One person's experiment with 169 of their own posts | Voices change over years, so date samples; test the profile against your past AI-assisted posts to see where the AI leaks through |
| [Effortless Academic: train AI to write in your academic style](https://effortlessacademic.com/how-to-train-ai-to-write-in-your-academic-style/) | A one-paragraph "style blueprint" | Analyse at length first, then compress into short imperative instructions |
| [Dave Thackeray: How to make AI write like you](https://medium.com/@DaveThackeray/how-to-make-ai-write-like-you-e620e7d3733d) (Medium) | A generic list of "write like a human" rules | Layering: a generic anti-AI baseline under the personal profile |
| [HubSpot: Teach AI to write like you](https://offers.hubspot.com/view/teach-ai-to-write-like-you) | Three context files, by Kieran Flanagan | Voice is not enough: also an audience file and a taste file, with a "taste pass" over every draft |
| [WritebookAI: How to train AI to write like you](https://writebookai.com/how/train-ai-to-write-like-me) | Product guide with a testing method | Profile as a table of evidence, use-this and avoid-this; never let the model add facts; a blind test with a reader who knows you |
| [AI Blew My Mind: Claude writing skills](https://aiblewmymind.substack.com/p/claude-skills-ai-write-like-you) (Substack, partly paywalled) | Voice, audience and business-context skills | With no samples, have the AI interview you and answer out loud; the transcript becomes the sample |

## Where they agree

- **Concrete rules beat adjectives.** "Warm, confident, conversational" gives a model nothing to act on, and it falls back on a stereotype of those words. "Sentences mostly under 20 words; end on the next step, never a summary line" works.
- **Show evidence.** Each rule should point at something in your real writing.
- **Say what is absent.** A list of words and moves you never use (and models overuse) does as much work as the positive rules.
- **Samples must be really yours.** Written by you, without AI help, for real readers. Text edited by an AI or a colleague teaches their voice, not yours.
- **Style and substance are separate.** The profile says how to write; you still supply the ideas, facts and examples for each piece.
- **Test on a new topic** the samples don't cover, then sharpen the vague rules.
- **Keep the profile as a portable file**, not locked inside one tool's settings.

## Where they disagree

- **How many samples.** The dev.to author suggests 20 to 30 pieces; Effortless Academic says fewer is better, because a model skims long input. Both are right: analyse each sample on its own, then merge, so volume no longer costs attention.
- **Adjectives.** Effortless Academic builds its blueprint from adjectives; Noren and WritebookAI say that is exactly what fails. We side with the latter.
- **Generic humanising rules.** Thackeray's list includes adding imperfections and personal anecdotes. For anything factual, like a CV or a cover letter, that invites invented experience. We drop those.

## Ideas worth taking

- **Layers.** A core voice that holds everywhere, plus thinner layers for context. Noren layers by format; the dev.to author uses two dials (formality and depth).
- **Anti-examples.** Two or three passages that come close to the voice but miss, labelled "not like this" (WritebookAI).
- **Signature phrases with a limit**, so they don't turn into tics in every paragraph (WritebookAI).
- **Taste.** What you think good writing is, written by you, used to critique each draft (HubSpot).
- **A fresh review.** A new session reviews the draft against the profile and catches what the drafting session had got used to (dev.to).
- **No invented facts.** Forbid any fact, story or number not in your notes, and mark guesses for checking (WritebookAI).
- **Interviews and dictation.** Speech shows natural rhythm better than polished writing, and fills gaps where you have no samples (WritebookAI, AI Blew My Mind).
- **Strip names** of clients and colleagues from samples before storing them (WritebookAI).

## What none of them covered

All seven treat a person as having one voice, perhaps adjusted by format or formality.
Many people write in several domains: someone who works as an engineer and also as a designer uses different vocabulary, notices different things and counts different things as proof.
None of the guides handles writing in a domain where you have no unassisted samples yet, which is the common case when changing careers.

## What it led to

The plugin design (kept as a local spec, not in the repo) settles on:

- Three layers combined at write time: **core** voice, **hats** (domain identities such as engineer or designer, holding only what differs from core) and **formats** (CV, cover letter, cold email, holding structure and conventions).
  Format rules learned in one hat carry over to another.
- Samples labelled by use: **voice** (teaches style; must be your own unassisted writing), **content** (teaches vocabulary and subject only; the one place AI-assisted writing is allowed) and **structure** (teaches a format's layout; may be other people's documents).
- Two skills.
  `train` analyses samples one at a time, proposes profile changes for approval, reports thin evidence, and can interview you instead.
  `write` drafts from a brief and your notes, reviews in a fresh context, checks for AI tells, and marks guesses with `[CHECK]`.
- Deferred: learning from the edits you make to finished drafts.
