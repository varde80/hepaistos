# Hepaistos

Claude Code plugin.

## Installation

```bash
claude plugin install hepaistos@<marketplace>
```

### Development

```bash
claude --plugin-dir ./
```

## Structure

```
hepaistos/
├── .claude-plugin/
│   └── plugin.json      # Plugin manifest
├── commands/             # Slash commands (/hepaistos:command)
├── skills/               # Skills (auto-matched or invoked)
├── agents/               # Agent definitions
├── hooks/                # Hook scripts
└── README.md
```

## License

MIT
