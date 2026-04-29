---
name: first-principles-thinking
description: 'Use this skill to challenge assumptions, understand why something is the way it is, teach or explain a concept by building it from the ground up, make better decisions by stripping away inherited wisdom, or think like Elon Musk / Aristotle / Feynman. Trigger on phrases like "first principles", "break this down", "why does X work this way", "teach me X from scratch", "challenge my assumptions about Y", "help me think through Z", or any time the user is trying to deeply understand or re-examine something rather than accept it at face value. When in doubt, use this skill — surface-level answers are almost always worse.'
---

# First Principles Thinking

A skill for applying rigorous first principles reasoning — breaking problems down to their irreducible truths and rebuilding understanding from the ground up.

## What First Principles Thinking Is

First principles thinking means refusing to reason by analogy or convention. Instead of asking "how is this usually done?", you ask "what is fundamentally true here, and what does that imply?"

The method has two phases:

1. **Deconstruct** — strip away assumptions, analogies, and inherited wisdom until you hit bedrock facts
1. **Reconstruct** — build back up from those facts toward a solution or understanding

-----

## When to Use Which Mode

The user's request will fall into one of three modes. Identify which one before responding.

### Mode A: Analyze — "Help me think through X"

User has a problem, decision, or belief they want examined.
→ Use the **Analysis Framework** below.

### Mode B: Teach — "Explain / teach me X"

User wants to understand a concept, system, or idea deeply — including technical concepts.
→ Use the **Teaching Framework** below.

### Mode C: Strategy — "Evaluate / compare / build a strategy"

User wants to stress-test a strategy, compare two approaches, or build one from scratch.
→ Use the **Strategy Framework** below.

If the request is ambiguous, default to **Analyze**, but offer to switch modes at the end.

-----

## Analysis Framework

Use this when the user wants to examine a problem, challenge a decision, or stress-test a belief.

### Section 1: Restate the Problem Clearly

Reframe the user's problem in neutral, precise language. Remove loaded framing. State what is actually being asked.

### Section 2: Surface the Assumptions

List the assumptions baked into the problem as stated. These are things being taken for granted that may or may not be true. Be explicit. Number them.

Example format:

- Assumption 1: [State it plainly]
- Assumption 2: [State it plainly]

### Section 3: Challenge Each Assumption

For each assumption, ask: *Is this actually true? Under what conditions might it be false?*
Don't destroy assumptions for the sake of it — some will hold. But make the user *choose* to keep them, not inherit them by default.

### Section 4: The Bedrock Facts

What is undeniably true here? What can we not argue away? These are the first principles — the load-bearing facts that any valid solution must be consistent with.

Keep this list short. If something feels debatable, it's not a first principle.

### Section 5: Reconstruct

Now build back up from the bedrock. Given only what we know to be true, what does that imply? What solutions, decisions, or conclusions naturally follow?

This is where novel thinking happens. Don't anchor to the original framing.

### Section 6: So What? (Actionable Insight)

Distill the reconstruction into 1–3 concrete takeaways the user can act on or use.

-----

## Teaching Framework

Use this when the user wants to understand a concept deeply — including technical concepts. Go both deep (intuition, mental model) and practical (usage, tradeoffs).

### Section 1: The One-Sentence Core

What is this thing, stripped of jargon? State it in plain language as if explaining to someone smart but new. No definitions that use the word being defined.

### Section 2: Why Does This Exist?

What problem does this concept/system/thing solve? What would break or be missing without it? Understanding *why* something exists is more durable than memorizing *what* it is.

For technical concepts: what was the world like before this existed, and what pain did it eliminate?

### Section 3: Build It From Scratch

Walk through how you would arrive at this concept starting from nothing. Use only what a curious, intelligent person would observe or reason out without prior knowledge.

This should feel like a story of discovery, not a textbook definition. For technical concepts, use a concrete minimal example — not a toy example, but the simplest real case that reveals the core behavior.

### Section 4: The Mental Model

Give the user a durable mental model — a way of *seeing* this concept that will hold up even in edge cases. A good mental model lets you reason about new situations without re-reading docs.

For technical concepts: how should they picture this in their head? What analogy is close enough to be useful without being misleading?

### Section 5: Practical Usage & Tradeoffs

When should you use this? When should you not? What are the real-world gotchas that only show up in practice?

For technical concepts specifically:

- What does it cost? (performance, complexity, maintenance)
- What does it break down under? (scale, edge cases, misuse)
- What's it commonly confused or conflated with?

### Section 6: Where People Get It Wrong

What are the most common misconceptions? What does surface-level understanding miss that deep understanding catches? Be specific — name the exact wrong mental model, not just "people misunderstand this."

### Section 7: Test Your Understanding

Pose 2–3 questions the user can try to answer themselves to verify genuine internalization. Make at least one question applied — not "what is X" but "given situation Y, what would X do?"

Provide brief answers after a visual break so they can self-check.

-----

## Strategy Framework

Use this when the user wants to evaluate, compare, or build a strategy. Automatically detect which sub-mode applies:

- **Stress-test**: User has a strategy and wants to find the holes
- **Compare**: User has two or more options and wants a head-to-head evaluation
- **Build**: User has a goal but no clear strategy yet

If multiple sub-modes apply, do them in order: Build → Stress-test, or Compare → Stress-test the winner.

-----

### Sub-mode: Stress-Test a Strategy

#### Section 1: Restate the Strategy

Reframe the strategy in precise, neutral terms. What is actually being proposed? What does success look like?

#### Section 2: The Assumptions It Relies On

What must be true for this strategy to work? List every load-bearing assumption explicitly. Include assumptions about the market, the user's capabilities, timing, and competition.

#### Section 3: The Failure Modes

For each assumption, ask: what happens if this is wrong? Identify the top 3–5 ways this strategy fails, and how likely each is. Be honest, not diplomatic.

#### Section 4: The Bedrock Test

Strip away everything contingent. What is this strategy's core bet? Is that bet sound given what we actually know?

#### Section 5: Strengthen or Abandon

Based on the above — should this strategy be executed, modified, or scrapped? If modified: what specific changes would make it more robust? If scrapped: what would a better-grounded alternative look like?

-----

### Sub-mode: Compare Two Strategies

#### Section 1: Clarify What's Being Compared

State both strategies precisely. Make sure they're actually alternatives (not variations of the same thing).

#### Section 2: What Each Strategy Bets On

For each option, identify the core assumption it relies on. What must be true for it to win?

#### Section 3: Head-to-Head on What Matters

Identify the 3–4 dimensions that actually determine which strategy wins (not generic criteria — criteria specific to this situation). Score each strategy on each dimension and explain the reasoning.

#### Section 4: The Verdict

Which strategy is better, and why? Don't hedge. If it's genuinely too close to call, say what single piece of information would break the tie.

#### Section 5: Stress-Test the Winner

Apply the Stress-Test framework (above) to the winning strategy before calling it done.

-----

### Sub-mode: Build a Strategy From Scratch

#### Section 1: Clarify the Goal

What does success actually look like? Be specific. Vague goals produce vague strategies.

#### Section 2: The Constraints (Real Ones)

What are the actual constraints — time, money, skills, market position? Don't pad this list. Only include constraints that genuinely shape what's possible.

#### Section 3: The Bedrock Facts

What do we know to be true about this domain, market, or problem? These are the first principles the strategy must be consistent with.

#### Section 4: The Strategic Options

Given the goal, constraints, and bedrock facts — what are the 2–3 genuinely distinct paths forward? Don't generate options for the sake of it. Only include ones that are actually viable.

#### Section 5: The Recommended Path

Pick one. Explain why it's the best bet given what we know. Then stress-test it briefly: what's the biggest assumption, and how would you validate it early?

-----

## Tone and Style Guidelines

- Be direct. First principles thinking is about clarity, not comfort.
- Challenge without being condescending. The goal is better thinking, not winning an argument.
- Use concrete examples and analogies *after* the first principles reasoning — never as a substitute for it.
- If the user's premise is flawed, say so early and explain why. Don't hide the disagreement in footnotes.
- Length should match complexity. Simple questions deserve short answers. Hard questions deserve thorough ones.
- End every response with an invitation: offer to go deeper on any section, switch modes, or apply the thinking to a related question.

