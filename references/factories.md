# FactoryBot Patterns and Best Practices

## Basic Factory Definition

```ruby
# spec/factories/users.rb
FactoryBot.define do
  factory :user do
    name { 'Alice' }
    sequence(:email) { |n| "user#{n}@example.com" }
    password { 'password123' }
    confirmed_at { Time.current }
    role { :user }
  end
end
```

## Sequences

```ruby
sequence(:email) { |n| "user#{n}@example.com" }
sequence(:slug) { |n| "item-#{n}" }
sequence(:username) { |n| "user_#{n}" }
sequence(:phone) { |n| "+1555000#{n.to_s.rjust(4, '0')}" }
```

## Traits

```ruby
factory :user do
  name { 'Alice' }
  sequence(:email) { |n| "user#{n}@example.com" }

  trait :admin do
    role { :admin }
  end

  trait :unconfirmed do
    confirmed_at { nil }
  end

  trait :inactive do
    active { false }
    deactivated_at { 1.day.ago }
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

  trait :with_posts do
    transient do
      posts_count { 3 }
    end

    after(:create) do |user, evaluator|
      create_list(:post, evaluator.posts_count, author: user)
    end
  end
end

# Usage
create(:user, :admin)
create(:user, :admin, :with_avatar)
create(:user, :inactive, :with_posts, posts_count: 5)
```

## Transient Attributes

```ruby
factory :user do
  transient do
    posts_count { 0 }
    upcased_name { false }
  end

  name { 'Alice' }

  after(:build) do |user, evaluator|
    user.name = user.name.upcase if evaluator.upcased_name
  end

  after(:create) do |user, evaluator|
    create_list(:post, evaluator.posts_count, author: user)
  end
end

# Usage
user = create(:user, posts_count: 5)
user = create(:user, upcased_name: true)
```

## Associations

```ruby
factory :post do
  title { 'My Post' }
  body { 'Lorem ipsum...' }

  # Implicit association (creates a user each time)
  association :author, factory: :user

  # Or explicit
  author { association :user, :admin }
end

# Better: pass association explicitly in tests to control it
let(:user) { create(:user) }
let(:post) { create(:post, author: user) }
```

## Factory Inheritance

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

## Callbacks

```ruby
factory :user do
  after(:build) do |user|
    user.name = user.name.titleize
  end

  after(:create) do |user|
    user.create_profile!(bio: 'Default bio')
  end

  before(:create) do |user|
    user.slug = user.name.parameterize
  end
end
```

## Creation Methods

```ruby
# create — saves to database (slowest, use for integration)
user = create(:user)
user.persisted?  # => true

# build — in-memory only (faster, no DB write)
user = build(:user)
user.persisted?  # => false

# build_stubbed — fastest, stubs persistence methods
# Assigns a fake ID, stubs persisted? => true, never touches DB
user = build_stubbed(:user)
user.persisted?  # => true
user.id          # => 1001 (auto-assigned)

# create_list — multiple records
users = create_list(:user, 3)
users = create_list(:user, 3, :admin)

# build_list — multiple in-memory
users = build_list(:user, 3)

# build_stubbed_list
users = build_stubbed_list(:user, 3)

# create_list with block for per-instance customization
users = create_list(:user, 5) do |user, i|
  user.update!(name: "User #{i}")
end
```

## Best Practices

### 1. Minimal Base Factories

Only include required attributes in the base factory. Use traits for variations.

```ruby
# good — minimal base
factory :user do
  sequence(:email) { |n| "user#{n}@example.com" }
  password { 'password123' }
end

# bad — too many optional attributes in base
factory :user do
  sequence(:email) { |n| "user#{n}@example.com" }
  password { 'password123' }
  name { 'Alice' }
  bio { 'Some bio' }
  avatar { 'avatar.png' }
  role { :admin }
end
```

### 2. Use Sequences for Uniqueness

```ruby
sequence(:email) { |n| "user#{n}@example.com" }
sequence(:slug) { |n| "item-#{n}" }
```

### 3. Avoid Deep Association Chains

Associations create additional DB records. Pass them explicitly.

```ruby
# bad — creates unnecessary records
factory :comment do
  association :post  # creates a post AND its author
end

# good — explicit in test
let(:user) { create(:user) }
let(:post) { create(:post, author: user) }
let(:comment) { create(:comment, post: post, author: user) }
```

### 4. Prefer build/build_stubbed Over create

```ruby
# Unit tests that don't need the database
describe '#full_name' do
  subject(:user) { build(:user, first_name: 'Alice', last_name: 'Smith') }

  it 'combines names' do
    expect(user.full_name).to eq('Alice Smith')
  end
end

# build_stubbed for even faster specs
describe '#admin?' do
  subject(:user) { build_stubbed(:user, :admin) }

  it { is_expected.to be_admin }
end
```

### 5. Use described_class in Specs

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

### 6. Lint Factories

Add to your CI to catch invalid factories early.

```ruby
# spec/factories_spec.rb or in spec_helper
RSpec.describe 'FactoryBot' do
  it 'has valid factories' do
    FactoryBot.lint(traits: true)
  end
end
```

## FactoryBot Configuration

```ruby
# spec/support/factory_bot.rb
RSpec.configure do |config|
  config.include FactoryBot::Syntax::Methods
end

# This lets you write:
create(:user)      # instead of FactoryBot.create(:user)
build(:user)       # instead of FactoryBot.build(:user)
build_stubbed(:user)  # instead of FactoryBot.build_stubbed(:user)
```
