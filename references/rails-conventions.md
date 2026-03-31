# Rails Conventions Reference

Comprehensive Rails conventions based on [rails.rubystyle.guide](https://rails.rubystyle.guide/).

## Configuration

```ruby
# Keep initialization code in config/initializers/
# Separate file per gem: carrierwave.rb, devise.rb, etc.
# Load defaults matching your Rails version
config.load_defaults 7.1

# Use environment variables for environment-specific config
# Avoid creating extra environments beyond dev/test/prod
# Keep additional config in YAML under config/
```

## Routing

```ruby
# RESTful resources with member/collection actions
resources :subscriptions do
  get 'unsubscribe', on: :member
end

resources :photos do
  get 'search', on: :collection
end

# Multiple member/collection routes use block syntax
resources :subscriptions do
  member do
    get 'unsubscribe'
    post 'renew'
  end
end

# Nested routes (max 1 level deep)
resources :posts do
  resources :comments
end

# Shallow routes for deeper nesting
resources :posts, shallow: true do
  resources :comments do
    resources :reactions
  end
end

# Namespaced routes
namespace :admin do
  resources :products
end

# NEVER use wild controller routes
# bad
match ':controller(/:action(/:id(.:format)))'

# Don't use match without :via
# good
get '/users', to: 'users#index'
match '/search', to: 'search#index', via: [:get, :post]
```

## Controllers

```ruby
# Skinny controllers — one method per action ideally
class UsersController < ApplicationController
  before_action :authenticate_user!, only: [:edit, :update]

  def index
    @users = User.active.order(:name)
  end

  def create
    @user = User.new(user_params)
    if @user.save
      redirect_to @user, notice: 'User created.'
    else
      render :new, status: :unprocessable_entity
    end
  end

  private

  def user_params
    params.require(:user).permit(:name, :email, :role)
  end
end

# Symbol status codes over numeric
render status: :ok               # not 200
render status: :created          # not 201
render status: :not_found        # not 404
render status: :unprocessable_entity  # not 422
render status: :forbidden        # not 403

# Prefer templates over inline rendering
# bad
render inline: "<%= user.name %>"
# good
render :show

# Plain text rendering
render plain: 'OK'

# Lexically scoped action filters
class UsersController < ApplicationController
  before_action :require_login, only: :export

  def export  # filter target is in same file
  end
end
```

## Models: ActiveRecord

### Macro Ordering

```ruby
class User < ApplicationRecord
  # 1. Default scope (if any)
  default_scope { where(active: true) }

  # 2. Constants
  ROLES = %w[admin user guest].freeze

  # 3. Attribute macros
  attr_accessor :skip_validation

  # 4. Enums (hash syntax with explicit values)
  enum :role, { admin: 0, user: 1, guest: 2 }
  enum :status, { active: 0, inactive: 1, archived: 2 }

  # 5. Associations
  belongs_to :organization
  has_many :posts, dependent: :destroy
  has_many :comments, through: :posts
  has_one :profile, dependent: :destroy

  # 6. Validations (new-style)
  validates :email, presence: true, uniqueness: { case_sensitive: false }
  validates :name, length: { maximum: 100 }
  validates :role, inclusion: { in: ROLES }

  # 7. Callbacks (in execution order)
  before_validation :normalize_email
  before_save :update_slug
  after_create :send_welcome_email

  # 8. Scopes
  scope :active, -> { where(active: true) }
  scope :admins, -> { where(role: :admin) }
  scope :recent, -> { order(created_at: :desc) }

  # 9. Class methods
  def self.search(query)
    where('name ILIKE :q OR email ILIKE :q', q: "%#{query}%")
  end

  # 10. Instance methods
  def full_name
    "#{first_name} #{last_name}".strip
  end

  private

  def normalize_email
    self.email = email&.downcase&.strip
  end
end
```

### Associations

```ruby
# has_many :through over has_and_belongs_to_many
has_many :memberships
has_many :groups, through: :memberships

# ALWAYS specify dependent option
has_many :posts, dependent: :destroy
has_one :profile, dependent: :destroy

# before_destroy with prepend: true
has_many :roles, dependent: :destroy
before_destroy :ensure_deletable, prepend: true
```

### Validations

```ruby
# New-style validations (not validates_presence_of)
validates :email, presence: true, uniqueness: true
validates :name, length: { maximum: 100 }
validates :age, numericality: { greater_than: 0 }
validates :role, inclusion: { in: %w[admin user] }

# One validation per attribute for readability
validates :email, presence: true, uniqueness: { case_sensitive: false }
validates :password, presence: true, length: { minimum: 8 }

# Custom validation methods with descriptive names
validate :expiration_date_cannot_be_in_the_past
validate :discount_cannot_exceed_total

# Custom validators in app/validators/
class EmailValidator < ActiveModel::EachValidator
  def validate_each(record, attribute, value)
    unless value =~ /\A[^@\s]+@[^@\s]+\z/
      record.errors.add(attribute, options[:message] || 'is not a valid email')
    end
  end
end
```

### Queries

```ruby
# NEVER interpolate — use parameterized queries
# bad
User.where("name = '#{name}'")

# good — hash conditions (preferred)
User.where(name: name)
User.where.not(status: :archived)

# good — positional placeholders
User.where('age > ?', 18)

# good — named placeholders (for 2+ params)
User.where('age > :min AND age < :max', min: 18, max: 65)

# Range syntax (Rails 6+)
User.where(created_at: 7.days.ago..)     # >= 7 days ago
User.where(created_at: ..7.days.ago)     # <= 7 days ago
User.where(created_at: 30.days.ago..7.days.ago)  # between

# Missing associations (Rails 6.1+)
Post.where.missing(:author)

# Efficient data access
User.pluck(:email)              # array of emails
User.pick(:name)                # single value
User.ids                        # array of IDs
User.exists?(email: email)      # boolean check

# Batch processing
User.find_each(batch_size: 500) do |user|
  user.send_notification
end

# Order with symbols, not strings
User.order(created_at: :desc)   # not 'created_at DESC'
User.order(:name, created_at: :desc)

# find for primary key (raises RecordNotFound)
User.find(id)

# find_by for attribute lookup (returns nil)
User.find_by(email: email)

# Squished heredocs for complex SQL
User.find_by_sql(<<~SQL.squish)
  SELECT users.id, accounts.plan
  FROM users
  INNER JOIN accounts ON accounts.user_id = users.id
  WHERE accounts.active = true
SQL

# size over count or length
users.size  # smart: uses COUNT if not loaded, .length if loaded

# Avoid redundant all
# bad
User.all.order(:name)
# good
User.order(:name)
```

### Save and Persistence

```ruby
# Use bang methods when failure is unexpected
user.save!
user.create!(name: 'Alice')
user.update!(role: :admin)

# Handle return value otherwise
if user.save
  redirect_to user
else
  render :new
end

# Beware methods that skip validations
# These skip validations:
# update_attribute, update_columns, toggle, touch
# increment!, decrement!, update_all
```

## Migrations

```ruby
# Use change (not up/down) when reversible
class AddEmailToUsers < ActiveRecord::Migration[7.1]
  def change
    add_column :users, :email, :string, null: false
    add_index :users, :email, unique: true
  end
end

# Foreign key constraints
add_reference :posts, :user, foreign_key: true

# 3-state booleans: always add null: false with default
add_column :users, :active, :boolean, null: false, default: true

# Meaningful foreign key names
add_foreign_key :posts, :users, column: :author_id

# Use reversible for non-reversible operations
def change
  reversible do |dir|
    dir.up { execute 'CREATE EXTENSION IF NOT EXISTS hstore' }
    dir.down { execute 'DROP EXTENSION hstore' }
  end
end
```

## Time

```ruby
# ALWAYS use Time.current (respects config.time_zone)
Time.current        # not Time.now
Date.current        # not Date.today
2.hours.ago         # relative time
1.day.from_now

# Use duration methods
3.days.ago
2.weeks.from_now
1.month.ago

# Prefer all_day/all_week/all_month over manual ranges
# bad
where(created_at: date.beginning_of_day..date.end_of_day)
# good
where(created_at: date.all_day)

# Testing with time helpers
travel_to(Time.zone.local(2024, 6, 15)) do
  # Time.current is now June 15, 2024
end

freeze_time do
  # Time.current is frozen
end
```

## Views

```ruby
# Use partials to DRY views
render partial: 'user', collection: @users

# No instance variables in partials — pass as locals
# bad (in partial)
<%= @user.name %>

# good
render partial: 'user', locals: { user: @user }
# or with collection
render partial: 'user', collection: @users

# No complex formatting in views — use helpers or presenters
# bad
<%= "#{user.first_name} #{user.last_name}".titleize %>
# good
<%= user.full_name %>
```

## Mailers

```ruby
# Name mailers with Mailer suffix
class UserMailer < ApplicationMailer
  def welcome(user)
    @user = user
    mail(to: @user.email, subject: 'Welcome!')
  end
end

# Provide both HTML and plain text versions
# app/views/user_mailer/welcome.html.erb
# app/views/user_mailer/welcome.text.erb

# Send emails in background
UserMailer.welcome(user).deliver_later  # not deliver_now

# Test with delivery_method :test
# config/environments/test.rb
config.action_mailer.delivery_method = :test
```

## Bundler

```ruby
# Group gems by environment
group :development, :test do
  gem 'rspec-rails'
  gem 'factory_bot_rails'
end

group :development do
  gem 'rubocop'
end

group :test do
  gem 'shoulda-matchers'
  gem 'webmock'
end

# Commit Gemfile.lock
# Use specific versions for critical gems
gem 'rails', '~> 7.1.0'
gem 'pg', '~> 1.5'
```
