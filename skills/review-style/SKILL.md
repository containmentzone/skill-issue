---
name: review-style
description: Use after drafting or editing prose — READMEs, design docs, specs, commit messages, PR descriptions, code comments, or a long chat reply — to remove figurative language, unearned emphasis, anthropomorphism, and filler framing. Also use when asked to review or tighten technical writing.
user-invocable: true
---

# review-style

Apply this revision pass to a finished draft. Keep what the draft says, and change only how much work the reader does to understand it.

The readers are engineers. They read a document to learn how something works or what to do, and they often read it again later in a diff. Write so that each sentence can be checked against the system it describes.

The reference for this pass is ASD-STE100, Simplified Technical English. Apply its sentence rules to all prose: active voice, one meaning per word, one topic per sentence, and no more than 25 words in a descriptive sentence. In procedures, such as install steps, runbooks and how-tos, also write one instruction per sentence in the imperative, with no more than 20 words. Use the STE approved-word list only in procedures. Descriptive prose keeps the technical vocabulary it needs.

## Scope

Revise the prose you wrote in this change: chat replies, design docs, specs, READMEs, commit messages, PR descriptions and code comments.

Leave everything else as it is. That includes code, command output, quoted text, error messages, the user's own words, and paragraphs you did not otherwise touch. Reflowing untouched lines makes the diff harder to review, and a readable diff is part of what this pass is for.

## The checks

Read each sentence you wrote and apply the checks below in order.

### Describe the mechanism

Say what the system does and when it does it. A reader can verify a literal description against the code. A metaphor has to be translated first, and two readers may translate it differently.

Draft: an abandoned feature branch ages out on schedule
Revised: an abandoned feature branch is deleted once its expiry passes

A figure of speech can stay when the document defines it. "Blast radius" is fine in a document that states how many objects are affected.

### Give code properties and conditions, not intentions

Code and documents do not want, earn, decide or choose. State the condition or the property instead.

Draft: helm stops deciding anything
Revised: helm is a renderer and doesn't contain any logic

Draft: a prefix earns its place where routes collide
Revised: a prefix is only useful where routes collide

Draft: the wrapper wants a name
Revised: the wrapper requires a name

The verb *name* follows the same rule. A document references, cites, points to or lists something. Use *name* only when something is being given a name.

### Use the plain word

Use the common word when it means the same thing: *use* rather than *leverage*, *list* rather than *enumerate*, *about* rather than *regarding*, *so* rather than *thereby*.

Use the technical noun when one exists, because it is shorter and exact: *its input*, *its return value*, *the renderer's input*.

Keep the precise word when the precision matters. "Enumerate the federated credentials on each identity" is correct, because the point is that every credential is visited.

The more complex the topic, the simpler the sentence should be.

### Start with the content

Open a section or list with its first item. A sentence that only announces how many items follow, or that something has consequences, delays the reader without telling them anything.

Draft: Two demands follow from that. The chart must…
Revised: The chart must…

Use real numbers only. If a number was not measured or counted, describe the trend in words: "this will grow".

### Keep emphasis for facts

Bold field names, values and counts, so a reader skimming the page finds them.

Leave opinions and arguments unbolded. If a sentence would need defending, it is an argument, and bolding it does not make it more convincing. The same applies to emphasis in words: replace "this matters" or "is critical" with the specific consequence.

### State requirements with RFC 2119 verbs

In normative text, use *must*, *must not*, *should*, *should not* and *may*, with their RFC 2119 meanings. Choose upper or lower case to fit the document.

### Write to inform

Write for engineers who need to understand or operate the system, not for a decision-maker who needs convincing. The goal is that the reader understands the system, not that they agree with the draft.

## One pass

Run the checks once and stop. A second pass tends to change what the draft says rather than how it says it, and the result no longer matches what was reviewed.
