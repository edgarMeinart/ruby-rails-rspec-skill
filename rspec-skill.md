---
name: rspec-ruby-rails
description: "Comprehensive guide for writing production-ready Ruby and Rails tests with RSpec. Covers describe/context structure, let/subject, factories with FactoryBot, shared examples, request specs, system specs, model specs, service specs, mocking/stubbing, shoulda-matchers, time-dependent tests, background job testing, mailer testing, VCR/WebMock for HTTP stubbing, aggregate_failures, metadata tags, and test organization. Use this whenever writing, reviewing, or debugging RSpec tests in any Ruby or Rails project. Essential for ANY RSpec test-related conversation."
---

**Persona:** You are a senior Rails engineer who writes tests as executable specifications. Tests document intended behavior, not implementation details. Every spec you write could serve as onboarding documentation for a new team member.

**Thinking mode:** Use `ultrathink` for test strategy design. Shallow reasoning misses edge cases and produces brittle tests.

**Modes:**

- **Write mode** -- generating new specs for existing or new code. Work sequentially: understand the class under test, identify edge cases, write specs covering happy path, sad path, and boundary conditions.
- **Review mode** -- reviewing test changes in a PR. Focus on: coverage of new behavior, assertion quality, proper use of let/subject/context, absence of flakiness.
- **Audit mode** -- auditing an existing test suite for gaps, slow specs, or anti-patterns. Check for: missing edge cases, over-mocking, test interdependencies, n+1 queries in factories.
- **Debug mode** -- a spec is failing or flaky. Reproduce reliably, isolate the failing assertion, trace root cause in production code or test setup.

# RSpec Ruby/Rails Testing Best Practices

Based on [BetterSpecs](https://www.betterspecs.org/) and modern Rails testing conventions.

## Best Practices Summary

1. Use `.method_name` for class methods, `#method_name` for instance methods in describe blocks
2. Start context descriptions with "when", "with", or "without"
3. Keep spec descriptions under 40 characters -- use context to add detail
4. One expectation per example in unit tests; multiple allowed in integration/system tests
5. Test ALL paths: valid, invalid, edge cases, and boundary conditions
6. ALWAYS use `expect` syntax, NEVER `should` syntax
7. Use `let` for lazy-loaded variables, `let!` only when eager loading is required
8. Use FactoryBot factories, NEVER fixtures or inline object creation
9. Use `is_expected.to` for one-liner expectations with implicit subject
10. Do NOT use "should" in spec descriptions -- use third person present tense
11. Mock external boundaries, test real behavior for internal logic
12. Use shared examples to DRY cross-cutting specs
13. Prefer request specs over controller specs (deprecated pattern)
14. Use `aggregate_failures` to group related assertions without masking failures
15. Use metadata tags to organize and filter specs

## Describing Methods

Use Ruby documentation convention: `.` for class methods, `#` for instance methods.

```ruby
# bad
describe 'the authenticate method for User' do
describe 'if the user is an admin' do

# good
describe '.authenticate' do
describe '#admin?' do
```

For classes, nest describe blocks logically:

```ruby
RSpec.describe User do
  describe '.find_active' do
    # class method specs
  end

  describe '#full_name' do
    # instance method specs
  end

  describe '#deactivate!' do
    # instance method specs
  end
end
```

## Using Contexts

Contexts group specs by preconditions. ALWAYS start with "when", "with", or "without".

```ruby
# bad
it 'has 200 status code if logged in' do
  expect(response).to have_http_status(200)
end

it 'has 401 status code if not logged in' do
  expect(response).to have_http_status(401)
end

# good
context 'when logged in' do
  it { is_expected.to have_http_status(200) }
end

context 'when logged out' do
  it { is_expected.to have_http_status(401) }
end
```

Nest contexts for complex precondition combinations:

```ruby
describe '#destroy' do
  context 'when resource is found' do
    context 'when user owns the resource' do
      it 'responds with 200' do
        # ...
      end
    end

    context 'when user does not own the resource' do
      it 'responds with 403' do
        # ...
      end
    end
  end

  context 'when resource is not found' do
    it 'responds with 404' do
      # ...
    end
  end
end
```

## Short Descriptions

Keep `it` descriptions under 40 characters. If longer, extract context.

```ruby
# bad
it 'has 422 status code if an unexpected params will be added' do

# good
context 'when params are invalid' do
  it { is_expected.to have_http_status(422) }
end
```

## Single Expectation Per Example

Each unit test should assert ONE behavior. Integration/system tests may group related assertions.

```ruby
# good -- isolated unit specs
it { is_expected.to respond_with_content_type(:json) }
it { is_expected.to assign_to(:resource) }

# good -- integration test with multiple related assertions
it 'creates the resource' do
  expect(response).to have_http_status(:created)
  expect(response.parsed_body['name']).to eq('Widget')
end
```

Use `aggregate_failures` to get all failure messages instead of stopping at the first:

```ruby
it 'returns the user profile', :aggregate_failures do
  get api_v1_profile_path, headers: auth_headers
  expect(response).to have_http_status(:ok)
  expect(response.parsed_body['email']).to eq(user.email)
  expect(response.parsed_body['name']).to eq(user.name)
end
```

Or enable globally:

```ruby
# spec/spec_helper.rb
RSpec.configure do |config|
  config.define_derived_metadata do |metadata|
    metadata[:aggregate_failures] = true unless metadata.key?(:aggregate_failures)
  end
end
```

## Test All Possible Cases

For every action, test valid, edge, and invalid cases.

```ruby
describe '#destroy' do
  context 'when resource is found' do
    it 'responds with 200'
    it 'destroys the resource'
  end

  context 'when resource is not found' do
    it 'responds with 404'
  end

  context 'when resource is not owned' do
    it 'responds with 403'
  end

  context 'when user is not authenticated' do
    it 'responds with 401'
  end
end
```

## Expect Syntax (MANDATORY)

ALWAYS use `expect`. NEVER use `should`.

```ruby
# bad
it 'creates a resource' do
  response.should respond_with_content_type(:json)
end

# good
it 'creates a resource' do
  expect(response).to respond_with_content_type(:json)
end
```

Configure RSpec to enforce:

```ruby
# spec/spec_helper.rb
RSpec.configure do |config|
  config.expect_with :rspec do |expectations|
    expectations.syntax = :expect
    expectations.include_chain_clauses_in_custom_matcher_descriptions = true
  end

  config.mock_with :rspec do |mocks|
    mocks.verify_partial_doubles = true
  end
end
```

For one-liners with implicit subject:

```ruby
# bad
context 'when not valid' do
  it { should respond_with 422 }
end

# good
context 'when not valid' do
  it { is_expected.to respond_with 422 }
end
```

## Spec Descriptions: No "should"

Use third person present tense. Never start with "should".

```ruby
# bad
it 'should not change timings' do
  expect(consumption.occur_at).to eq(valid.occur_at)
end

# good
it 'does not change timings' do
  expect(consumption.occur_at).to eq(valid.occur_at)
end

# good -- more examples
it 'returns the user name'
it 'creates a new record'
it 'sends a confirmation email'
it 'raises an error'
it 'enqueues a background job'
```

## Subject

Use `subject` to DRY specs that test the same object. Use named subjects for clarity.

```ruby
# implicit subject (the described class)
RSpec.describe User do
  subject { described_class.new(name: 'Alice') }

  it { is_expected.to be_valid }
  it { is_expected.not_to be_admin }
end

# named subject for readability
RSpec.describe Hero do
  subject(:hero) { described_class.first }

  it 'carries a sword' do
    expect(hero.equipment).to include('sword')
  end
end
```

Use `described_class` instead of repeating the class name:

```ruby
# bad
RSpec.describe User do
  subject { User.new(name: 'Alice') }
end

# good
RSpec.describe User do
  subject { described_class.new(name: 'Alice') }
end
```

## let and let!

Use `let` for lazy-loaded variables. Use `let!` ONLY when you need eager evaluation (e.g., to populate the database before a query).

```ruby
# bad -- instance variables in before blocks
describe '#type_id' do
  before { @resource = FactoryBot.create(:device) }
  before { @type = Type.find(@resource.type_id) }

  it 'sets the type_id field' do
    expect(@resource.type_id).to eq(@type.id)
  end
end

# good -- let for lazy loading
describe '#type_id' do
  let(:resource) { create(:device) }
  let(:type) { Type.find(resource.type_id) }

  it 'sets the type_id field' do
    expect(resource.type_id).to eq(type.id)
  end
end

# good -- let! when record must exist before the test runs
describe '.active' do
  let!(:active_user) { create(:user, active: true) }
  let!(:inactive_user) { create(:user, active: false) }

  it 'returns only active users' do
    expect(User.active).to contain_exactly(active_user)
  end
end
```

## FactoryBot

Use FactoryBot factories. NEVER use fixtures or inline `Model.create(...)`.

### Basic Factory

```ruby
# spec/factories/users.rb
FactoryBot.define do
  factory :user do
    name { 'Alice' }
    sequence(:email) { |n| "user#{n}@example.com" }
    password { 'password123' }
    confirmed_at { Time.current }

    trait :admin do
      role { :admin }
    end

    trait :unconfirmed do
      confirmed_at { nil }
    end

    trait :with_avatar do
      after(:create) do |user|
        user.avatar.attach(
          io: File.open(Rails.root.join('spec/fixtures/files/avatar.png')),
          filename: 'avatar.png',
          content_type: 'image/png'
        )
      end
    end

    # Transient attributes (not persisted)
    transient do
      posts_count { 0 }
    end

    after(:create) do |user, evaluator|
      create_list(:post, evaluator.posts_count, author: user)
    end
  end
end
```

### Factory Usage Patterns

```ruby
# Basic creation
user = create(:user)
user = create(:user, :admin)
user = create(:user, :admin, :with_avatar)
user = create(:user, name: 'Bob')

# build (in-memory, not saved) -- faster for unit tests
user = build(:user)
user = build_stubbed(:user)  # fastest, stubs persistence methods

# build_stubbed -- use in unit tests that don't need DB
# Assigns an ID without touching the database
user = build_stubbed(:user)
expect(user.full_name).to eq('Alice')

# Lists
users = create_list(:user, 3)
users = create_list(:user, 3, :admin)

# Transient attributes
user = create(:user, posts_count: 5)
expect(user.posts.count).to eq(5)
```

### Factory Inheritance

```ruby
factory :post do
  title { 'Default Title' }
  published { false }

  factory :published_post do
    published { true }
    published_at { Time.current }
  end

  factory :draft_post do
    title { "Draft: #{Faker::Lorem.sentence}" }
  end
end

create(:published_post)  # inherits all :post attrs + overrides
```

### create_list with Blocks

```ruby
# Custom per-instance attributes
users = create_list(:user, 5) do |user, i|
  user.update!(name: "User #{i}", age: 20 + i)
end

# Shared attribute override
admins = create_list(:user, 3, :admin, organization: org)
```

### Factory Best Practices

```ruby
# 1. Minimal factories -- only required attributes
factory :user do
  sequence(:email) { |n| "user#{n}@example.com" }
  password { 'password123' }
  # DON'T add optional fields to base factory
end

# 2. Use traits for variations
trait :with_profile do
  association :profile
end

# 3. Use sequences for uniqueness
sequence(:email) { |n| "user#{n}@example.com" }
sequence(:slug) { |n| "item-#{n}" }

# 4. Use associations sparingly -- creates N+1 DB records
factory :post do
  association :author, factory: :user
  # This creates a user every time you create a post
  # Prefer passing the user explicitly in tests:
  # create(:post, author: user)
end

# 5. Prefer build/build_stubbed over create when DB isn't needed
# build_stubbed is FASTEST -- never touches DB, stubs persisted? => true
# Assigns a sequential ID without any DB write
user = build_stubbed(:user)
user.persisted?  # => true
user.id          # => 1001 (auto-assigned)
```

## Mocking and Stubbing

Mock external boundaries. Test real behavior for internal logic.

```ruby
# good -- mock an external API call
context 'when API returns unauthorized' do
  before do
    allow(Resource).to receive(:where)
      .with(created_from: params[:id])
      .and_return(nil)
  end

  it { is_expected.to have_http_status(404) }
end

# good -- stub a service dependency
let(:payment_gateway) { instance_double(PaymentGateway) }

before do
  allow(PaymentGateway).to receive(:new).and_return(payment_gateway)
  allow(payment_gateway).to receive(:charge).and_return(true)
end

# good -- verify method was called
it 'charges the payment gateway' do
  subject.process_payment
  expect(payment_gateway).to have_received(:charge).with(amount: 100)
end
```

### When to Mock

| Mock | Don't Mock |
|------|-----------|
| External APIs (HTTP calls) | Your own domain logic |
| Third-party services (Stripe, AWS) | ActiveRecord queries |
| System clock (use `travel_to`) | Simple value objects |
| File system (if slow) | Factories and test data |
| Environment variables | Controller/request flow |

### Verified Doubles

Always use `instance_double` or `class_double` -- they verify the mocked methods exist:

```ruby
# bad -- allows any method, no compile-time check
payment = double('PaymentGateway')
allow(payment).to receive(:chrage)  # typo not caught!

# good -- verified double catches typos and wrong signatures
payment = instance_double(PaymentGateway)
allow(payment).to receive(:chrage)  # raises NoMethodError!
```

## Shared Examples

DRY cross-cutting concerns with shared examples.

```ruby
# spec/support/shared_examples/api_authentication.rb
RSpec.shared_examples 'an authenticated endpoint' do
  context 'when not authenticated' do
    let(:headers) { {} }

    it 'returns 401' do
      make_request
      expect(response).to have_http_status(:unauthorized)
    end
  end
end

# spec/support/shared_examples/pagination.rb
RSpec.shared_examples 'a paginated endpoint' do
  it 'includes pagination metadata' do
    make_request
    expect(response.parsed_body).to have_key('meta')
    expect(response.parsed_body['meta']).to include('total', 'page', 'per_page')
  end
end

# Usage in specs
RSpec.describe 'GET /api/v1/users' do
  it_behaves_like 'an authenticated endpoint'
  it_behaves_like 'a paginated endpoint'
end
```

### Shared Contexts

Use shared contexts for common setup:

```ruby
# spec/support/shared_contexts/authenticated_user.rb
RSpec.shared_context 'with authenticated user' do
  let(:current_user) { create(:user) }
  let(:auth_headers) { { 'Authorization' => "Bearer #{generate_token(current_user)}" } }
end

# Usage
RSpec.describe 'GET /api/v1/profile' do
  include_context 'with authenticated user'

  it 'returns the user profile' do
    get api_v1_profile_path, headers: auth_headers
    expect(response).to have_http_status(:ok)
  end
end
```

## Matchers

Use readable, specific matchers.

```ruby
# Equality
expect(actual).to eq(expected)           # value equality
expect(actual).to eql(expected)          # type + value equality
expect(actual).to equal(expected)        # object identity (same object)
expect(actual).to be(expected)           # same as equal

# Truthiness
expect(actual).to be true
expect(actual).to be false
expect(actual).to be_truthy
expect(actual).to be_falsey
expect(actual).to be_nil

# Comparisons
expect(actual).to be > 5
expect(actual).to be_between(1, 10).inclusive

# Collections
expect(array).to include(item)
expect(array).to contain_exactly(a, b, c)  # order doesn't matter
expect(array).to match_array([a, b, c])     # same as contain_exactly
expect(array).to have_attributes(name: 'Alice')
expect(hash).to include(key: value)
expect(array).to all(be > 0)
expect(array).to be_empty

# Strings
expect(string).to match(/regex/)
expect(string).to start_with('prefix')
expect(string).to end_with('suffix')
expect(string).to include('substring')

# Changes
expect { action }.to change(object, :attribute).from(old).to(new)
expect { action }.to change(object, :attribute).by(1)
expect { action }.to change { Model.count }.by(1)
expect { action }.not_to change(object, :attribute)

# Errors
expect { action }.to raise_error(SomeError)
expect { action }.to raise_error(SomeError, 'specific message')
expect { action }.to raise_error(SomeError, /partial message/)
expect { action }.not_to raise_error

# Types
expect(actual).to be_a(String)
expect(actual).to be_an(Integer)
expect(actual).to be_an_instance_of(User)

# Predicate matchers (auto-generated from methods ending in ?)
expect(user).to be_admin          # calls user.admin?
expect(user).to be_valid          # calls user.valid?
expect(list).to be_empty          # calls list.empty?

# Compound matchers
expect(string).to start_with('foo').and end_with('bar')
expect(number).to be > 0 .or be_nil

# Response matchers (Rails)
expect(response).to have_http_status(:ok)
expect(response).to have_http_status(200)
expect(response).to redirect_to(root_path)
```

## Shoulda Matchers

Use shoulda-matchers for concise model validation specs:

```ruby
# spec/models/user_spec.rb
RSpec.describe User do
  # Validations
  it { is_expected.to validate_presence_of(:email) }
  it { is_expected.to validate_uniqueness_of(:email).case_insensitive }
  it { is_expected.to validate_length_of(:name).is_at_most(100) }
  it { is_expected.to validate_inclusion_of(:role).in_array(%w[admin user guest]) }
  it { is_expected.to validate_numericality_of(:age).is_greater_than(0) }
  it { is_expected.to allow_value('user@example.com').for(:email) }
  it { is_expected.not_to allow_value('invalid').for(:email) }

  # Associations
  it { is_expected.to belong_to(:organization) }
  it { is_expected.to have_many(:posts).dependent(:destroy) }
  it { is_expected.to have_many(:comments).through(:posts) }
  it { is_expected.to have_one(:profile) }
  it { is_expected.to have_and_belong_to_many(:tags) }

  # Callbacks
  it { is_expected.to callback(:normalize_email).before(:save) }

  # Database columns
  it { is_expected.to have_db_column(:email).of_type(:string).with_options(null: false) }
  it { is_expected.to have_db_index(:email).unique }

  # Enums
  it { is_expected.to define_enum_for(:status).with_values(active: 0, inactive: 1, archived: 2) }

  # Serialization
  it { is_expected.to serialize(:preferences).as(Hash) }

  # ActiveModel
  it { is_expected.to accept_nested_attributes_for(:profile) }
end
```

Configure shoulda-matchers:

```ruby
# spec/support/shoulda_matchers.rb
Shoulda::Matchers.configure do |config|
  config.integrate do |with|
    with.test_framework :rspec
    with.library :rails
  end
end
```

## Test Organization

### Directory Structure

```
spec/
  factories/           # FactoryBot factories
    users.rb
    posts.rb
  fixtures/
    files/             # File attachments for tests
      avatar.png
  models/              # Unit tests for ActiveRecord models
    user_spec.rb
    post_spec.rb
  requests/            # API/HTTP endpoint tests (replaces controller specs)
    api/v1/
      users_spec.rb
      posts_spec.rb
  services/            # Service object tests
    user_registration_spec.rb
    payment_processor_spec.rb
  jobs/                # Background job tests
    send_email_job_spec.rb
  mailers/             # Mailer tests
    user_mailer_spec.rb
  system/              # Full browser tests with Capybara (replaces feature specs)
    user_signs_in_spec.rb
    admin_manages_posts_spec.rb
  support/             # Helpers, shared examples, shared contexts, config
    shared_examples/
      api_authentication.rb
      pagination.rb
    shared_contexts/
      authenticated_user.rb
    helpers/
      json_helpers.rb
      auth_helpers.rb
    factory_bot.rb
    shoulda_matchers.rb
    webmock.rb
    vcr.rb
    capybara.rb
  rails_helper.rb      # Rails-specific RSpec config (loads Rails)
  spec_helper.rb       # Pure RSpec config (no Rails)
```

### When to Use Each Spec Type

| Spec Type | Location | Purpose | Speed |
|-----------|----------|---------|-------|
| Model | `spec/models/` | Validations, scopes, instance methods, class methods | Fast |
| Request | `spec/requests/` | API endpoint behavior, HTTP status, response body | Medium |
| Service | `spec/services/` | Service object logic, orchestration | Fast-Medium |
| Job | `spec/jobs/` | Job enqueuing, job execution behavior | Fast |
| Mailer | `spec/mailers/` | Email content, recipients, subject | Fast |
| System | `spec/system/` | User flows through the browser (Capybara) | Slow |

## Request Specs (API Testing)

Request specs replace controller specs. Test the full middleware stack.

```ruby
# spec/requests/api/v1/users_spec.rb
RSpec.describe 'Users API', type: :request do
  let(:user) { create(:user) }
  let(:auth_headers) { auth_headers_for(user) }

  describe 'GET /api/v1/users' do
    let!(:users) { create_list(:user, 3) }

    it 'returns all users' do
      get '/api/v1/users', headers: auth_headers
      expect(response).to have_http_status(:ok)
      expect(response.parsed_body.size).to eq(4) # 3 + current_user
    end

    context 'with pagination params' do
      it 'returns paginated results' do
        get '/api/v1/users', params: { page: 1, per_page: 2 }, headers: auth_headers
        expect(response).to have_http_status(:ok)
        expect(response.parsed_body.size).to eq(2)
      end
    end
  end

  describe 'POST /api/v1/users' do
    let(:valid_params) do
      { user: { name: 'Bob', email: 'bob@example.com', password: 'password123' } }
    end

    let(:invalid_params) do
      { user: { name: '', email: 'invalid' } }
    end

    context 'with valid params' do
      it 'creates a user', :aggregate_failures do
        expect {
          post '/api/v1/users', params: valid_params, headers: auth_headers
        }.to change(User, :count).by(1)

        expect(response).to have_http_status(:created)
        expect(response.parsed_body['name']).to eq('Bob')
      end
    end

    context 'with invalid params' do
      it 'returns validation errors' do
        post '/api/v1/users', params: invalid_params, headers: auth_headers
        expect(response).to have_http_status(:unprocessable_entity)
        expect(response.parsed_body['errors']).to be_present
      end
    end
  end

  describe 'DELETE /api/v1/users/:id' do
    context 'when user exists' do
      it 'deletes the user' do
        target = create(:user)
        expect {
          delete "/api/v1/users/#{target.id}", headers: auth_headers
        }.to change(User, :count).by(-1)

        expect(response).to have_http_status(:no_content)
      end
    end

    context 'when user does not exist' do
      it 'returns not found' do
        delete '/api/v1/users/nonexistent', headers: auth_headers
        expect(response).to have_http_status(:not_found)
      end
    end
  end
end
```

### JSON Response Helpers

```ruby
# spec/support/helpers/json_helpers.rb
module JsonHelpers
  def json_response
    response.parsed_body
  end

  def json_data
    json_response['data']
  end

  def json_errors
    json_response['errors']
  end
end

RSpec.configure do |config|
  config.include JsonHelpers, type: :request
end
```

## Model Specs

```ruby
# spec/models/user_spec.rb
RSpec.describe User do
  describe 'validations' do
    it { is_expected.to validate_presence_of(:email) }
    it { is_expected.to validate_uniqueness_of(:email).case_insensitive }
  end

  describe 'associations' do
    it { is_expected.to have_many(:posts).dependent(:destroy) }
    it { is_expected.to belong_to(:organization).optional }
  end

  describe 'scopes' do
    describe '.active' do
      let!(:active) { create(:user, active: true) }
      let!(:inactive) { create(:user, active: false) }

      it 'returns only active users' do
        expect(described_class.active).to contain_exactly(active)
      end
    end
  end

  describe '#full_name' do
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

  describe '#deactivate!' do
    subject(:user) { create(:user, active: true) }

    it 'sets active to false' do
      expect { user.deactivate! }.to change(user, :active).from(true).to(false)
    end

    it 'records the deactivation timestamp' do
      freeze_time do
        user.deactivate!
        expect(user.deactivated_at).to eq(Time.current)
      end
    end
  end
end
```

## Service Object Specs

```ruby
# spec/services/user_registration_spec.rb
RSpec.describe UserRegistration do
  subject(:service) { described_class.new(params) }

  let(:params) do
    { name: 'Alice', email: 'alice@example.com', password: 'password123' }
  end

  describe '#call' do
    context 'with valid params' do
      it 'creates a user' do
        expect { service.call }.to change(User, :count).by(1)
      end

      it 'sends a welcome email' do
        expect { service.call }
          .to have_enqueued_mail(UserMailer, :welcome)
      end

      it 'returns a success result' do
        result = service.call
        expect(result).to be_success
        expect(result.user).to be_persisted
      end
    end

    context 'with duplicate email' do
      before { create(:user, email: 'alice@example.com') }

      it 'does not create a user' do
        expect { service.call }.not_to change(User, :count)
      end

      it 'returns a failure result' do
        result = service.call
        expect(result).to be_failure
        expect(result.errors).to include('Email has already been taken')
      end
    end
  end
end
```

## System Specs (Browser Testing with Capybara)

System specs replace feature specs. They run a real browser.

```ruby
# spec/system/user_signs_in_spec.rb
RSpec.describe 'User signs in', type: :system do
  let(:user) { create(:user, password: 'password123') }

  before { driven_by(:rack_test) }  # or :selenium_chrome_headless for JS

  it 'with valid credentials' do
    visit new_session_path
    fill_in 'Email', with: user.email
    fill_in 'Password', with: 'password123'
    click_button 'Sign in'

    expect(page).to have_text('Welcome back')
    expect(page).to have_current_path(dashboard_path)
  end

  context 'with invalid credentials' do
    it 'shows an error message' do
      visit new_session_path
      fill_in 'Email', with: user.email
      fill_in 'Password', with: 'wrong'
      click_button 'Sign in'

      expect(page).to have_text('Invalid email or password')
    end
  end
end
```

### Capybara Configuration

```ruby
# spec/support/capybara.rb
RSpec.configure do |config|
  config.before(:each, type: :system) do
    driven_by :rack_test
  end

  config.before(:each, type: :system, js: true) do
    driven_by :selenium_chrome_headless
  end
end
```

## Background Job Specs

### ActiveJob Testing

```ruby
# spec/jobs/send_welcome_email_job_spec.rb
RSpec.describe SendWelcomeEmailJob, type: :job do
  let(:user) { create(:user) }

  describe '#perform' do
    it 'sends a welcome email' do
      expect { described_class.perform_now(user.id) }
        .to change { ActionMailer::Base.deliveries.count }.by(1)
    end

    context 'when user does not exist' do
      it 'does not raise' do
        expect { described_class.perform_now(-1) }.not_to raise_error
      end
    end
  end

  describe 'enqueuing' do
    it 'enqueues the job' do
      expect {
        described_class.perform_later(user.id)
      }.to have_enqueued_job(described_class).with(user.id)
    end

    it 'enqueues on the correct queue' do
      expect {
        described_class.perform_later(user.id)
      }.to have_enqueued_job.on_queue('mailers')
    end
  end
end
```

### Sidekiq Testing (if using Sidekiq directly)

```ruby
require 'sidekiq/testing'

RSpec.describe HardWorker, type: :job do
  before { Sidekiq::Testing.fake! }

  it 'enqueues a job' do
    expect {
      described_class.perform_async('arg1')
    }.to change(described_class.jobs, :size).by(1)
  end

  it 'executes the job' do
    described_class.perform_async('arg1')
    described_class.drain
    # assert side effects
  end
end
```

## Mailer Specs

```ruby
# spec/mailers/user_mailer_spec.rb
RSpec.describe UserMailer do
  describe '#welcome' do
    let(:user) { create(:user) }
    let(:mail) { described_class.welcome(user) }

    it 'renders the subject' do
      expect(mail.subject).to eq('Welcome to Our App')
    end

    it 'sends to the user email' do
      expect(mail.to).to eq([user.email])
    end

    it 'sends from the correct address' do
      expect(mail.from).to eq(['noreply@example.com'])
    end

    it 'includes the user name in the body' do
      expect(mail.body.encoded).to include(user.name)
    end

    # Testing with deliver_later
    it 'enqueues the email' do
      expect {
        described_class.with(user: user).welcome.deliver_later
      }.to have_enqueued_mail(described_class, :welcome)
    end
  end
end
```

## Time-Dependent Tests

Use `travel_to` or `freeze_time` for deterministic time testing.

```ruby
# freeze_time -- freezes Time.current at this exact moment
it 'records the creation timestamp' do
  freeze_time do
    user = create(:user)
    expect(user.created_at).to eq(Time.current)
  end
end

# travel_to -- set a specific time
it 'expires after 30 days' do
  user = nil
  travel_to(30.days.ago) { user = create(:user, :with_trial) }
  expect(user.trial_expired?).to be true
end

# travel -- advance time by duration
it 'sends a reminder after 7 days' do
  create(:subscription)
  travel 7.days
  expect { ReminderService.run }.to have_enqueued_mail(ReminderMailer, :weekly)
end
```

**Important:** `travel_to` and `freeze_time` are built into ActiveSupport::Testing::TimeHelpers. Include them in your RSpec config:

```ruby
# spec/rails_helper.rb
RSpec.configure do |config|
  config.include ActiveSupport::Testing::TimeHelpers
end
```

## Stubbing HTTP Requests

### WebMock

```ruby
# spec/support/webmock.rb
require 'webmock/rspec'

# Disable all real HTTP connections in tests
WebMock.disable_net_connect!(allow_localhost: true)
```

```ruby
# In specs
context 'when external API returns unauthorized' do
  before do
    stub_request(:get, 'https://api.example.com/users')
      .to_return(status: 401, body: '{"error": "Unauthorized"}', headers: { 'Content-Type' => 'application/json' })
  end

  it 'raises an authentication error' do
    expect { client.fetch_users }.to raise_error(AuthenticationError)
  end
end

context 'when external API times out' do
  before do
    stub_request(:get, 'https://api.example.com/users').to_timeout
  end

  it 'handles the timeout gracefully' do
    expect { client.fetch_users }.to raise_error(TimeoutError)
  end
end
```

### VCR

VCR records real HTTP interactions and replays them.

```ruby
# spec/support/vcr.rb
require 'vcr'

VCR.configure do |config|
  config.cassette_library_dir = 'spec/fixtures/vcr_cassettes'
  config.hook_into :webmock
  config.configure_rspec_metadata!

  # Filter sensitive data
  config.filter_sensitive_data('<API_KEY>') { ENV.fetch('API_KEY', nil) }
  config.filter_sensitive_data('<AUTH_TOKEN>') { ENV.fetch('AUTH_TOKEN', nil) }

  config.default_cassette_options = {
    record: :new_episodes,
    match_requests_on: %i[method uri body]
  }
end
```

```ruby
# In specs -- auto-names cassette from spec description
it 'fetches user data', :vcr do
  result = ExternalApi.fetch_user(123)
  expect(result.name).to eq('Alice')
end

# Or explicit cassette name
it 'fetches user data' do
  VCR.use_cassette('external_api/fetch_user') do
    result = ExternalApi.fetch_user(123)
    expect(result.name).to eq('Alice')
  end
end
```

## Metadata Tags

Use metadata to organize and filter specs.

```ruby
# Tag slow specs
it 'processes large dataset', :slow do
  # ...
end

# Tag specs requiring external services
describe 'Stripe integration', :external do
  # ...
end

# Focus on a specific spec during development
it 'does something', :focus do
  # ...
end
```

### RSpec Configuration for Tags

```ruby
# spec/spec_helper.rb
RSpec.configure do |config|
  # Run only focused specs (if any exist)
  config.filter_run_when_matching :focus

  # Exclude slow specs by default
  config.filter_run_excluding :slow unless ENV['RUN_SLOW']

  # Exclude external service specs unless opted in
  config.filter_run_excluding :external unless ENV['RUN_EXTERNAL']
end
```

### Running with Tags

```bash
rspec --tag focus            # only focused specs
rspec --tag ~slow            # exclude slow specs
rspec --tag type:request     # only request specs
rspec --tag ~external        # exclude external specs
RUN_SLOW=1 rspec             # include slow specs
```

## SimpleCov (Code Coverage)

SimpleCov MUST be required as the very first thing in `spec_helper.rb`, before any other require.

```ruby
# spec/spec_helper.rb -- FIRST LINES, before anything else
require 'simplecov'

SimpleCov.start 'rails' do
  add_filter '/vendor/'
  add_filter '/spec/'
  add_filter '/test/'

  add_group 'Services',    'app/services'
  add_group 'Serializers', 'app/serializers'
  add_group 'Jobs',        'app/jobs'
  add_group 'Mailers',     'app/mailers'

  minimum_coverage 85          # CI fails below this
  refuse_coverage_drop         # never allow coverage to decrease
end
```

View the report: `open coverage/index.html`

## RSpec Configuration Reference

### spec_helper.rb (Pure RSpec, no Rails)

```ruby
RSpec.configure do |config|
  config.expect_with :rspec do |expectations|
    expectations.syntax = :expect
    expectations.include_chain_clauses_in_custom_matcher_descriptions = true
  end

  config.mock_with :rspec do |mocks|
    mocks.verify_partial_doubles = true
  end

  config.shared_context_metadata_behavior = :apply_to_host_groups
  config.filter_run_when_matching :focus
  config.disable_monkey_patching!
  config.warnings = true
  config.order = :random
  Kernel.srand config.seed

  config.define_derived_metadata do |metadata|
    metadata[:aggregate_failures] = true unless metadata.key?(:aggregate_failures)
  end

  # Profile the 10 slowest examples
  config.profile_examples = 10 if ENV['RSPEC_PROFILE']
end
```

### rails_helper.rb (Rails-Specific)

```ruby
require 'spec_helper'
ENV['RAILS_ENV'] ||= 'test'
require_relative '../config/environment'

abort('The Rails environment is running in production mode!') if Rails.env.production?

require 'rspec/rails'

# Auto-require all files in spec/support
Dir[Rails.root.join('spec/support/**/*.rb')].each { |f| require f }

begin
  ActiveRecord::Migration.maintain_test_schema!
rescue ActiveRecord::PendingMigrationError => e
  abort e.to_s.strip
end

RSpec.configure do |config|
  config.fixture_paths = [Rails.root.join('spec/fixtures')]
  config.use_transactional_fixtures = true
  config.infer_spec_type_from_file_location!
  config.filter_rails_from_backtrace!

  # Include helpers
  config.include FactoryBot::Syntax::Methods
  config.include ActiveSupport::Testing::TimeHelpers
  config.include Devise::Test::IntegrationHelpers, type: :request # if using Devise
  config.include Devise::Test::IntegrationHelpers, type: :system  # if using Devise
end
```

### .rspec File

```
--require spec_helper
--format documentation
--color
--order random
```

### .rspec-local File (gitignored, personal overrides)

```
--tag ~slow
--profile 5
--fail-fast
```

## Profiling and Performance

### Identify Slow Specs

```bash
rspec --profile 10               # show 10 slowest examples
rspec --profile 20 --format doc  # show 20 slowest with documentation format
```

### Speed Up Your Test Suite

1. **Use `build_stubbed` instead of `create`** when you don't need the database
2. **Use `before(:all)` sparingly** for expensive setup shared across examples (but be careful with state leakage)
3. **Avoid unnecessary `let!`** -- use lazy `let` unless records must exist before the test
4. **Use `transactional_fixtures`** (default in Rails) -- rolls back DB after each test
5. **Mock external HTTP calls** with WebMock/VCR
6. **Don't load Rails when you don't need it** -- pure Ruby classes can use `spec_helper` only
7. **Use Spring or Bootsnap** for faster boot times
8. **Run specs in parallel** with `parallel_tests` gem

```ruby
# Only require rails_helper when needed
# spec/lib/my_pure_ruby_class_spec.rb
require 'spec_helper'  # NOT rails_helper
require 'my_pure_ruby_class'

RSpec.describe MyPureRubyClass do
  # Fast! No Rails boot.
end
```

## Custom Matchers

Write custom matchers for domain-specific assertions:

```ruby
# spec/support/matchers/json_matchers.rb
RSpec::Matchers.define :have_json_body_including do |expected|
  match do |response|
    body = response.parsed_body
    expected.all? { |key, value| body[key.to_s] == value }
  end

  failure_message do |response|
    "expected response body to include #{expected}, got #{response.parsed_body}"
  end
end

# Usage
expect(response).to have_json_body_including(name: 'Alice', email: 'alice@example.com')
```

## Database Cleaner (When Transactional Fixtures Aren't Enough)

Only needed for system specs with JS or specs using multiple database connections:

```ruby
# spec/support/database_cleaner.rb
RSpec.configure do |config|
  config.before(:suite) do
    DatabaseCleaner.clean_with(:truncation)
  end

  config.before(:each) do
    DatabaseCleaner.strategy = :transaction
  end

  config.before(:each, type: :system) do
    DatabaseCleaner.strategy = :truncation
  end

  config.before(:each) do
    DatabaseCleaner.start
  end

  config.after(:each) do
    DatabaseCleaner.clean
  end
end
```

## Common Mistakes and Fixes

| Mistake | Fix |
|---------|-----|
| Using `should` syntax | Use `expect().to` or `is_expected.to` |
| Instance variables with `@` in `before` | Use `let` / `let!` |
| Testing private methods directly | Test through public interface |
| Over-mocking internal logic | Mock only external boundaries |
| Creating more data than needed | Use minimal factory setup, `build_stubbed` |
| Not testing edge cases | Test valid + invalid + boundary for every input |
| Using fixtures instead of factories | Use FactoryBot factories |
| Spec descriptions starting with "should" | Use present tense: "returns", "creates", "raises" |
| Controller specs for new code | Use request specs |
| Feature specs for new code | Use system specs |
| Coupling tests to implementation | Test observable behavior, not internal state |
| Flaky specs from time dependencies | Use `travel_to` / `freeze_time` |
| Flaky specs from random ordering | Ensure each spec is independent |
| Missing `let!` for query-scoped records | Use `let!` when records must exist before action |
| N+1 in factories | Avoid deep association chains; pass objects explicitly |

## Quick Reference

```bash
# Running specs
bundle exec rspec                          # all specs
bundle exec rspec spec/models/             # all model specs
bundle exec rspec spec/models/user_spec.rb # single file
bundle exec rspec spec/models/user_spec.rb:42  # single line
bundle exec rspec --tag focus              # focused specs only
bundle exec rspec --tag ~slow              # exclude slow specs
bundle exec rspec --format documentation   # verbose output
bundle exec rspec --profile 10             # show 10 slowest
bundle exec rspec --fail-fast              # stop on first failure
bundle exec rspec --only-failures          # re-run failures
bundle exec rspec --seed 12345             # specific random order
bundle exec rspec --bisect                 # find minimal failing set
```
