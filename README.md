# opencode config

personal configuration for [opencode.ai](https://opencode.ai) - an ai-powered coding assistant

## structure

```
.
├── agent/              # custom agent definitions
│   ├── expore.md      # exploration agent config
│   └── review.md      # code review agent config
├── knowledge/          # knowledge base for context
│   ├── django-drf.md
│   ├── typescript-pattern.md
│   └── vue-js.md
├── AGENTS.md          # main agent instructions and preferences
└── opencode.jsonc     # opencode configuration
```

## what's configured

- **models**: claude sonnet 4.5 (main), claude haiku 4.5 (lightweight tasks)
- **mcp servers**: context7 (docs), gh_grep (code search)
- **custom agents**: documentation writer with haiku
- **preferences**: coding standards, commit patterns, tech stack guidelines

## usage

this config is loaded automatically by opencode from `~/.config/opencode`

for more info, check out the [opencode docs](https://opencode.ai/docs)
