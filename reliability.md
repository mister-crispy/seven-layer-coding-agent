# Reliability Rules

Rule terminology and interpretation are defined in [Rule Format](rule-format.md).

Reliability faults live in how components connect, not in any single line, so a diff review does not show them. The infrastructure is decided, but every connection the code makes to it is in scope: for each new outbound call, queue operation, write, scheduled job or setting, ask what happens when it is slow, down, duplicated, out of order, far larger, far more frequent or interrupted halfway. The rules below give the required answers.

## Dependencies

### RE-1 **Every call that leaves the process sets an explicit timeout.** [MUST]
A hung call holds its thread or connection until the pool is exhausted, which takes down callers that never touched the failing dependency. This covers network requests, database queries, subprocesses and queue operations; never rely on a library default.

```text
Bad:
  response = http.get(url)

Good:
  response = http.get(url, timeout = 2s)
```

### RE-2 **Fail fast when a dependency stays down.** [SHOULD]
A timeout bounds each call, but a dead dependency still costs every request a full timeout; failing fast stops paying that cost. After repeated failures, stop calling a dependency that can fail for sustained periods, using the project's existing circuit breaker or equivalent.

**Check:** if the dependency hung for ten minutes, what would the thousandth request do?

```text
Bad:
  every request waits out the 2s timeout

Good:
  breaker.call(() => http.get(url, timeout = 2s))   // fails fast while open
```