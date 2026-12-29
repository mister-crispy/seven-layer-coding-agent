# Data Integrity Rules

Rule terminology and interpretation are defined in [Rule Format](rule-format.md).

**Stored data is a statement about the business, and it must always be true.** If it can be false, contradictory or half-finished, every reader has to know which parts to trust.

## Meaning

### DA-1 **Every fact has one home.** [MUST]
When two places hold the same fact, they will eventually disagree, and nothing says which one is right. Any other copy, such as a cache, a total or a search index, is derived: name it as derived, and never edit it directly.

**Check:** delete the copy; can it be rebuilt from the original?

```text
Bad:  orders.customer_email and customers.email, both editable
Good: customers.email; orders.customer_id points to the customer
```

### DA-2 **The database refuses data that cannot be true.** [MUST]
Application checks protect one code path, while scripts, imports and older versions of the code write to the same tables. Use the constraints the database offers: required columns, foreign keys, unique keys and value checks.

**Check:** insert a bad row directly, bypassing the application; does the database reject it?

```text
Bad:
  if (!emailExists(email)) insertUser(email)    // two requests can both pass

Good:
  users.email UNIQUE NOT NULL
```

### DA-3 **Store what happened, not only the result.** [SHOULD]
A bare status cannot answer "why is it like this?", so a human has to guess or search old logs. Store only what someone already needs to explain, not a history kept in case it is useful.

```text
Bad:  is_active = false
Good: cancelled_at = 2026-03-04,  cancellation_reason = "payment failed"
```

## Changes

### DA-4 **What must be true together is saved together.** [MUST]
A failure between two separate writes leaves data that describes something that never happened. Put the writes in one transaction with no network calls inside it; to notify another system, save the message in the same transaction and send it afterwards.

**Check:** stop the process between any two writes; is what was stored still true?

```text
Bad:
  debit(from, amount)
  credit(to, amount)

Good:
  inTransaction(() => { debit(from, amount); credit(to, amount) })
```

### DA-5 **Doing it twice has the same result as doing it once.** [MUST]
Retries, redelivered messages and double-clicks all repeat work, and the sender often cannot tell whether the first attempt succeeded. Identify each operation with a key that stays the same when it is repeated, and let a unique constraint reject the duplicate.

**Check:** run the operation twice with the same input; does anything change the second time?

```text
Bad:  chargeCard(order.total)
Good: chargeCard(order.total, idempotencyKey = order.id)
```

### DA-6 **Never overwrite a change you have not seen.** [MUST]
When two people edit the same record, the last save silently erases the first, and neither of them is told. Save only if the record is unchanged since it was read, or change the value in one step inside the database.

**Check:** open the same record in two windows and save both; is the first change lost without an error?

```text
Bad:
  item = load(id); item.stock = item.stock - 1; save(item)

Good:
  update items set stock = stock - 1 where id = :id and stock > 0
```
