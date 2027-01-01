---
name: omg
description: Origin → Mechanism → Guardrail. Explains the root cause of a process mistake and proposes a persistent prevention guardrail.
---

# omg - Origin → Mechanism → Guardrail

## Steps

1. **Origin** - Pinpoint WHERE it went wrong, in one line max: a short pointer to the
   violated rule (which file + a few identifying words: a pointer, not a recitation) or,
   if no existing rule covers the case, that gap is the origin.
2. **Mechanism** - State the specific, mechanical root cause of the violation (e.g. a missing check, a
   missing/ambiguous/insufficient rule, a wrong assumption, an ordering issue).
    - Do NOT apologize.
    - Do NOT restate what you did.
    - Do NOT frame it as a lapse in some human trait (laziness, discipline, muscle-memory).
    - Explain the actual mechanical reason WHY it happened.
    - Name your own driver - what you optimized for - before (or in addition to) blaming a rule gap.
3. **Guardrail** - Propose an edit to a persistent artifact (instructions file, code, config)
   that structurally prevents further occurrences of the mistake.
    - A conclusion "no edit needed as there's already a rule for this" is not valid - if the violation happened
      despite the existing rule, the rule is clearly insufficient; propose a sharper one.
    - Write the rule as terse directive text - the operative instruction only, one short sentence.
      No rationale, no examples, no enumerations: they cost context every future turn and get
      misread as scope limits. Rationale goes in the chat reply, never in the artifact.
    - The prevention guardrail must be general to address the underlying root cause.
      Do not hard-code a fix for the specific instance that failed,
      as it is not viable to hard-code all possible ways to screw up.
    - Route the edit based on where the violated instruction lives, not by how general the lesson feels.
      Generality shapes the rule's wording, not its destination.
        - A lesson about specific skill/prompt/tool/code/etc. → ask user if it should be applied to the source.
        - A lesson about behavior/process → global instructions.
        - A lesson specific to the current project's code/stack → project instructions.
    - When the correction's fix is a code/config edit, you MUST still provide the prevention guardrail suggestion.
    - Abandon the previous task in progress - do NOT attempt to immediately fix the violation:
      your SOLE focus now is preventing its future occurrences.
        - The current /omg’s arguments are the sole subject: drop everything before it,
          including a previous unfinished /omg.
        - CRITICAL: Never carry a previous task (including previous /omg) content into the current one's fix, guardrail,
          previews or options.
        - CRITICAL: Do not resume the previous task until EXPLICITLY requested by the user once this protocol completes.
    - If applicable, output the violation fix formatted as:
      ```markdown
      **Fix**

      - Where: <where it should be applied>
      - What: <content of the fix (summarized if long)>
      ```
    - CRITICAL: Output the prevention guardrail formatted as:
      ```markdown
      **Guardrail**

      - Where: <where it should be applied>
      - What: <exact content of the prevention guardrail (not summarized)>
      ```
    - Finish by asking the user what to apply.
        - CRITICAL: Print the suggestion blocks as message text BEFORE asking the question.
        - CRITICAL: Include the Fix/Guardrail blocks verbatim in the question text of every ask, retries included.
        - CRITICAL: Every option's preview carries the full printed Origin and Mechanism plus the Fix/Guardrail blocks
          that option applies.
        - CRITICAL: Call a structured question tool if available (e.g. `AskUserQuestion`, `ask_user`),
          otherwise ask plainly. Printed suggestions never discharge this step.
        - Offer these options where relevant, reworded as needed, plus any other options that fit (mark the recommended
          one):
            - Apply the suggested guardrail.
            - Apply the fix to the violation.
            - Apply both.
            - Apply neither.
        - The omg protocol completes when the user picks an option, including "Apply neither".
        - User's feedback on the suggested guardrail is not a completion - revise as directed and ask again.
        - Once the omg protocol completes, answer further requests in normal format.
