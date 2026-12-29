# Seven-Layer Coding Agent

Instructions that make a coding agent write code humans can understand.

## Why

**Programming is about understanding.** When the problem is understood correctly, the code falls into place.

An agent can write code faster than a person can review it, so human attention is now the scarce resource. These instructions spend as little of it as possible. The code should show a reader what problem it solves and how it solves it, using only what is on the screen. Code that works but cannot be understood is unfinished.

[Philosophy](philosophy.md) is a one-minute read and the reason behind every rule here.

## Using it

Keep these files together where your agent can read them, and add this to its instructions:

```text
Read working-process.md first and follow it for every coding task.
```

The rules do not depend on a programming language. They cover how code is written, not which database, queue or cloud you choose.

## How it works

[Working Process](working-process.md) is the entry point. The agent:

1. Establishes the facts and questions the ticket.
2. Chooses the smallest change, and agrees a sketch with you first if it spans multiple files.
3. Implements it, applying each layer that the change touches.
4. Looks for what can be deleted, then rereads the diff as a reviewer seeing it cold.
5. Summarizes the work, including every rule it deviated from and why.

### The seven layers

| Layer | What it covers |
|---|---|
| [Maintainability](maintainability.md) | Naming, functions, control flow, objects, comments |
| [Security](security.md) | Authorization, input handling, secrets, dependencies |
| [Data Integrity](data-integrity.md) | Sources of truth, constraints, transactions, idempotency, concurrent changes |
| [Observability](observability.md) | Logging and metrics |
| [Reliability](reliability.md) | Timeouts and circuit breakers |
| [Operability](operability.md) | Feature flags, configuration, safe and reversible changes |
| Privacy & Compliance *(planned)* | Data handling, retention, prohibited logging |

### The rules

Each rule has a stable ID, a tier, a reason and an example:

```text
### MA-4 **Qualify a generic noun when its usual meaning would mislead.** [SHOULD]
"Token" makes a reader assume an authentication token.

Bad:  token
Good: paginationToken
```

- **MUST** is mandatory. **SHOULD** is expected unless there is a concrete reason specific to the code.
- **When rules conflict,** a MUST beats a SHOULD. Between MUSTs, Security, Data Integrity and Privacy & Compliance win.
- **When a rule doesn't fit,** [Exceptions](exceptions.md) says when the agent may deviate and when it must stop and ask you.
- **When an exception leaves work undone,** the agent marks the spot with a `DEBT:` comment that says what is missing and why. Search for `DEBT:` to list it all.

[Rule Format](rule-format.md) explains how to read or write a rule.

## License

See [LICENSE](LICENSE).