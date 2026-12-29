# Rule Format

## Rule terminology

- **MUST / MUST NOT:** Mandatory; noncompliance constitutes a rule violation.
- **SHOULD / SHOULD NOT:** Expected behavior; deviations require a concrete, context-specific justification.
- **MAY:** Permitted behavior; neither required nor preferred unless otherwise stated.

## Rule structure

Each rule has a heading with a stable identifier, a directive and a tier, then a rationale and a Bad and Good example:

```text
### PREFIX-NUMBER **Directive.** [MUST]
Rationale.

Exception: a case specific to this rule. (optional)

**Check:** an experiment or a pattern to look for, never the rule as a question. (optional)

Bad / Good example
```

Prefer two sentences: the directive, in bold in the heading, short enough to serve as the rule's name; and below it, the rationale or decision criterion. Put scope, lists and special cases after the rationale, and only when necessary for precision. `Exception:` and **Check:** lines do not count toward the two. [Exceptions](exceptions.md) apply to every rule, so an `Exception:` line never repeats them; it only states a case unique to that rule, in plain words.

## DEBT markers

When an [exception](exceptions.md) leaves a rule unmet in code you write or touch, leave one single-line comment at that code:

```text
// DEBT: <rule ID>: <the rule's name, verbatim> Not implemented because: <reason>.
```

For example:

```text
// DEBT: RE-2: Fail fast when a dependency stays down. Not implemented because: no components available.
```

The ID is the key for agents and tooling. The rest is for the human reader: what is missing, and why it was not done. Copy the name exactly, so identical debt always produces an identical marker. Mark only work that remains to be done, for one of the reasons below: a SHOULD you deviated from because the alternative is better is reported in the summary, not marked, and a violation with no justification is fixed. Because the name is copied, it must make sense without the text below it.

The reason is one of these, verbatim, and hints at how hard the fix is likely to be:

- **no components available.** Used when the project lacks the infrastructure. The fix needs work outside this change, so expect a large effort.
- **blocked by an external constraint.** Something outside the project's control, such as a framework API, prevents the fix, so expect to wait for it to change or to replace it.
- **out of scope for this change.** An existing violation in code you touched, left alone to keep the diff small, including a minimal addition that follows it. The fix is usually small.

## Rule identifiers

An identifier is a layer prefix and a number, such as `RE-1`. Numbers are permanent: a new rule takes the next unused number in its layer, wherever it sits in the file, and a removed rule's number is never reused.

| Prefix | Layer |
|---|---|
| `MA` | Maintainability |
| `SE` | Security |
| `DA` | Data Integrity |
| `OB` | Observability |
| `RE` | Reliability |
| `OP` | Operability |
| `PR` | Privacy & Compliance |