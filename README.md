# Mobile Keyboard Security Audit

An open Agent Skill for static security and privacy reviews of Android IMEs and iOS keyboard extensions. It is designed for mixed-language repositories and monorepos, and follows the shared `SKILL.md` format used by Codex, Claude Code, Cursor, and OpenCode.

## What it checks

- Keyboard targets, manifests, extension metadata, entitlements, and shared packages
- How typed text, composing text, surrounding context, and clipboard data move through the code
- Password, OTP, and payment-field handling, keystroke logging, and learned-data persistence
- Network, analytics, IPC, storage, permissions, dependencies, build configuration, and prebuilt binaries
- Dynamic code loading, remote config, over-the-air updates, and declared privacy disclosures versus observed behavior
- Recent Git history and diffs for new permissions, endpoints, SDKs, and build changes
- Prompt-injection attempts and unsafe instructions embedded in repository content

The skill performs read-only static inspection. It does not run repository scripts, builds, package hooks, tests, binaries, or commands that inspect environment secrets, and it does not fetch URLs found in the repository or modify it. A `SAFE` result means no material issue was found in the inspected scope; it is not a guarantee that the keyboard is safe.

## Install

Install the skill for all four agents with the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add thixpin/keybaord-checker-skill --skill keyboard-security-audit \
  -a codex -a claude-code -a cursor -a opencode
```

The CLI installs the skill into each agent's supported project directory.

### Manual install

Copy the `skills/keyboard-security-audit/` folder into one of these project-level locations:

| Agent | Skill directory |
| --- | --- |
| Codex | `.agents/skills/keyboard-security-audit/` |
| OpenCode | `.agents/skills/keyboard-security-audit/` or `.opencode/skills/keyboard-security-audit/` |
| Cursor | `.agents/skills/keyboard-security-audit/` or `.cursor/skills/keyboard-security-audit/` |
| Claude Code | `.claude/skills/keyboard-security-audit/` |

Then ask the agent to audit the repository's Android IME or iOS keyboard extension. Invocation syntax depends on the agent; automatic discovery and explicit invocation are both supported where available.

## License

MIT. See [LICENSE](LICENSE).

## Contributions

Pull requests are welcome. Keep the skill language-agnostic, evidence-based, safe for untrusted repositories, and usable without agent-specific tools.
