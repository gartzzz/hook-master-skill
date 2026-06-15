# Hook Master — Claude Code Skill

A Claude Code skill that creates (or audits) high-impact **hooks** — the first 3-5 seconds of any ad, short, long-form video, email, VSL, post or outreach — using the validated framework from *$100M Playbook: Hooks* by Alex Hormozi (Acquisition.com, 2025).

> "After you've written your headline, you've spent eighty cents of your advertising dollar." — David Ogilvy
>
> Hormozi: "If you have ten hours to advertise, focus your first eight hours on the hooks."

Trabaja en español por defecto pero adapta el framework al idioma del avatar del proyecto.

## What it does

When you invoke this skill on a project, it runs a 5-phase workflow:

1. **Deep dive** — extracts the avatar, the offer/transformation, real proof (numbers, cases, names) and the traffic awareness level. The call-out depends 100% on knowing exactly who you're talking to.
2. **Angles** — lists 5-8 distinct angles (dominant frustration, forbidden desire, common enemy, contrarian belief, specific result, confession, shortcut, the mistake everyone makes).
3. **Generation + validation** — produces a batch of hooks spread across the **8 verbal types** + nonverbal pairing, then scores **every** hook with the **S.C.O.R.E.** validator. Only hooks ≥8/10 ship; anything lower is rewritten against its weakest axis.
4. **70-20-10 organization** — buckets the batch into Core (proven, modeled from winners) / Emerging (winner-adjacent) / Big swings (risky new ideas), per Google's innovation rule.
5. **Test plan** — how many to record/send per asset (10 hooks : 1 ad, 3-4 for long-form, split-test for email) and the learning loop: top 10% → make more; bottom 10% → make less.

Output: a single `hooks.md` with avatar + angles + scored hooks (labeled `H01...` for A/B traceability) + 70-20-10 table + test plan.

## The validated framework: S.C.O.R.E.

Every hook is scored 0-2 on five axes (max 10). **Only hooks ≥8 are delivered.**

| Axis | Question |
|---|---|
| **S — Stop** | Does it pierce the scroll in the first 3 seconds? (pattern interrupt) |
| **C — Call-out** | Does the right avatar instantly think "this is for me"? (cocktail-party effect) |
| **O — Open loop** | Does it open a curiosity gap that demands the next line? |
| **R — Reward** | Does it promise clear, desirable value? (the value-condition) |
| **E — Edge** | Is it specific and charged — numbers, names, stakes, no clichés? |

Plus the **80% promise / 20% curiosity** rule, calibrated to traffic awareness (colder = more explicit promise).

## Installation

```bash
git clone https://github.com/gartzzz/hook-master-skill ~/.claude/skills/hook-master
```

That's it. Restart your Claude Code session and the skill is available.

## Usage

Two ways to invoke:

```
/hook-master                          # slash command
/hook-master ./my-project ad          # with project path + asset goal
```

Or auto-trigger by mentioning keywords in any Claude Code conversation:
- "necesito un hook para este reel"
- "mejora la primera línea de mi ad"
- "dame ganchos / openings / scroll-stoppers para este short"
- "audita los hooks de mi VSL"

## Folder structure

```
hook-master/
├── SKILL.md                          # Entry point: 5-phase workflow + audit mode
└── references/
    ├── hook-anatomy.md               # The 2 parts: call-out + value-condition (cocktail-party effect)
    ├── score-validator.md            # The S.C.O.R.E. validator + 80/20 rule + rewrite diagnostics
    ├── hook-types.md                 # The 8 verbal types (template + Hormozi example each) + nonverbal pairing
    ├── 70-20-10-system.md            # Effort allocation + per-asset test ratios + learning loop
    └── swipe-file.md                 # Hormozi's 121 best hooks, bucketed — model the structure, not the words
```

## How it works (the core idea)

Hormozi's central thesis:

> A hook is whatever gets attention. If nobody notices your ad, nobody buys your stuff — nothing else matters. The same offer with a different first sentence goes from bomb to monster.

Every hook has **exactly two parts**:

1. **Call-out** — makes the right person think "this is for me" (the cocktail-party effect: your name pierces the noise of a loud room).
2. **Value-condition** — the promise: "if you consume this, you get X."

Miss one and it isn't a hook — it's noise. The skill generates across the 8 verbal types so the batch has the variety that feeds testing, validates each hook with S.C.O.R.E., and never delivers a monotone batch.

## Source material & copyright

The framework is derived from *$100M Playbook: Hooks — How to Double Your Marketing in Under 5 Seconds* by Alex Hormozi (Acquisition.com, 2025). **The full text of the playbook is NOT included in this repo** — it remains under copyright of Acquisition.com LLC. This skill distills the method, the hook anatomy, the 8 types, the 70-20-10 rule and the swipe-file patterns; it does not reproduce the book.

If you want the deep version, get the original playbook from Acquisition.com.

## License

MIT — see [LICENSE](LICENSE).

You're free to use, modify, redistribute, fork, embed in your own stack, whatever. Credit is appreciated but not required.

## Author

[@gartzzz](https://github.com/gartzzz)

## Contributing

Found an angle that produces generic hooks? A weak axis in S.C.O.R.E.? Open an issue or PR. Especially welcome:

- New per-type templates in `references/hook-types.md`
- Dissected real winning hooks (with attribution) in `references/swipe-file.md`
- Improvements to the S.C.O.R.E. rubric based on real test data
- Translations of the prose to other languages

Keep the spirit: **specific over generic, validated over vibes, scored over assumed**.
