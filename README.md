# code-stewardship

An Agent Skill that nudges coding agents out of "blindly patch and move on"
mode and into long-term codebase stewardship.

Coding agents are good at making the immediate request pass—and notorious for
what they leave behind: bolted-on workarounds instead of root-cause fixes,
custom plumbing where a single build flag belonged, ceremonial
normalize/encode/hash layers nobody needed, scattered magic strings, slow
harnesses, log-scraping tests, and walls of redundant comments. They also
grind: hunting bugs by hand round after round instead of building a fuzz
harness, or bolting guards onto a flawed design instead of questioning it.
Worse, when implementation uncovers a real flaw or trade-off, they often
quietly hack around it instead of thinking it through with you.

[`SKILL.md`](./skills/code-stewardship/SKILL.md) acts as a lightweight,
non-dogmatic set of reminders:

- **Step back before grinding** — explain anomalies instead of routing around
  them, check whether the build system, toolchain, runtime, or upstream
  contract already owns the problem, turn repetitive manual work into
  leverage (fuzzers, property tests, scripts, types), and question existing
  designs instead of policing callers around their flaws.
- **Prefer an upstream fix to compatibility baggage** — check direct upgrades
  before inventing shims, and ask about material version or toolchain choices
  with evidence and a recommendation.
- **Own the work, surface the big calls** — carry the task through
  autonomously, and bring major design decisions and genuine trade-offs to the
  user in plain, accessible language.
- **Reject ceremony and bloat** — keep solutions proportional, drop gratuitous
  layers and flags, and work with existing code without forcing unrelated
  things together.
- **Keep one source of truth, declarative and pure** — derive views and state
  from one canonical definition, express rules as data rather than branching
  choreography, and keep core logic functional with effects at the edges.
- **Let the compiler carry the load** — prefer closed types, exhaustive
  matching, and real structure over heuristics, magic strings, or comment
  promises.
- **Keep tests fast and sharp** — test contracts directly instead of scraping
  logs or normalizing heavy, sluggish harnesses.
- **Keep comments terse and honest** — skip narration, pace follow-ups with
  specific `NOTE`/`TODO`/`FIXME` markers, and heed existing ones in touched
  code.
- **Review your own diff before finishing** — reread the change as a skeptical
  reviewer and delete what does not belong.

## Installation

```bash
npx skills add lei-jia-xing/code-stewardship
```

Or copy/symlink [`skills/code-stewardship`](./skills/code-stewardship) into your
coding agent's skills directory.

## License

[MIT](./LICENSE)
