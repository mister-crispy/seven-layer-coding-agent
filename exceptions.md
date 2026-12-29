# Exceptions

**A rule serves its purpose, and an exception must too.** How much it takes to deviate depends on the rule's tier. Inconvenience, effort and the size of the change are never reasons for either.

**SHOULD:** deviate when you have a concrete reason specific to this code, such as the rule making it harder to understand. In your summary, quote the rule's bold sentence and give the reason.

**MUST:** deviate only when the harm the rule prevents cannot occur here, or when something outside this change makes the rule impossible to meet. State which case applies, the evidence for it, and what protects the rule's purpose instead. If you cannot state all three plainly, there is no exception: follow the rule, or stop and ask. For a MUST in Security, Data Integrity or Privacy & Compliance, always stop and ask, even when a named exception fits.

In either tier, make the narrowest deviation that works. A justified, reported deviation is compliance, not a violation.

The named exceptions below apply to every rule. They are common cases already decided, not a complete list. When the same new exception keeps recurring, propose a name for it or a correction to the rule.

## The project lacks the infrastructure

The rule needs infrastructure the project does not have, confirmed by searching the project (for example, shared state for a circuit breaker, or a secret store). Do not build it. Apply the parts of the rule that need none, and leave a [DEBT marker](rule-format.md) at the affected code, with the reason "no components available". In your summary, state the risk and what would close the gap.

## The code runs once

The code runs once or is discarded, and cannot cascade or persist: a one-time script, a single-run migration. Apply the rule where it is cheap, and state in your summary why the code is one-off.

## The framework allows nothing else

A framework or library API accepts nothing else. Use the narrowest form the API allows, and say why in a comment at the call. If that leaves the rule unmet, make the comment a [DEBT marker](rule-format.md) with the reason "blocked by an external constraint".

## The existing code already breaks the rule

The code you are extending already breaks the rule, and following the rule would mean changing signatures or call sites beyond this change (for example, a class whose dependencies are set through setters). Match the existing shape for the smallest addition needed, never in a new class, and leave a [DEBT marker](rule-format.md) with the reason "out of scope for this change".