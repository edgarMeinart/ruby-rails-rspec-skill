# RSpec Matchers Reference

## Equality and Identity

```ruby
expect(actual).to eq(expected)          # value equality (==)
expect(actual).to eql(expected)         # type + value equality (eql?)
expect(actual).to equal(expected)       # object identity (equal?)
expect(actual).to be(expected)          # same as equal (same object)
```

## Truthiness

```ruby
expect(actual).to be true              # exact true
expect(actual).to be false             # exact false
expect(actual).to be_truthy            # anything truthy
expect(actual).to be_falsey            # anything falsey (nil or false)
expect(actual).to be_nil               # exactly nil
```

## Comparisons

```ruby
expect(actual).to be > 5
expect(actual).to be >= 5
expect(actual).to be < 10
expect(actual).to be <= 10
expect(actual).to be_between(1, 10).inclusive
expect(actual).to be_between(1, 10).exclusive
expect(actual).to be_within(0.01).of(3.14)
```

## Collections

```ruby
expect(array).to include(item)                    # contains element
expect(array).to include(a, b)                    # contains multiple
expect(array).to contain_exactly(a, b, c)         # exact elements, any order
expect(array).to match_array([a, b, c])            # same as contain_exactly
expect(array).to start_with(first)
expect(array).to end_with(last)
expect(array).to all(be > 0)                       # all elements match
expect(array).to all(be_a(String))
expect(array).to be_empty
expect(array).to have_attributes(length: 3)

# Hash
expect(hash).to include(key: value)
expect(hash).to include(:key)                      # key exists
expect(hash).to include(a: 1, b: 2)               # multiple pairs
expect(hash).to have_key(:name)
expect(hash).to have_value('Alice')
```

## Strings

```ruby
expect(string).to include('substring')
expect(string).to start_with('prefix')
expect(string).to end_with('suffix')
expect(string).to match(/regex/)
expect(string).to match_regex(/pattern/)
expect(string).to eq('exact match')
```

## Changes

```ruby
expect { action }.to change(object, :attribute)
expect { action }.to change(object, :attribute).from(old).to(new)
expect { action }.to change(object, :attribute).by(1)
expect { action }.to change(object, :attribute).by_at_least(1)
expect { action }.to change(object, :attribute).by_at_most(3)
expect { action }.to change { Model.count }.by(1)
expect { action }.not_to change(object, :attribute)

# Compound changes
expect { action }
  .to change(User, :count).by(1)
  .and change(AuditLog, :count).by(1)
```

## Errors and Exceptions

```ruby
expect { action }.to raise_error
expect { action }.to raise_error(SomeError)
expect { action }.to raise_error(SomeError, 'message')
expect { action }.to raise_error(SomeError, /partial/)
expect { action }.to raise_error { |e| expect(e.code).to eq(404) }
expect { action }.not_to raise_error

# Output
expect { print 'hello' }.to output('hello').to_stdout
expect { warn 'oops' }.to output(/oops/).to_stderr
```

## Types

```ruby
expect(actual).to be_a(String)             # is_a?
expect(actual).to be_an(Integer)           # is_a?
expect(actual).to be_an_instance_of(User)  # instance_of?
expect(actual).to be_a_kind_of(Numeric)    # kind_of?
expect(actual).to respond_to(:name)
expect(actual).to respond_to(:name, :email)
```

## Predicate Matchers

Auto-generated from methods ending in `?`:

```ruby
expect(user).to be_valid          # calls user.valid?
expect(user).to be_admin          # calls user.admin?
expect(list).to be_empty          # calls list.empty?
expect(user).to be_active         # calls user.active?
expect(file).to be_readable       # calls file.readable?
expect(hash).to be_frozen         # calls hash.frozen?

# has_* predicates
expect(hash).to have_key(:name)   # calls hash.has_key?(:name)
expect(hash).to have_value(42)    # calls hash.has_value?(42)
```

## Compound Matchers

```ruby
expect(string).to start_with('foo').and end_with('bar')
expect(string).to include('hello').and include('world')
expect(number).to be_positive.or be_zero
expect(value).to be > 0 .and be < 100
```

## HTTP Response Matchers (Rails)

```ruby
expect(response).to have_http_status(:ok)             # 200
expect(response).to have_http_status(:created)        # 201
expect(response).to have_http_status(:no_content)     # 204
expect(response).to have_http_status(:moved_permanently) # 301
expect(response).to have_http_status(:not_found)      # 404
expect(response).to have_http_status(:unprocessable_entity) # 422
expect(response).to have_http_status(:internal_server_error) # 500

expect(response).to redirect_to(root_path)
expect(response).to render_template(:index)
```

## ActiveJob Matchers

```ruby
expect { action }.to have_enqueued_job(SomeJob)
expect { action }.to have_enqueued_job(SomeJob).with(user.id)
expect { action }.to have_enqueued_job.on_queue('default')
expect { action }.to have_enqueued_job.at(1.hour.from_now)

# ActionMailer
expect { action }.to have_enqueued_mail(UserMailer, :welcome)
expect { action }.to have_enqueued_mail(UserMailer, :welcome).with(user)
```

## Shoulda Matchers

### Validations

```ruby
it { is_expected.to validate_presence_of(:name) }
it { is_expected.to validate_uniqueness_of(:email).case_insensitive }
it { is_expected.to validate_length_of(:name).is_at_most(100) }
it { is_expected.to validate_length_of(:password).is_at_least(8) }
it { is_expected.to validate_numericality_of(:age).is_greater_than(0) }
it { is_expected.to validate_inclusion_of(:role).in_array(%w[admin user]) }
it { is_expected.to allow_value('user@example.com').for(:email) }
it { is_expected.not_to allow_value('invalid').for(:email) }
it { is_expected.to validate_confirmation_of(:password) }
it { is_expected.to validate_acceptance_of(:terms) }
```

### Associations

```ruby
it { is_expected.to belong_to(:organization) }
it { is_expected.to belong_to(:organization).optional }
it { is_expected.to belong_to(:author).class_name('User') }
it { is_expected.to have_many(:posts) }
it { is_expected.to have_many(:posts).dependent(:destroy) }
it { is_expected.to have_many(:comments).through(:posts) }
it { is_expected.to have_one(:profile) }
it { is_expected.to have_one(:profile).dependent(:destroy) }
it { is_expected.to have_and_belong_to_many(:tags) }
it { is_expected.to accept_nested_attributes_for(:profile) }
```

### Database

```ruby
it { is_expected.to have_db_column(:email).of_type(:string) }
it { is_expected.to have_db_column(:active).with_options(null: false, default: true) }
it { is_expected.to have_db_index(:email).unique }
it { is_expected.to have_db_index([:user_id, :post_id]) }
```

### Enums and Callbacks

```ruby
it { is_expected.to define_enum_for(:status).with_values(active: 0, inactive: 1) }
it { is_expected.to serialize(:preferences).as(Hash) }
it { is_expected.to callback(:normalize_email).before(:save) }
```

## Custom Matchers

```ruby
RSpec::Matchers.define :be_valid_email do
  match do |actual|
    actual =~ /\A[^@\s]+@[^@\s]+\.[^@\s]+\z/
  end

  failure_message do |actual|
    "expected #{actual.inspect} to be a valid email address"
  end

  failure_message_when_negated do |actual|
    "expected #{actual.inspect} not to be a valid email address"
  end
end

# Usage
expect(user.email).to be_valid_email
```
