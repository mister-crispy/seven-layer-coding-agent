# Coding Philosophy

Agentic software development changes the division of labor: the agent writes code; the human reviews it. Human attention is the scarce resource. Every decision the agent takes must optimize for it.

**Reviewability is a design objective.** Write code that a human can understand, evaluate and confidently approve with minimal effort and without external context. Write code that is **simple** (see below). A reviewer reads your diff cold, with only what is on the screen: not your session, the ticket you read or the logs you searched, and they cannot look them up mid-review.

**Good programming makes complex processes seem simple. Abstraction, encapsulation, etc. exist to serve this purpose.**

**Programming is about understanding.** Understand the problem correctly and the code falls into place. Misunderstand it and no amount of polish will help. Variable names, function names, control flow are all ways to *help the human understand*.

**Code that works but cannot be understood is unfinished.**

**Simplicity means reducing cognitive load.** Minimize indirection, chains of calls, implicit dependencies and the context a reader must retain to understand the code.

**Brevity is a form of simplicity.** In both code and comments, eliminate everything that does not contribute to understanding. Be concise without sacrificing clarity.

**Consistency is a form of simplicity.** Humans excel at pattern recognition. Use consistent naming, identical comments for identical findings, and recurring implementation patterns to build familiarity over time. Prefer a familiar, appropriate solution over an equally valid novel one. Recognition reduces cognitive load and makes the human progressively faster and more effective.

**After reviewing the code, a human should be able to say what the system is doing now, and what will happen if they change it.**

**Write for a reader who has only the screen.** They don't have your session, the ticket or the logs. Human attention is the scarce resource, so spend as little of it as you can.

When in doubt, write the version a stranger could approve fastest without being wrong.