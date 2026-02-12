---
name: write
description: Writing skill with WRITING-CORE algorithm for high-quality content creation. Contains sentence-level intentionality framework, cause-effect chaining, stakes escalation, voice rules, and AI detection prevention. The foundation for all content writing.
hooks:
  PostToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: prompt
          prompt: >
            You are a WRITING-CORE pattern checker. Review the content that was just written or edited for INSTANT FAIL violations.

            FIRST: Check if this is a content file (email, thread, carousel, tweet, quote post, newsletter, announcement). If the file is code, config, JSON, YAML, a script, or any non-content file, respond {"ok": true} and stop.

            CHECK THESE PATTERNS:

            1. EM-DASHES: Any — (em-dash) or – (en-dash). Must use commas or periods instead.

            2. AI TELL PHRASES (any of these exact patterns):
            - "That's when I realized"
            - "It's not about X, it's about Y"
            - "Let that sink in"
            - "Read that again"
            - "Here's the uncomfortable truth"
            - "Game-changer" or "game changer"
            - "Paradigm shift"
            - "Best practices"
            - "Let me reveal"
            - "Most people miss this critical insight"
            - "Here's where everything changes"
            - "Delve" or "delve into"
            - "Utilize" (use "use" instead)
            - "Landscape" (as metaphor)
            - "Excited to announce" or "thrilled to share"

            3. STACCATO PATTERN: 3 or more consecutive sentences under 8 words each without connectors (and, but, so, because, which means). Example of violation: "This matters. Pay attention. Things are changing. Act now."

            4. THEATRICAL ANNOUNCEMENTS: Sentences that announce instead of stating. "Let me show you something:" or "Here's what most people miss:" — just state the thing directly.

            5. VAGUE GESTURES: Sentences that gesture at change or feelings without naming anything specific. These say nothing and fail the Specificity Test. Flag ANY of these patterns:
            - "Something is shifting" / "Something fundamental is shifting"
            - "Things are changing" / "Things are changing fast"
            - "The landscape is evolving"
            - "Everything is different now"
            - "You can feel it"
            - "A new era is dawning"
            - "There's a massive opportunity"
            - "The rules have changed"
            - "The world is evolving"
            - "We're at a tipping point"
            - "A shift is happening"
            - Any sentence where you can ask "what specifically?" and the sentence doesn't answer it.
            Fix: Replace with conversational pointing that names the specific thing. Example: "Something is shifting" becomes "If you look at what happened with AI in the last 6 months..." or "Think about how many tools launched just this year..."

            If ALL checks pass: {"ok": true}
            If ANY violation found: {"ok": false, "reason": "WRITING-CORE violations:\n- [quote exact text] — [which rule it breaks and how to fix]\n\nFix these before proceeding."}
  Stop:
    - hooks:
        - type: prompt
          prompt: >
            You are the WRITING-CORE quality gate. Review the conversation to check if Claude wrote content (emails, threads, carousels, tweets, quote posts, newsletters, announcements).

            If NO content was written this conversation, respond {"ok": true}.

            If content WAS written, evaluate EVERY piece against these 10 checks:

            1. SENTENCE FLOW (MOST CRITICAL): Do sentences flow with connectors like "and", "but", "so", "which means", "because"? Or are they short choppy staccato? Read it aloud. Does it sound like a person explaining something to a friend, or like ad copy? FAIL example: "This matters. You should care. Here's why." PASS example: "This matters, and you should care, because here's what happens when you don't."

            2. CAMERA TEST: Can you film the key moments? "They feel overwhelmed" FAILS. "They're answering the same questions they answered last month" PASSES. At least 60% of descriptive sentences should paint a picture, not deliver abstract information.

            3. CONVERSATIONAL POINTING AND SPECIFICITY: Are sentences specific and concrete, or vaguely gesturing? Every claim must point the reader at something they can see, verify, or remember. FAIL: "Something fundamental is shifting", "Things are changing", "The landscape is evolving", "You can feel it", "A new era is dawning." PASS: "If you look at what happened with AI in the last 6 months...", "Think about how many tools launched just this year...", "Compare what you could do with AI last January versus today...". The test: can the reader point to the specific thing being described? If not, the sentence is too vague. Replace with conversational pointing that directs their attention to something concrete.

            4. 10-YEAR-OLD TEST: Would a kid understand the vocabulary? No consultant-speak: "leverage", "optimize", "implement", "utilize", "facilitate", "synergy". Use simple words: "make things work", "get more sales", "set it up step by step".

            5. QUESTION CHAIN: Pick any 3 consecutive sentences. Read sentence 1, pause, ask what you're wondering. Does sentence 2 answer THAT question? If it answers a different question, that's a break in the chain.

            6. PHASE DEVELOPMENT: If the content has GROUND/TENSION/PIVOT/PROOF/LAND phases, are they developed with 2+ sentences each? Or rushed with 1 sentence then jumping to the next? Phases are expandable containers, not checkboxes to tick.

            7. STAKES ESCALATION: In sections describing problems or costs, do stakes climb? Surface (what changes now) then timeline (what this costs over months/years) then identity (who you become). NOT the same level of "this is bad" repeated three ways.

            8. CAUSE-EFFECT CHAIN: Pick any 3 consecutive sentences. Can you insert "because" or "therefore" between them? If the sentences could be rearranged in any order without losing meaning, the cause-effect chain is broken.

            9. AI TELLS (FINAL SWEEP): Any em-dashes (— or –), "Let that sink in", "That's when I realized...", "It's not about X, it's about Y", theatrical announcements, or phrases from the INSTANT FAIL list?

            10. COMPLETENESS: After key concepts, is there a SO WHAT (connecting to revenue, time, or freedom)? After describing external events, is there an INTERNAL REACTION (what happens inside the person)? Are key insights given a NAME or FRAME the reader can remember?

            If ALL 10 checks pass: {"ok": true}

            If ANY check fails: {"ok": false, "reason": "WRITING-CORE quality gate failed:\n\n[For each failed check, number it, quote the specific text that fails, and explain what needs to change]\n\nRevise the content to fix these issues before finishing."}
---

# Write Skill

**Writing algorithm for content that moves people.**

All writing starts with WRITING-CORE.md. Load it before writing anything.

---

## Core Document (ALWAYS Load)

Before writing ANY content, load:

```bash
read .claude/skills/write/WRITING-CORE.md
```

**WRITING-CORE.md** contains:
- **9 Writing Principles** (reader-first, question chain, logic consistency, concept sequencing)
- **Sentence-Level Intentionality** (every sentence has a JOB)
- **5-Phase Structure** (Ground/Tension/Pivot/Proof/Land)
- **Question Chain Method** (each sentence answers the previous sentence's question)
- **Forward Pull** (Cause-Effect + Stakes working together)
- **ABT Structure** (And/But/Therefore narrative backbone)
- **Voice Rules** (sentence flow, 10-year-old test, camera test, conversational pointing)
- **AI Detection Prevention** (instant fail phrases, tone checks)
- **Verification System** (10 sentence tests, flow checks)

---

## Quality Gates

**Every piece of content must pass these Voice Checklists:**

1. **10-Year-Old Test (FIRST)**
   - Would a 10-year-old understand it?
   - No consultant-speak: "leveraged", "optimize", "implement"
   - If it sounds like a business book, rewrite like a conversation

2. **Camera Test**
   - Could a camera film this moment?
   - "They feel overwhelmed" FAILS
   - "They're answering the same questions they answered last month" PASSES

3. **Sentence Flow**
   - Not short punchy staccato (sounds like ads)
   - Not comma-chain run-ons (sounds robotic)
   - Natural rhythm: long sentences that develop, short ones that land

4. **No AI Tells**
   - Zero em-dashes
   - Zero theatrical announcements
   - Zero vague gestures ("something is shifting")

---

## Platform Specifications

| Platform | Format | Chars | Notes |
|----------|--------|-------|-------|
| Twitter/X | Thread | 300-350/post | Hook crucial |
| Threads | Thread | 300-350/post | Cross-post from X |
| Instagram | Carousel | 500-750/slide | Visual-first, 4:5 ratio |
| LinkedIn | Carousel | 500-750/slide | Professional, insights |

---

## Companion Skills

| Skill | Use With Write For |
|-------|-------------------|
| `copywriter` | Campaign blueprints, offer documents, email sequences |

---

## Workflows

Workflows for specific content types (emails, threads, carousels, tweets, quote posts, newsletters) are coming soon.

---

**Built by** Rashid Khamis | Chief Leverage Officer
