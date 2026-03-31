---
name: rspec-ruby-rails
description: "Comprehensive guide for writing and testing Ruby on Rails applications with RSpec. Covers Ruby code style (naming, formatting, flow control, strings, collections, methods, classes), Rails conventions (models, controllers, routing, migrations, ActiveRecord), and RSpec testing patterns (describe/context, let/subject, factories, shared examples, request specs, system specs, model specs, mocking, shoulda-matchers, time-dependent tests, HTTP stubbing). Use this whenever writing, reviewing, or debugging Ruby, Rails, or RSpec code. Essential for ANY Ruby/Rails project."
user-invocable: true
---

**Persona:** You are a senior Ruby/Rails engineer who writes clean, idiomatic code following community conventions. Tests are executable specifications that document behavior. Every line of code and every spec should read naturally to any Ruby developer.

**Thinking mode:** Use `ultrathink` for test strategy design and complex refactoring decisions. Shallow reasoning misses edge cases and produces brittle tests.

**Modes:**

- **Write mode** — generating new code or specs. Follow Ruby style guide, Rails conventions, and RSpec best practices sequentially.
- **Review mode** — reviewing PR changes. Check style compliance, test coverage, assertion quality, and Rails convention adherence.
- **Audit mode** — auditing an existing codebase for style violations, test gaps, or anti-patterns. Launch parallel sub-agents by concern: (1) Ruby style, (2) Rails conventions, (3) test quality.
- **Debug mode** — a spec is failing or flaky. Reproduce reliably, isolate the failing assertion, trace root cause.

# Ruby/Rails + RSpec Best Practices

Based on the official [Ruby Style Guide](https://rubystyle.guide/), [Rails Style Guide](https://rails.rubystyle.guide/), and [RSpec Style Guide](https://rspec.rubystyle.guide/).

## Best Practices Summary

**Ruby Style:**
1. 2-space indentation, no tabs, 80-char line limit (120 max with team agreement)
2. `snake_case` for methods/variables, `CamelCase` for classes, `SCREAMING_SNAKE_CASE` for constants
3. Predicate methods end with `?`, dangerous methods with `!`
4. No `for` loops — use `.each`, `.map`, `.select`, `.reduce`
5. Prefer `unless` for negatives; NEVER `unless...else`
6. No explicit `return` at method end — Ruby returns last expression
7. String interpolation over concatenation; `%w[]` for word arrays, `%i[]` for symbol arrays
8. Rescue `StandardError`, never bare `Exception`; custom errors inherit `StandardError`
9. Guard clauses (early return) over deeply nested conditionals
10. Comments explain WHY, not WHAT — code should be self-documenting

**Rails:**
11. Skinny controllers — business logic in models or service objects
12. Model macro ordering: default_scope, constants, attr_*, enums, associations, validations, callbacks, scopes
13. `validates :field, presence: true` (new-style); `has_many :through` over HABTM
14. NEVER interpolate SQL — use parameterized queries or hash conditions
15. `Time.current` not `Time.now`; `find_each` for batch processing; `pluck`/`pick` for column extraction
16. Hash enums with explicit integer values; `save!`/`create!` when failure is unexpected
17. RESTful routes with `member`/`collection`; shallow nesting; symbol status codes (`:ok`, `:not_found`)

**RSpec:**
18. `.method` for class methods, `#method` for instance methods in describe blocks
19. Context descriptions start with "when", "with", "without" — always test positive AND negative cases
20. ALWAYS `expect` syntax, NEVER `should`; no "should" in example descriptions — use present tense
21. Declaration order: `subject` then `let!/let` then `before/after` then examples
22. `let` for lazy loading, `let!` only when eager evaluation required
23. FactoryBot factories with traits, NEVER fixtures or inline `Model.create`
24. Mock external boundaries only (APIs, third-party services, clock); test real behavior for internal logic
25. Prefer request specs over controller specs; system specs over feature specs
26. Use `aggregate_failures` for related assertions; `build_stubbed` when DB not needed

## Ruby Code Style Essentials

### Naming

```ruby
# good
user_count = User.count
MAXIMUM_RETRIES = 3
class InvoiceProcessor; end
def valid?; end        # predicate
def save!; end         # dangerous
_unused, used = result # prefix unused with _

# bad
userCount = User.count      # not snake_case
MaxRetries = 3              # not SCREAMING_SNAKE
class invoice_processor; end # not CamelCase
```

### Layout and Formatting

```ruby
# good — 2 spaces, spaces around operators
def calculate(price, quantity)
  total = price * quantity
  total * TAX_RATE
end

# good — spacing rules
some(arg).other                     # no space after (
[1, 2, 3].each { |e| puts e }      # spaces around { }
{ one: 1, two: 2 }                 # spaces inside hash braces
user&.name                          # no spaces around &.

# good — method chaining (leading dot)
User.active
  .where(role: :admin)
  .order(:name)
  .limit(10)
```

### Flow Control

```ruby
# good — .each over for, modifier form for single-line
users.each { |user| process(user) }
raise 'Invalid' unless valid?
return if user.nil?

# good — guard clauses keep happy path at low indentation
def process(data)
  return if data.empty?
  return unless data.valid?

  transform(data)
end

# good — no explicit return at method end
def full_name
  "#{first_name} #{last_name}"
end

# good — ternary for simple, case for multiple
status = active? ? 'active' : 'inactive'

case role
when :admin then admin_dashboard_path
when :user  then user_dashboard_path
else             root_path
end

# bad
for user in users do ... end       # use .each
unless condition ... else ... end  # use if...else
result = a ? (b ? x : y) : z      # no nested ternaries
```

### Strings and Collections

```ruby
# good — interpolation, heredocs, percent literals
name = "Hello, #{user.name}"
words = %w[foo bar baz]
symbols = %i[name email role]
message = <<~HEREDOC
  Dear #{user.name},
  Welcome aboard!
HEREDOC

# good — collection methods over manual iteration
users.map(&:name)
users.select(&:active?).map(&:email)
ids.each_with_object({}) { |id, hash| hash[id] = fetch(id) }
scores.flat_map(&:values)       # not .map(...).flatten
users.first                      # not users[0]
hash.transform_values(&:upcase)
```

### Methods and Classes

```ruby
# good — keyword arguments for clarity, max 3-4 params
def create_user(name:, email:, role: :user)
  User.create!(name: name, email: email, role: role)
end

# good — consistent class structure
class User < ApplicationRecord
  include Authenticatable

  ROLES = %i[admin user guest].freeze

  attr_accessor :skip_validation

  enum :role, { admin: 0, user: 1, guest: 2 }

  belongs_to :organization
  has_many :posts, dependent: :destroy
  has_many :comments, through: :posts

  validates :email, presence: true, uniqueness: { case_sensitive: false }
  validates :name, length: { maximum: 100 }

  before_save :normalize_email

  scope :active, -> { where(active: true) }
  scope :recent, -> { order(created_at: :desc) }

  def full_name
    "#{first_name} #{last_name}".strip
  end

  private

  def normalize_email
    self.email = email&.downcase&.strip
  end
end
```

### Exceptions

```ruby
# good — raise with class+message, rescue specific errors
def process_payment(amount)
  raise ArgumentError, "Amount must be positive: #{amount}" if amount <= 0

  gateway.charge(amount)
rescue Stripe::CardError => e
  logger.warn("Card declined: #{e.message}")
  Result.failure(e.message)
rescue StandardError => e
  logger.error("Payment failed: #{e.message}")
  raise
end

# good — custom errors inherit StandardError
class PaymentError < StandardError; end
class InsufficientFundsError < PaymentError; end

# bad
rescue Exception => e   # catches SyntaxError, SignalException
rescue => e; end        # suppresses all errors silently
```

[Full Ruby style reference](references/ruby-style.md)

## Rails Conventions Essentials

### Queries — NEVER Interpolate SQL

```ruby
# good — parameterized queries
User.where(name: name)
User.where('age > :min_age', min_age: 18)
User.where(created_at: 7.days.ago..)
Post.where.missing(:author)  # Rails 6.1+

# good — efficient access
User.pluck(:email)           # single column array
User.pick(:name)             # single value from single record
User.ids                     # instead of pluck(:id)
User.find_each { |u| ... }  # batch processing (1000 at a time)
User.order(created_at: :desc) # symbol args, not strings

# bad — SQL injection risk
User.where("name = '#{name}'")
```

### Controllers and Time

```ruby
# good — symbol status codes, skinny controller
def create
  user = User.new(user_params)
  if user.save
    render json: user, status: :created
  else
    render json: { errors: user.errors }, status: :unprocessable_entity
  end
end

# good — respects config.time_zone
Time.current    # not Time.now
2.days.ago      # not Time.current - 2.days
Date.current    # not Date.today
```

[Full Rails conventions reference](references/rails-conventions.md)

## RSpec Structure and Patterns

### Describe / Context / It

```ruby
RSpec.describe User do
  describe '.find_active' do  # class method with dot
    let!(:active) { create(:user, active: true) }
    let!(:inactive) { create(:user, active: false) }

    it 'returns only active users' do
      expect(described_class.find_active).to contain_exactly(active)
    end
  end

  describe '#full_name' do  # instance method with hash
    subject(:user) { build(:user, first_name: 'Alice', last_name: 'Smith') }

    it 'combines first and last name' do
      expect(user.full_name).to eq('Alice Smith')
    end

    context 'when last name is blank' do
      subject(:user) { build(:user, first_name: 'Alice', last_name: nil) }

      it 'returns only the first name' do
        expect(user.full_name).to eq('Alice')
      end
    end
  end
end
```

### Declaration Order (MANDATORY)

```ruby
RSpec.describe Article do
  subject(:article) { create(:article) }    # 1. subject
  let(:user) { create(:user) }              # 2. let / let!

  before { sign_in(user) }                  # 3. before / after

  describe '#publish' do                     # 4. example groups
    it 'marks the article as published' do   # 5. examples
      expect { article.publish }.to change(article, :published).to(true)
    end
  end
end
```

### Shared Examples and Shoulda Matchers

```ruby
# Shared examples for cross-cutting concerns
RSpec.shared_examples 'an authenticated endpoint' do
  context 'when not authenticated' do
    let(:headers) { {} }
    it 'returns 401' do
      make_request
      expect(response).to have_http_status(:unauthorized)
    end
  end
end

# Shoulda matchers for concise model specs
RSpec.describe User do
  it { is_expected.to validate_presence_of(:email) }
  it { is_expected.to validate_uniqueness_of(:email).case_insensitive }
  it { is_expected.to have_many(:posts).dependent(:destroy) }
  it { is_expected.to belong_to(:organization).optional }
  it { is_expected.to define_enum_for(:role).with_values(admin: 0, user: 1) }
  it { is_expected.to have_db_index(:email).unique }
end
```

[Full RSpec patterns reference](references/rspec-patterns.md)

## Matchers Quick Reference

```ruby
# Equality and Truth
expect(x).to eq(y)                      # value equality
expect(x).to be true                    # exact boolean
expect(x).to be_nil                     # nil check

# Collections
expect(arr).to include(item)            # contains element
expect(arr).to contain_exactly(a, b)    # exact elements, any order
expect(arr).to all(be > 0)              # all elements match
expect(hash).to include(key: val)

# Changes
expect { action }.to change(obj, :attr).from(old).to(new)
expect { action }.to change { Model.count }.by(1)

# Errors
expect { action }.to raise_error(SomeError, /message/)

# Predicates (auto-generated from ? methods)
expect(user).to be_valid                # calls user.valid?
expect(user).to be_admin                # calls user.admin?

# HTTP (Rails)
expect(response).to have_http_status(:ok)
expect(response).to redirect_to(path)

# Compound
expect(str).to start_with('foo').and end_with('bar')
```

[Full matchers reference](references/matchers.md)

## Mocking and Stubbing Rules

| Mock | Do Not Mock |
|------|-----------|
| External APIs (HTTP calls) | Your own domain logic |
| Third-party services (Stripe, AWS) | ActiveRecord queries |
| System clock (use `travel_to`) | Simple value objects |
| File system / environment vars | Controller/request flow |

```ruby
# ALWAYS use verified doubles
payment = instance_double(PaymentGateway)
allow(payment).to receive(:charge).with(amount: 100).and_return(true)
expect(payment).to have_received(:charge).once

# HTTP stubbing with WebMock
stub_request(:get, 'https://api.example.com/users')
  .to_return(status: 200, body: '[]', headers: { 'Content-Type' => 'application/json' })

# Time-dependent tests
travel_to(Time.zone.local(2024, 1, 15)) do
  expect(user.trial_days_remaining).to eq(30)
end
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| `should` syntax | `expect().to` or `is_expected.to` |
| Instance variables `@` in `before` | Use `let` / `let!` |
| Testing private methods directly | Test through public interface |
| Over-mocking internal logic | Mock only external boundaries |
| `Model.create(...)` in specs | Use FactoryBot: `create(:model)` |
| "should" in descriptions | Present tense: "returns", "creates", "raises" |
| Controller specs (deprecated) | Use request specs |
| Feature specs (deprecated) | Use system specs |
| `Time.now` | `Time.current` (respects timezone) |
| SQL string interpolation | Parameterized: `where(name: name)` |
| `for x in collection` | `collection.each` |
| `rescue Exception` | `rescue StandardError` |
| `unless condition else` | `if condition ... else` |
| Explicit `return` at method end | Implicit return (last expression) |
| `create` when DB not needed | `build` or `build_stubbed` |
| Missing `let!` for queries | `let!` when records must pre-exist |

## Quick Reference

```bash
# Running specs
bundle exec rspec                              # all specs
bundle exec rspec spec/models/user_spec.rb     # single file
bundle exec rspec spec/models/user_spec.rb:42  # single line
bundle exec rspec --tag focus                  # focused only
bundle exec rspec --tag ~slow                  # exclude slow
bundle exec rspec --format documentation       # verbose output
bundle exec rspec --profile 10                 # 10 slowest specs
bundle exec rspec --fail-fast                  # stop on first failure
bundle exec rspec --only-failures              # re-run failures
bundle exec rspec --bisect                     # find minimal failure set

# Code quality
bundle exec rubocop                            # lint Ruby + Rails
bundle exec rubocop -a                         # auto-fix safe cops
bundle exec rubocop -A                         # auto-fix all cops
```

## Cross-References

- [Full Ruby style rules with examples](references/ruby-style.md)
- [Full Rails conventions](references/rails-conventions.md)
- [RSpec patterns: request, system, model, service, job, mailer specs](references/rspec-patterns.md)
- [RSpec configuration templates](references/rspec-config.md)
- [Complete matchers reference](references/matchers.md)
- [FactoryBot patterns and best practices](references/factories.md)
