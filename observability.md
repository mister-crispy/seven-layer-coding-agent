# Observability Rules

Rule terminology and interpretation are defined in [Rule Format](rule-format.md).

## Logging

### OB-1 **Log an event once, in the layer that knows what it means.** [SHOULD]
A reason that is not logged where it is known is lost once the caller receives a generic result, and an error logged at every layer looks like several failures. Services log business outcomes, the edge (controllers, middleware, job runners) logs requests and unhandled errors, and repositories and pure logic return or throw instead of logging.

```text
Bad:
  // repository
  catch (DbError e) { log(e); throw e }    // the edge logs it again

  // controller
  if (user == null) log("login failed")    // the reason is already lost

Good:
  // service
  if (!isPasswordCorrect) { log("login failed: wrong password", user.id); return null }
```

## Metrics

### OB-2 **Name the measurement; never a dimension or an ID.** [MUST]
A metric is one question asked over time: a dimension is a way to slice the answer and belongs in a label, while an ID identifies a single event and belongs in a log or trace.

**Check:** does the name still make sense when summed or compared across every label value?

```text
Bad:  checkout_failures_visa,  export_duration_job_8841
Good: checkout_failures{card_network="visa"},  export_duration_seconds
```
