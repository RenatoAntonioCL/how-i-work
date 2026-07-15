# Prompt Template — Invariant Map (read-only)

A reusable, parameterizable prompt that produces an **invariant map** following
[`../../patterns/mapping-playbook.md`](../../patterns/mapping-playbook.md). Read-only:
it investigates and writes a map, it does not change the code it maps.

Fill the three placeholders and paste. Keep it read-only until the map is verified.

---

```
You are producing an INVARIANT MAP. This task is READ-ONLY: do not modify, refactor,
or fix any code. Your only write is the map file at the end.

INVARIANT (the rule the system must hold):
  <INVARIANT — e.g. "Every server-side data query filters by tenant id">

SCOPE (where to sweep — be exhaustive within it):
  <SCOPE — e.g. "all files under src/server/ and src/api/">

ACTIVE PROBLEM this map serves (why we are mapping now):
  <PROBLEM — e.g. "tracking a suspected cross-tenant data leak in reports">

Do this, in order:

1. READ-ONLY SWEEP. Find EVERY site in scope that must satisfy the invariant — a
   complete sweep, not just the obvious ones. Do not stop at the first few; enumerate
   exhaustively. For each candidate site, capture file:line.

2. CLASSIFY each site as one of:
     - holds     — satisfies the invariant (cite the file:line proving it)
     - violates  — does not satisfy it (cite the file:line proving the gap)
     - n-a       — in scope by location but the rule does not apply (say why)

3. COMPETING MODELS. Where a site is ambiguous — you have more than one hypothesis
   about whether it holds — state each competing model explicitly and cite the
   file:line evidence that REFUTES the ones you discard. Do not silently pick one.

4. VERDICT. State an explicit verdict: does the invariant hold across the whole scope?
   List every `violates` row — each one is a bug, not a maybe. If any site could not be
   resolved, say so and name what evidence is missing.

5. PERSIST. Write the map to docs/maps/<slug>.md with:
     - the invariant, one line
     - the scope swept
     - a table: site (file:line) | holds/violates/n-a | evidence
     - the verdict and the list of violations
     - a header line: "verified @ <current commit sha>"
   Then add/update the docs/maps/ index with a symptom → this-map entry.

Output the map content for review BEFORE writing the file if I have not already
approved writing to docs/maps/.
```

---

## Notes

- **Fast-changing scope?** Do not commit the resulting map — commit *this filled-in
  prompt* instead (see the mapping playbook) and regenerate on demand.
- The `verified @ <commit>` stamp is not optional: a map with no commit stamp cannot be
  trusted or invalidated.
- Keep it read-only. A map that quietly "fixes" what it finds is no longer a map — the
  fix belongs in its own change, gated and verified.
