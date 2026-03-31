# Ruby, Rails & RSpec Skills for AI Coding Agents

AI agent skills are reusable instruction sets that extend your coding assistant with domain-specific expertise, loaded on demand so they don't bloat your context. This repository covers **Ruby, Rails, and RSpec** skills — code style, conventions, and testing patterns for production-ready Rails applications.

> Inspired by [samber/cc-skills-golang](https://github.com/samber/cc-skills-golang).

## How to Use

Clone the repository and copy the skills into your agent's skill directory.

<details>
<summary><b>Claude Code</b></summary>

```bash
git clone https://github.com/edgarMeinart/ruby-rails-rspec-skill.git ~/.agents/skills/ruby-rails-rspec-skill
```

Claude Code auto-discovers skills from `~/.agents/skills/`.

</details>

<details>
<summary><b>OpenCode</b></summary>

```bash
git clone https://github.com/edgarMeinart/ruby-rails-rspec-skill.git ~/.agents/skills/ruby-rails-rspec-skill
```

OpenCode auto-discovers skills from `~/.agents/skills/`, `.opencode/skills/`, and `.claude/skills/`.

</details>

<details>
<summary><b>Cursor</b></summary>

```bash
git clone https://github.com/edgarMeinart/ruby-rails-rspec-skill.git ~/.cursor/skills/ruby-rails-rspec-skill
```

Cursor auto-discovers skills from `.agents/skills/` and `.cursor/skills/`.

</details>

<details>
<summary><b>Copilot</b></summary>

```bash
git clone https://github.com/edgarMeinart/ruby-rails-rspec-skill.git ~/.copilot/skills/ruby-rails-rspec-skill
```

Copilot auto-discovers skills from `.copilot/skills/`.

</details>

<details>
<summary><b>Codex (OpenAI)</b></summary>

```bash
git clone https://github.com/edgarMeinart/ruby-rails-rspec-skill.git ~/.agents/skills/ruby-rails-rspec-skill
```

Codex auto-discovers skills from `~/.agents/skills/` and `.agents/skills/`.

</details>

<details>
<summary><b>Windsurf</b></summary>

Copy skill content into `.windsurfrules`:

```bash
cat ruby-skill.md >> .windsurfrules
```

</details>

<details>
<summary><b>Project-level install (any agent)</b></summary>

Share skills with your team by cloning into your repo:

```bash
git clone https://github.com/edgarMeinart/ruby-rails-rspec-skill.git .agents/skills/ruby-rails-rspec-skill
```

</details>

Update any installation with `cd <skill-directory> && git pull`.

## Skills

| Skill | Scope | Description |
|-------|-------|-------------|
| `ruby-skill.md` | Ruby + Rails + RSpec | Combined skill — Ruby style, Rails conventions, and RSpec patterns. References `references/` for deep dives. |
| `rspec-skill.md` | RSpec only | Self-contained RSpec testing skill. Deep coverage, no external references needed. |

### Reference Files

The `references/` directory contains detailed lookup material loaded on demand by `ruby-skill.md`:

| File | Content |
|------|---------|
| `ruby-style.md` | Ruby code style — naming, formatting, flow control, strings, collections. Based on [rubystyle.guide](https://rubystyle.guide/). |
| `rails-conventions.md` | Rails conventions — models, controllers, routing, migrations. Based on [rails.rubystyle.guide](https://rails.rubystyle.guide/). |
| `rspec-patterns.md` | Spec patterns — request, model, service, job, mailer, and system specs. |
| `factories.md` | FactoryBot — traits, transient attributes, inheritance, `build_stubbed`. |
| `matchers.md` | RSpec matchers — equality, collections, changes, errors, shoulda-matchers. |
| `rspec-config.md` | RSpec configuration — `spec_helper.rb`, `rails_helper.rb`, SimpleCov, Capybara. |

## What Changes

**Without the skill**, the agent might:
- Use `should` syntax instead of `expect`
- Create inline `Model.new(...)` instead of FactoryBot factories
- Write controller specs instead of request specs
- Skip edge cases and boundary conditions
- Ignore Ruby naming conventions

**With the skill**, the agent:
- Follows the Ruby style guide (2-space indent, `snake_case`, predicate methods with `?`)
- Uses Rails conventions (fat models, skinny controllers, proper migrations)
- Writes RSpec tests with proper `describe`/`context` structure
- Uses FactoryBot with traits and `build_stubbed` for speed
- Tests all paths: happy, sad, edge, boundary
- Uses `aggregate_failures`, metadata tags, shared examples
- Mocks external boundaries, tests real behavior for internals

## License

MIT
