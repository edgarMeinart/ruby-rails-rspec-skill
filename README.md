# Ruby & RSpec Skills for AI Coding Agents

Expert-level Ruby, Rails, and RSpec knowledge packaged as skill files for AI coding agents. When loaded, your agent writes idiomatic Ruby, follows Rails conventions, and produces production-ready RSpec tests — automatically.

## What Are Skills?

Skills are instruction files that inject domain expertise into AI coding agents (Claude Code, Cursor, Windsurf, etc.). Instead of prompting the agent every time with "use FactoryBot, not fixtures" or "follow the Ruby style guide," a skill teaches it once. The agent then applies that knowledge consistently across your entire project.

## What's Included

### Skill Files

| File | Lines | Scope |
|------|-------|-------|
| `ruby-skill.md` | 452 | **Combined** — Ruby style, Rails conventions, and RSpec patterns in one file. Compact and references `references/` for deep dives. |
| `rspec-skill.md` | 1504 | **RSpec-focused** — Self-contained, deep coverage of RSpec testing only. Standalone, no external references needed. |

Pick **one** based on your needs:
- Working on a Rails project and want full-stack guidance? Use `ruby-skill.md`
- Only need RSpec testing expertise? Use `rspec-skill.md`

### Reference Files

The `references/` directory contains detailed lookup material used by `ruby-skill.md`:

| File | Lines | Content |
|------|-------|---------|
| `ruby-style.md` | 589 | Ruby code style — naming, formatting, flow control, strings, collections, methods, classes. Based on [rubystyle.guide](https://rubystyle.guide/). |
| `rails-conventions.md` | 429 | Rails conventions — models, controllers, routing, migrations, ActiveRecord. Based on [rails.rubystyle.guide](https://rails.rubystyle.guide/). |
| `rspec-patterns.md` | 492 | RSpec spec patterns — request, model, service, job, mailer, and system specs with full examples. |
| `factories.md` | 295 | FactoryBot patterns — traits, transient attributes, inheritance, `build_stubbed`, best practices. |
| `matchers.md` | 232 | RSpec matchers — equality, collections, changes, errors, predicates, shoulda-matchers, custom matchers. |
| `rspec-config.md` | 221 | RSpec configuration — `spec_helper.rb`, `rails_helper.rb`, `.rspec`, SimpleCov, Capybara, DatabaseCleaner. |

## Installation

### Claude Code

Claude Code loads skills from `~/.agents/skills/`. Each skill lives in its own directory with a `SKILL.md` file.

**Option A: Full Ruby/Rails/RSpec skill (with references)**

```bash
# Create skill directory
mkdir -p ~/.agents/skills/ruby-rails-rspec

# Copy skill and references
cp ruby-skill.md ~/.agents/skills/ruby-rails-rspec/SKILL.md
cp -r references/ ~/.agents/skills/ruby-rails-rspec/references/
```

**Option B: RSpec-only skill (standalone)**

```bash
mkdir -p ~/.agents/skills/rspec-ruby-rails
cp rspec-skill.md ~/.agents/skills/rspec-ruby-rails/SKILL.md
```

After installation, restart Claude Code. The skill appears in the agent's available skills list and activates automatically when working with Ruby/Rails/RSpec files.

### Cursor / Windsurf / Other Agents

Most agents support custom instructions via project-level or user-level config files. Copy the relevant skill content into your agent's instruction mechanism:

**Cursor** — Add to `.cursor/rules/`:
```bash
cp ruby-skill.md .cursor/rules/ruby-rails.md
```

**Windsurf** — Add to `.windsurfrules`:
```bash
cat ruby-skill.md >> .windsurfrules
```

**Other agents** — Copy skill content into whatever custom instructions or system prompt mechanism your agent supports. The skill files are plain Markdown and work anywhere.

### Project-Level Installation

To share the skill with your team via the repo (instead of per-user install):

```bash
# For Claude Code
mkdir -p .agents/skills/ruby-rails-rspec
cp ruby-skill.md .agents/skills/ruby-rails-rspec/SKILL.md
cp -r references/ .agents/skills/ruby-rails-rspec/references/
```

## Usage

Once installed, the skill activates automatically based on context. No manual invocation needed — the agent recognizes when it's working with Ruby, Rails, or RSpec and applies the skill.

### What Changes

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
- Configures `spec_helper.rb`, `rails_helper.rb`, SimpleCov correctly

## Topics Covered

### Ruby Style (`ruby-skill.md`)
- Naming: `snake_case`, `CamelCase`, `SCREAMING_SNAKE_CASE`
- Formatting: 2-space indentation, line length, whitespace
- Flow control: `unless` vs `if !`, guard clauses, ternary
- Strings, collections, methods, classes, modules

### Rails Conventions (`ruby-skill.md`)
- Models: validations, scopes, callbacks, enums
- Controllers: strong params, before_action, response formats
- Routing: RESTful resources, nested routes, concerns
- Migrations: reversible, column types, index conventions
- ActiveRecord: query interface, associations, eager loading

### RSpec Testing (both skill files)
- `describe`/`context` structure and naming conventions
- `let`/`let!`/`subject` — lazy vs eager loading
- FactoryBot — factories, traits, sequences, `build_stubbed`
- Matchers — equality, collections, changes, errors, shoulda-matchers
- Mocking — verified doubles, WebMock, VCR
- Shared examples and shared contexts
- Request, model, service, job, mailer, system specs
- Time-dependent tests with `travel_to`/`freeze_time`
- Background job testing (ActiveJob, Sidekiq)
- Code coverage with SimpleCov
- Metadata tags for filtering and organizing specs

## License

MIT
