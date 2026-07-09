# Reflect *(placeholder name)*

A self-assessment tool that analyzes your own AI conversations for markers of cognitive bias and radicalization. Reflect surfaces evidence, assigns severity and frequency ratings, and offers recommended steps — with feedback calibrated to be taken seriously rather than dismissed.

## Why this exists

Extended conversations with AI systems can reinforce existing beliefs, gradually normalize extreme framing, or reward increasingly one-sided reasoning — often without the user noticing. Reflect gives individuals a way to audit their own conversation history for these patterns, privately and on their own terms. It is a mirror, not a monitor: the tool works only on data you provide, produces output only you see, and exists to inform your own judgment rather than replace it.

## What it measures

For each marker detected, Reflect reports four things:

- **Evidence** — direct excerpts from your conversations, so you can verify every claim yourself
- **Severity rating** — how concerning the pattern is on its own
- **Frequency** — how often the pattern recurs across conversations
- **Recommended steps** — concrete, proportionate actions, from reading suggestions to seeking outside perspectives

Evidence always comes first. The tool never asserts a pattern without showing you the exact excerpts that triggered the assessment, because a claim you can't verify is a claim you're right to dismiss.

## Feedback methodology: graduated, not manipulative

Reflect adjusts its tone over time. Early feedback is tactful and low-pressure; as severity, frequency, and confidence increase — and as the tool accumulates more history to base assessments on — the tone becomes more direct. This is deliberate, and it sits close to a line we take seriously, so here is exactly how it works and the principles that keep it on the right side of that line.

**The mechanism.** Tone escalation is a pure function of the evidence: severity of markers, frequency of recurrence, statistical confidence, and observation window. It is never driven by engagement goals, user pushback, or a desire to produce any particular conclusion. If your patterns improve, the tone de-escalates by the same function.

**Transparency of the mechanism itself.** This section exists because a tool warning you about influence patterns must not use hidden influence techniques itself. The escalation logic is documented here and in the codebase, and every report states the tier of directness it was written at and why (e.g., "This report uses direct framing because marker X has appeared in 14 of your last 20 conversations at high severity"). You always know when the tool is being blunt with you and what triggered it.

**Verifiability over persuasion.** The goal of tone calibration is not to change your mind — it's to keep you from reflexively dismissing evidence before you've looked at it. The evidence itself does the persuading, or it doesn't. Recommendations are framed as options with stated reasoning, never as directives, and the tool never withholds, sequences, or shades evidence to steer you toward a conclusion.

**User control.** You can set a fixed tone (always clinical, always direct) and disable graduated feedback entirely. Calibration is a default, not a requirement.

**No engagement incentives.** Reflect has no metric that improves when you use it more, agree with it, or follow its recommendations. Its only success condition is that you saw accurate evidence about your own patterns.

## Privacy

All analysis runs locally on conversation exports you provide. Nothing is transmitted, stored remotely, or shared. *(Adjust to match your actual architecture.)*

## Limitations

Reflect is a heuristic tool, not a diagnostic instrument. It can produce false positives (flagging devil's-advocate exercises, fiction writing, or research as concerning) and false negatives. Severity ratings reflect pattern-matching, not clinical judgment. If the tool's output resonates with concerns you already have about your thinking or wellbeing, that's a good signal to talk to people you trust — the tool is a starting point for reflection, not a verdict.