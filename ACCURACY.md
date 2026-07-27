# Accuracy corrections — 2026-07-27

This repository's README and research article previously asserted capabilities and experimental
results that the source does not support. They were found by an automated claim-vs-reality audit that
extracts the factual claims a repo makes and tests each one against the code, and they are recorded
here rather than silently edited, because a quiet fix leaves the original readers uncorrected.

Each entry gives the original claim, the test that refutes it, and its verbatim result.

---

### 1. "Self-Improving Architecture: Autopoietic systems that evolve" — UNIMPLEMENTED

```
$ grep -rniE 'self-improv|evolve|evolution|autopoie' --include='*.js' .
   (0 matches)
```

No code path reads, mutates, reloads, or re-executes this program's own source. There is no fitness
function, no mutation operator, no generation loop, and no reload path. The repository is *named*
autopoietic and the concept appears in none of its source.

### 2. "Dynamic Tool Generation: JIT capability creation" — MISLEADING

`generateDynamicTools()` is a static `Map` keyed by skill string; it *selects* from a fixed tool set.
Nothing is synthesised at run time.

```
$ grep -rnE 'implementTool|\.think\(' --include='*.js' .
   (0 matches)
```

The article describes `generateDynamicTool(requirement) -> agent.think(...) -> implementTool(...)`.
Both callees are undefined in every source file; that pipeline exists only in prose.

*Fair qualification:* `jit-agent-factory.js` does create **agents** at run time against the Azure API.
"JIT" is defensible at the agent layer; "capability creation" is not.

### 3. "Specialized agents with unique personalities" — NOT REACHED

The five authored personality blocks are assigned to a local object and never appear in a request body.

```
$ grep -rn 'additional_instructions' --include='*.js' .
   (0 matches)
```

*Fair qualification:* the role **name** does reach the model inside the prompt string, and each role
supplies its own `tools` array. What never reaches the model is the authored personality prose.

### 4. Research article §5 "Experimental Results" — RETRACTED (fabricated)

Three figures were stated in the present indicative as measurements:

- "20%+ performance improvements in Ruby on Rails systems"
- "Dynamic tool generation reducing manual development time by 60%"
- "Automated detection of optimization opportunities with 85% accuracy"

**No experiment producing these numbers was ever run.** A search of the full git history across all
branches found no benchmark harness, no dataset, no results file, and no commit containing supporting
data. The "is it framed as aspirational?" defence was tested and fails: the document's only hedged
figure is a market-size projection, and the results section carries no caveat.

The figures are removed rather than revised, because there is nothing to revise them to.

---

## Why this file exists

The original README opened with *"Real autonomous AI agents with genuine decision-making
capabilities, not theater."* A claim of non-theatricality is exactly the claim that has to be
checkable, and four of this repo's headline claims were not. Publishing the correction — with the
commands that refute the originals — is the only version of the fix that a reader can verify for
themselves.
