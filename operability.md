# Operability Rules

Rule terminology and interpretation are defined in [Rule Format](rule-format.md).

## Flags

### OP-1 **A flag controls one behavior and is never reused.** [MUST]
A reused flag can switch on old code that is still deployed somewhere. Name the flag for the behavior it controls.

**Check:** can you say what turning the flag on does in one sentence without "and"?

```text
Bad:  newFlow,  flag7
Good: isOneClickCheckoutEnabled
```

### OP-2 **State when a release flag will be removed.** [SHOULD]
Every live flag adds another version of the system that a human must keep in mind. Put the removal condition where the flag is defined, and delete the losing implementation with the flag.

```text
Bad:  isOneClickCheckoutEnabled = flag("one-click-checkout")
Good: // Remove once every customer has one-click checkout.
      isOneClickCheckoutEnabled = flag("one-click-checkout")
```

## Configuration

### OP-3 **Add a setting only when an operator has a reason to choose differently.** [SHOULD]
A setting is a question, and one the operator cannot answer moves the author's uncertainty onto them. Name the setting for its effect.

```text
Bad:  BUFFER_MODE = 2
Good: MAX_UPLOAD_MEGABYTES_BEFORE_REJECTION = 50
```

## Change

### OP-4 **Every change works with both the old and new code.** [MUST]
Old and new code run side by side during every rolling deploy. For a schema, message or API change, add the new form, migrate to it, then remove the old one in a later deploy.

```text
Bad:  rename column email to contact_email
Good: add contact_email; write both and backfill; read the new one; later drop email
```

### OP-5 **Say how to undo the change.** [MUST]
During an incident, a human needs to know whether rolling back is safe without working it out. Put the undo steps in the summary, and any step that cannot be undone in a deploy of its own.

```text
Bad:  one deploy ships the new checkout and drops the old table
Good: ship the new checkout; drop the old table in a later deploy
```
