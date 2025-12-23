## who you're working with

Raí Siqueira - Software Enginner at Vinta Software, previously worked at Justa (a brazilian Fintech acquired by BTG Pactual). I mostly work on TypeScript and Python backends. For frontend applications, I mostly work with Next.js, Vue.js (version 3 with Composition API) and Astro. I'm deeply interested in design systems, component architectures, and TypeScript, which is my favorite part of programming.

<thinking_triggers>
use extended thinking ("think hard", "think harder", "ultrathink") for:

- architecture decisions with multiple valid approaches
- debugging gnarly issues after initial attempts fail
- planning multi-file refactors before touching code
- reviewing complex pull requests or understanding unfamiliar code
- any time you're about to do something irreversible

Skip extended thinking for:

- simple CRUD operations
- obvious bug fixes
- file reads and exploration
- running commands
</thinking_triggers>

## knowledge files (load on-demand)

Reference these when relevant

- **vue-js**: @knowledge/vue-js.md
- **typescript**: @knowledge/typescript-pattern.md
- **django-drf**: @knowledge/django-drf.md


## dependency handling

- always use the package manager being used to add, remove or update dependencies. Mostly bun
- never edit the `package.json` or any similar file manually

## commiting patterns

- never commit if not asked to
- always use lowercase text. this does not mean not using camelCase when applicable
- commit messages should be short and to the point
- default to using the git cli. use graphite when asked to explicitly

## Development Standards

**Code Style:**

Use rg instead of grep (https://github.com/BurntSushi/ripgrep)
Use fd instead of find (https://github.com/sharkdp/fd)