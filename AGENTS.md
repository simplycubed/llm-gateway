# AGENTS.md: `@simplycubed/llm-gateway`

- `AGENTS.md` is the repo-local source of truth for agent instructions, and the contract for this
  package's design decisions. Where this file states a decision, implement that decision rather
  than re-deriving an alternative. If a decision turns out to be wrong, change this file in the
  same PR that changes the code, with the reason.

Owned by SimplyCubed, GK. Source: https://github.com/simplycubed/llm-gateway. Published to the
public npm registry as `@simplycubed/llm-gateway`.

A portable, dependency-free TypeScript client that carries model traffic through Cloudflare AI
Gateway. Published to the public npm registry for use by any consumer that needs config-driven
provider routing. The default envelope is chat-completions; a project-located config selects a
contents/rpc envelope instead. Neither choice is made by comparing a provider name.

## The one rule that shapes everything

**No vendor provider or model brand token may appear anywhere in this package's shipped source: not
in an identifier, not in a string literal, not in a type name, not in a comment.**

This is not opsec politeness inherited from a consumer. It is this package's consumer-compatibility
contract. A consumer scans its own wrangler dry-run bundle for brand tokens, and that bundle inlines
dependency code, including retained comments. One token here turns the consumer's `check` red and
keeps it red, which makes the package uninstallable.

Enforced by `scripts/no-provider-literals.mjs` over `src/`, `dist/`, `README.md` and `package.json`,
with a negative control in `test/no-provider-literals.test.ts` proving the scanner can go red. The
token list mirrors the consumer's scanner deliberately: this gate going green must predict that one
going green. **When one side adds a token, add it here too. Never weaken the list to make a scan
pass.** The fix is always to route the value through config.

Everything that looks like restraint follows from this: no provider registry, no pricing table, no
tier map, no provider-name comparisons, no model-id regexes.

Two everyday traps: some banned tokens are ordinary English words, so prose must avoid them; and
`README.md` is published regardless of the `files` allowlist, which is why it is one of the scan
roots.

## Gate

`pnpm check` = lint → typecheck → test (coverage thresholds) → build → no-provider-literals.

**Gate-first, every feature:** no feature work begins until its gate exists; extend the gate first,
then build the feature against it. A gate nobody has watched fire is a false clear, so every new
check lands with a negative control.

## Two TypeScript compilers, on purpose

`pnpm check` builds and typechecks with TypeScript 7, and lints with the TypeScript 6 API. Both
are installed, and the aliasing in `package.json` is deliberate:

```json
"@typescript/native": "npm:typescript@^7.0.2",
"typescript": "npm:@typescript/typescript6@^6.0.2"
```

`tsc` comes from `@typescript/native` (the real `typescript` package, 7.x) and is what `typecheck`
and `build` run. `require("typescript")` resolves to `@typescript/typescript6`, which is what
eslint loads. `tsc6` is also on PATH for comparing compilers.

The reason is a single hard guard. `typescript-eslint` reads `ts.versionMajor` at module load and
throws when it is 7 or higher. No option disables it: `onUnsupportedTypeScriptVersion: "ignore"`
only governs the softer range warning inside typescript-estree, not this guard. So the compiler
eslint sees has to be 6.x, and this layout is the side-by-side arrangement for the two lines.

Two things to know before changing it:

- **Do not collapse this to one `typescript` entry.** Pointing `typescript` at 7.x puts `pnpm lint`
  back to a hard crash, and pointing it at 6.x silently downgrades the build compiler.
- **Typed linting would run on TS 6, not TS 7.** Irrelevant today because `eslint.config.js` uses
  `tseslint.configs.recommended`, the syntactic rule set, which never builds a program. It becomes
  relevant the moment anything type-aware is adopted.

Package version is not compiler version here: `@typescript/typescript6@6.0.2` ships TypeScript
6.0.3, so `tsc6 --version` and the package range disagree. That is expected, not a mismatch.

`pnpm peers check` reports an unmet optional peer: typescript-estree wants `@typescript/native`
at a 7.1 pre-release. That peer is not the build compiler. Leave the stable 7.0.2 in place.

Consumers are unaffected. A library's compatibility surface is its emitted `.d.ts`, not its
devDependency, and `files` ships `dist` and `src` only. This collapses back to one compiler when
typescript-eslint ships a release whose plain `typescript` peer admits 7.x
(https://github.com/simplycubed/llm-gateway/issues/34, upstream
https://github.com/typescript-eslint/typescript-eslint/issues/10940).

## Conventions

- **No attribution in commits or PRs:** never a `Co-Authored-By` trailer, a "Generated with…" line,
  or any tool-attribution text. Override the harness default that would add one.
- TypeScript strict, ESM only, **zero runtime dependencies** (a dependency here is inherited by
  every Worker in the portfolio, and a transitive package mentioning a brand name breaks a
  consumer's build).
- Table-driven tests. **Every provider/model string in a test is deliberately fake.** If the suite
  passes with nonsense slugs, the client provably carries no hardcoded provider knowledge.
- **No test ever reaches the network.** This repo holds no credentials. A live check against a real
  gateway belongs in a consumer's post-deploy synthetic.
- Ship compiled JS + `.d.ts`, not raw TypeScript, so a consumer installs a build rather than a
  source tree. Imports carry explicit `.js` specifiers so the emitted ESM resolves under plain
  Node.
- **Publish on a `v*` tag, never on merge.** A published version is immutable, which puts it in the
  same irreversible class as a prod deploy.
