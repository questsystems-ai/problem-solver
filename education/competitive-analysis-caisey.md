# Competitive Analysis: Caisey + The Missing Layer

*Captured 2026-04-01 from WaPo article (Dan Wang, Columbia Business School)*

## What Caisey Is

AI Socratic debate partner for business school case studies. Students argue with it before class. Professor gets transcripts + class position summaries. Voice-based, real-time counterargument, ends with improvement feedback.

Now at Columbia + 15 other institutions (Wharton, Darden, UC Berkeley). Built on faculty expertise infused into prompts.

**Verdict:** Better flashcard. Higher-quality homework prep. Preserves existing model with a shinier surface.

## What It's Missing

**No attestation layer.** Caisey can't prove:
- The student actually had the conversation (vs. sat next to someone who did)
- The conversation covered the actual learning objectives
- The reasoning was the student's own, not pasted from ChatGPT into the voice input
- Learning transfer happened at all

It produces transcripts and summaries, but those are just logs — not cryptographic proof of engagement. It's gameable. And without quantitative backup, there's no way to know if it's actually improving outcomes vs. just making students feel more prepared.

**Band-aid framing:** The whole architecture is designed to protect the existing classroom model — professor as authority, curriculum as fixed, class discussion as the goal. AI is a prep tool for a system that may not need to survive in its current form.

## What's Actually Needed: The Vision

### Attestation-First Learning

Borrow AuthorConsole's model: tamper-evident, cryptographic proof that a human was present and engaged in a specific dialog covering specific material.

- Student opens their adaptive learning environment
- AI runs a personalized case/project/problem session tuned to learning objectives
- Session is logged + hashed: timestamped keystrokes, response patterns, reasoning traces
- Certificate: "This student engaged with [topic] for [duration], covered [objectives], demonstrated [reasoning at level X]"
- Teacher and institution can verify — not just see a transcript, but confirm it's real

### The Classroom Reimagined

Students arrive having already done deep, adaptive, self-directed learning with their AI:
- Project-based and case-based (iSTEM model)
- Accelerated to the individual's pace, not the class median
- AI handles content delivery, feedback, evaluation

In-classroom time becomes:
- Cross-pollination between students (ideas, not information)
- Real-world apprenticeship activities
- Facilitated by the professor as curator/guide, not knowledge authority

### What Happens to Professors

They keep their jobs. But:
- No longer assumed to be the intellectual superior in the room
- Performance metrics become real: are students learning? verifiably?
- Role shifts from lecturer → curator, facilitator, real-world connector
- Less tenure-style job security; more accountability to outcomes

This isn't a threat to good professors. It's a threat to bad ones and to the structural assumption that the credential confers wisdom automatically.

## The Generalist Thesis (Aaron's Edge)

The article confirms: you don't need CS/math to build effective AI education tools. Dan Wang is a business professor. Ying Zhang is an EE professor. What they have is domain expertise + communication skill + the ability to specify what they want AI to do.

The emerging skill isn't technical depth — it's being able to:
- Think broadly across domains
- Communicate precisely about complex problems
- Speak understandably across sectors
- "Tool" AI machines to execute and evaluate

That's the generalist advantage. Broad enough to connect ideas across fields. Clear enough that AI can execute on the vision. Technical enough to validate output.

This is Aaron's exact profile. The Berkeley professor hesitation (tabled) was right to table — the real play is to build the thing, not to get credentialed to talk about it.

## Competitive Moat

Caisey's moat is: faculty relationships + institution contracts + brand.

The attestation layer creates a different moat: **trust infrastructure**. Once schools are issuing verified learning certificates, the network effect is in the certificate — every institution that accepts it raises the value for all others. Same dynamic as AuthorConsole's hash anchor.

The person who builds the attestation standard wins the education AI space, not the person who builds the best tutor.
