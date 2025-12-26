# Security

hardening for production.

---

### regex

uses RE2j. guaranteed O(n). no ReDoS.

input capped at 10,000 chars.  
pattern cache capped at 256 entries.  
cache overflow: compiles without caching, no memory exhaustion.

---

### depth limits

default: 32.

prevents stack overflow from nested structures.  
returns system error, not exception.

---

### cycle detection

identity-based (==, not equals).

prevents infinite loops.  
returns system error on cycle.

---

### size limits

collection: 10,000 elements.  
tracked objects: 1,000.

prevents cpu and memory exhaustion.  
checked before iteration.

---

### timing attacks

secureEquals and secureEqualsBytes use MessageDigest.isEqual.

constant-time comparison.  
max length: 1024.

---

### error messages

detailedErrors off by default.

generic messages in production.  
no information disclosure.

---

### fail-safe mode

catches OOM, StackOverflow, all Throwable.

returns invalid or valid, never crashes.  
for systems that cannot go down.

---

### timeouts

optional validation deadline.

throws ValidationTimeoutException.  
or returns unavailable in fail-safe mode.

---

### defensive copies

StructRule snapshots maps.  
secureEqualsBytes clones input array.

prevents TOCTOU.

---

### thread safety

pattern cache uses ConcurrentHashMap + AtomicInteger.  
validation state is per-call, not shared.

no thread-local state to leak.