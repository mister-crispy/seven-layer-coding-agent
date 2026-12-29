# Maintainability Rules

Rule terminology and interpretation are defined in [Rule Format](rule-format.md).

**Code should tell a story.** Each function reads top to bottom as a short sequence of clearly named steps at one level of abstraction, so a reader can retell it in plain sentences without opening anything it calls. If a reader needs the ticket, the git history or a walkthrough to follow the code, it is not done.

Apply these rules to code you write or touch. Do not refactor untouched code to satisfy them.

## Naming

### MA-1 **A name makes sense with no outside context.** [MUST]
Prefer plain domain words over jargon, because the reviewer has nothing to decode it with. A name answers "what is this?" or "what does it do?" without ticket vocabulary or codebase folklore.

**Check:** could a reader ask "eligible for what?" or "tracking what?" about this name?

```text
Bad:  isReady,  jobId
Good: isReadyToPublish,  exportJobId
```

### MA-2 **A name's grammar matches its type.** [MUST]
A name like `sorted` reads as a boolean, and `sort` names the action rather than the result. A boolean reads as a predicate, and anything else is a noun naming the value it holds.

**Check:** does the name read correctly after "is", "has" or "the"?

```text
Bad:  expired,  sorted = sort(tracks)
Good: hasExpired,  sortedTracks = sort(tracks)
```

### MA-3 **A limit's name says what happens when it is reached, not just its unit.** [SHOULD]
A reader should be able to say what the code does at that value.

```text
Bad:  LOGIN_IDLE_SECONDS
Good: SECONDS_IDLE_BEFORE_LOGIN_IS_EXPIRED
```

### MA-4 **Qualify a generic noun when its usual meaning would mislead.** [SHOULD]
"Token" makes a reader assume an authentication token.

```text
Bad:  token
Good: paginationToken
```

### MA-5 **Put the difference between look-alike names in the names themselves.** [SHOULD]
Word order carries meaning: "seconds idle before" is not "seconds before idle".

```text
Bad:  LOGIN_IDLE_SECONDS,  LOGIN_MAX_SECONDS
Good: SECONDS_IDLE_BEFORE_LOGIN_IS_EXPIRED,
      SECONDS_BEFORE_LOGIN_IS_EXPIRED_EVEN_WHILE_ACTIVE
```

### MA-6 **A function that returns a reason is named for the reason.** [SHOULD]
A name like `whyLoginExpired` reads as if the login had already expired. This includes a function that returns an empty string when there is no reason.

```text
Bad:  whyLoginExpired()
Good: reasonLoginShouldExpire()
```

## Functions

### MA-7 **Always opt for pure functions.** [SHOULD]
Members are globals on a smaller scale: a member that one method sets and another reads hides what a method depends on from its signature, and only works after the right other method has run. A method takes what it needs as parameters and returns what it produced. There is almost never a reason for a method to store data in a class member; a member is a reference to a dependency, or data the constructor received, and nothing else. No member is reassigned after construction.

**Check:** can you list everything a method depends on from its signature and its constructor-injected members alone?

```text
Bad:
  load(path)      { this.text = readFile(path) }
  wordCount()     { return countWords(this.text) }

Good:
  wordCount(text) { return countWords(text) }
```

### MA-8 **A method or class must earn its existence.** [SHOULD]
Inline anything that only shortens another method, relays a call, or holds one caller's boilerplate. A method or class earns its place by hiding real complexity, guarding an invariant, or serving multiple callers.

**Check:** does the name say more than the body?

```text
Bad:
  getTitle(doc) { return doc.title }

Good:
  doc.title
```

### MA-9 **Callers ask for the outcome and never pick the mechanism.** [MUST]
Pass a callee what only the caller knows, such as its data and context, and let the callee decide the strategy from what it already has. Do not add twin methods, overloads or flag parameters whose only job is to choose how the work is done (which key, retry policy, rollout stage, "Legacy"/"V2"/"UsingX" names).

**Check:** if the internals changed or were migrated, would call sites have to change?

```text
Bad:
  saveWithRetry(doc),  saveV2(doc)

Good:
  save(doc)    // the callee decides retries and format
```

### MA-10 **A query must not change state.** [MUST]
Put every state change behind a separate, verb-named command, and when a sequence must not be misused piecemeal, wrap it in one orchestrating method whose body is the named steps at one level of abstraction. A method named `Should…`, `Is…`, `Try…` or `Get…` is a query.

**Check:** does calling the method twice leave the object in a different state than calling it once?

```text
Bad:
  isFull() { this.evictOldest(); return this.size >= this.limit }

Good:
  isFull() { return this.size >= this.limit }
  evictOldest() { ... }
```

### MA-11 **A parameter must be used by the function's own work.** [SHOULD]
A relayed argument leaks a dependency through every signature in between: hoist the logging or call up to the caller that already has the data, so the worker does its one job and returns what happened. Carrying a parameter along to a logger, an auditor or another callee does not count.

**Check:** delete the log line or relay call; does the parameter become unused?

```text
Bad:
  compress(file, requestedBy) { log(requestedBy, file); return zip(file) }

Good:
  compress(file) { return zip(file) }    // the caller logs who and why
```

## Control flow

### MA-12 **Conditionals test the positive case.** [SHOULD]
A reader should never have to negate a condition to learn when a branch runs. When the cases you would skip share no honest positive name, test the case you act on and put the work inside the `if`.

**Check:** does the condition contain a negation of a negative name?

```text
Bad:  if (!isOtherSite) return
Good: if (isSameSite) return
```

### MA-13 **A check lives where it cannot be forgotten.** [SHOULD]
Keep a guard inside the function when forgetting it at a call site would be dangerous, so the function stays safe for any input; hoist it out only when the structure makes violation impossible.

**Check:** would a new caller that forgets the guard cause harm?

```text
Bad:
  // callers must check isInsideRoot(path) first
  deleteFile(path) { ... }

Good:
  deleteFile(path) { if (!isInsideRoot(path)) throw ...; ... }
```

### MA-14 **Decide once, before the work starts.** [SHOULD]
A choice tested again inside the work makes every reader hold several programs in mind at once. Make any choice known in advance (environment, flag, mode) at the nearest existing entry point, by selecting an implementation.

Exception: a choice tested in only one place may stay a plain `if`.

```text
Bad:
  save(order)    { if (isDemo) ... else ... }
  refund(order)  { if (isDemo) ... else ... }

Good:
  orders = isDemo ? new DemoOrders() : new LiveOrders(db)
  checkout = new Checkout(orders)    // never asks again
```

## Error handling

### MA-15 **Catch by what you will do with the failure, not by what went wrong.** [SHOULD]
A caller catches one type per way it handles errors (such as `UserSafeError` meaning "show this message"), and the code that throws chooses the type; anything the caller cannot handle meaningfully propagates.

**Check:** does the catch list failures from deeper layers?

```text
Bad:
  catch (FileNotFound | PermissionDenied | DiskFull) { show(...) }

Good:
  catch (UserSafeError e) { show(e.message) }
```

## Objects

### MA-16 **Invalid states must be impossible to reach.** [MUST]
When every object is valid from construction, no method has to check whether a field was set or is sane. This is the cardinal rule of our OOP design: a constructor takes all of an object's data, child objects included, and refuses input that would make a broken object (unknown status, unparseable date, missing key). If a method could be called before the data it needs exists, restructure so that sequence can't happen, rather than adding a null check.

**Check:** after the constructor returns, is any further call needed before the object is usable, and does any method test whether a field was set?

```text
Bad:
  doc = new Document(); doc.title = t
  publish() { if (this.title == null) throw ... }

Good:
  doc = new Document(title, chapters)   // constructor rejects an empty title
```

### MA-17 **Expose behavior, not data.** [SHOULD]
Public mutable state lets callers rely on and change internals, which blocks later restructuring. Public properties are read-only, and everything else sits behind methods.

**Check:** can a caller change the object's state without calling one of its methods?

```text
Bad:  playlist.tracks.push(track)
Good: playlist.withTrack(track)
```

### MA-18 **Every method states its visibility and return type.** [MUST]
Where the language cannot express a type, document it in a docblock instead. Be explicit every time, wherever the language supports it.

```text
Bad:  count() { ... }
Good: public count(): int { ... }
```

## Temporal coupling

### MA-19 **No step may be one a caller must remember.** [MUST]
If explaining how to use the code takes "you must call X", "remember to Y" or "do Z before W", make the step happen automatically, in the constructor or inside the method that needs it.

**Check:** describe how to use the code out loud; every "must", "remember", "first", "before" or "after" is a defect to design out.

```text
Bad:
  // call open() before read()
  reader.open(); reader.read()

Good:
  reader.read()    // opens lazily
```

### MA-20 **Order is enforced by the code, not by the reader.** [MUST]
When steps must happen in sequence, each step returns what the next one needs and the next takes it as a parameter, so it cannot be called early.

**Check:** if the steps are called in the wrong order, does the code still run?

```text
Bad:
  parse(); validate(); render()    // each reads shared members

Good:
  render(validate(parse(text)))
```

### MA-21 **Every call in a fluent chain leaves the object complete.** [MUST]
A closing step is one more thing the writer must remember. The chain can end anywhere, and there is no terminal build() or finish() step.

**Check:** if the chain stopped after any call, would the result still be valid to read?

```text
Bad:
  request = Request(url).header(a).param(b).build()

Good:
  request = Request(url).header(a).param(b)   // read request.payload() when needed
```

### MA-22 **No `init()`, `setup()` or `load()` before use.** [MUST]
An object that needs a second call before it works is half-built: do the work in the constructor, or lazily inside the method that needs it.

```text
Bad:
  r = new Reader(); r.init(path); r.read()

Good:
  r = new Reader(path); r.read()
```

### MA-23 **Paired calls are one call.** [MUST]
A second half that is called separately can be forgotten, or skipped by an exception. Open/close, lock/unlock and begin/commit go into one method that takes the work as a callback and always runs the second half.

**Check:** can an exception between the two calls skip the second?

```text
Bad:
  file.open(); use(file); file.close()

Good:
  withOpenFile(path, file => use(file))
```

## Comments

### MA-24 **Code first, comments last.** [SHOULD]
A comment earns its place only by stating a constraint the code cannot express, such as an external contract, a protocol rule or a deliberate bet, and never cites a ticket number or narrates the next line. A comment is about the behavior or the domain, never about how the code was written or which alternative was rejected. Restructure or rename before reaching for a comment.

Exception: DEBT markers, as defined in [Rule Format](rule-format.md).

**Check:** would a rename or restructure remove the need for this comment, and does it help someone who only wants to know what this code does and what to expect from it?

```text
Bad:  // increment the counter
Good: // The export format requires UTF-16 here.
```

### MA-25 **Comments are at most two sentences, and they tell why, never what.** [MUST]
Value conciseness above all in comments.

Exception: DEBT markers, as defined in [Rule Format](rule-format.md).