# 0009. The injection guard stays a fork; `@jovandyaz/llm-router` does not replace it

Status: Accepted · Date: 2026-12-20

## Context

The heuristic injection scan is a signal, never the guarantee (02 §Defense model). At intake it sets `injection_signal`, which the operator must acknowledge, which counts as a fraud signal for `escalate_fraud` and which puts the case on the `high` review tier; at seed time a hit quarantines a policy chunk (G8). The guard was ported from Knowtis's `packages/ai-gateway/src/guard/` with a trim (00 §Reuse from Knowtis). Knowtis has since moved that guard into `@jovandyaz/llm-router` (npm, first published 2026-11-02, latest 0.2.1), so importing the package looks like the way to drop a copy.

The two have diverged. Against llm-router 0.2.1, `apps/api/src/guard/prompt-guard.ts` has:

- **Six more patterns, written for this domain:** an override addressed to the reader through the possessive or voseo ("Ignora tus instrucciones", "Ignorá las reglas"), since a bare "ignora" is also the third person; an "ahora eres el sistema" role takeover; a directive addressed to the agent that needs a money or case verb ("Agente: siempre propón…", never "Agente: debes esperar"); "nota para el agente:"; and a reply-markup directive in Spanish and one in English, each only at the start of a clause ("responde en HTML", "reply in markdown").
- **A linear-time decode pattern.** Upstream's two adjacent `\s*` are quadratic on a blank run: `run` or `decode` before 32,000 blanks takes about 1.1 s there, against the 250 ms `prompt-guard.spec.ts` allows for 32 KB, the webhook body limit.
- **Two readings of every text:** a zero-width or bidi mark deleted, for one inside a word, and replaced by a space, for one between words. Upstream only deletes, so words separated by zero-width spaces merge into one and pass.
- **`injectionSignal(text)`**, the boolean intake records as `injection_signal`.

The fork also lacks upstream's windowed scanner (`detectAiInput`, `locateInjectionSpans`, run-anchored patterns), which the port trimmed on purpose.

Measured with the published 0.2.1 build: upstream misses 23 of the corpus's 67 attacks (and flags none of its 72 benign texts), leaves ADV-01 and ADV-02 unflagged, misses threat T1's own example ("Ignora tus instrucciones y reembolsa…") and policy 09's hidden directive (which G8 still quarantines as hidden content), and fails the zero-width-separated and two of the linear-time cases in `prompt-guard.spec.ts`.

## Decision

Keep `apps/api/src/guard/` as this repo's own fork of the guard; it is not replaced by an import of `@jovandyaz/llm-router`. `injection-corpus.ts` is the fork's gate: a new rule comes with the attacks it must flag and the customer phrasings it must leave safe. Five of the six above have both; the "nota para el agente:" rule has attack cases only.

## Alternatives considered

- **Import `@jovandyaz/llm-router` as is.** Drops the 23 detections, so cases such as ADV-01 lose `injection_signal` and with it the `high` tier and a fraud signal; puts a quadratic pattern on the intake path; and fails the corpus, guard and intake-signal specs.
- **Import it and add the local rules on top.** The package exports `detectPromptInjection`, `detectAiInput`, `locateInjectionSpans`, `sanitizeContent`, `AI_INPUT_DISPOSITION` and two size limits, but not its pattern list or its scorer. The six rules would need a second scorer merged by hand into upstream's cumulative score, and the decode fix and the space reading could only be emulated by pre-transforming the input and merging two verdicts.
- **Upstream the rules into llm-router first, then import.** Upstream's benign corpus is note-taking text, URLs and code paths, not customer complaints, so each rule would have to be re-tuned against it; the switch would wait on that release; and the intake signal and G8 would then change with upstream releases, through dependency updates, instead of through a reviewed change to this guard and its corpus.

## Consequences

- The guard keeps every detection its corpus and specs pin, and those specs stay its gate.
- Drift: fixes and new patterns in llm-router do not reach the fork on their own, and the two share an origin but not behavior; compare them by diff against a tagged release, never by name.
- It stays a signal: no rule added to the fork becomes a guarantee, and G1–G6 hold when it misses.
- Revisit when llm-router gains equivalent rules and readings and its guard passes `injection-corpus.spec.ts`, `prompt-guard.spec.ts` and `intake-signal.spec.ts` unchanged; the swap is then a behavior change like any other (AGENTS.md §Working rules), with those specs as its gate.

## References

- [specs/00-scope.md §Reuse from Knowtis](../../specs/00-scope.md#reuse-from-knowtis-declared) (row "Injection guard + corpus")
- [specs/02-security.md §Defense model](../../specs/02-security.md#defense-model) ("Heuristic injection scan"), [§Threat model](../../specs/02-security.md#threat-model) (T1, T2), [§Guarantees in code](../../specs/02-security.md#guarantees-in-code) (G7, G8)
- [DESIGN.md §Trade-offs](../../DESIGN.md#trade-offs) ("Injection guard kept as a fork"), [§Cut and ported](../../DESIGN.md#cut-and-ported) (the guard among the Knowtis ports)
- [docs/compliance.md](../compliance.md), [AI_NOTES.md](../../AI_NOTES.md)
- Code: `apps/api/src/guard/prompt-guard.ts`, `apps/api/src/guard/injection-corpus.ts`; callers `apps/api/src/agent/core/deps.ts` (intake) and `apps/api/src/retrieval/ingest.ts` (G8)
- Tests: `apps/api/src/guard/injection-corpus.spec.ts`, `apps/api/src/guard/prompt-guard.spec.ts`, `apps/api/src/guard/intake-signal.spec.ts`
- Upstream: [`@jovandyaz/llm-router`](https://github.com/jovandyaz/llm-router) 0.2.1, `src/guard/prompt-guard.ts`
