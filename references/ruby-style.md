# Ruby Code Style Reference

Comprehensive Ruby style rules based on [rubystyle.guide](https://rubystyle.guide/).

## Source Code Layout

### Indentation and Whitespace

```ruby
# 2-space indentation (soft tabs), never hard tabs
def some_method
  do_something
end

# Spaces around operators, after commas, colons, semicolons
sum = 1 + 2
a, b = 1, 2
{ key: value }

# No spaces after (, [ or before ], )
some(arg).other
[1, 2, 3].size

# Spaces around { and before } in blocks and hash literals
[1, 2, 3].each { |e| puts e }
{ one: 1, two: 2 }

# No space after !
!something

# No space inside range literals
1..3
'a'...'z'
```

### Line Length and Structure

```ruby
# 80-char limit (120 max with team agreement)
# One expression per line
# No semicolons to terminate statements

# Align method call arguments
def send_mail(source)
  Mailer.deliver(
    to: 'bob@example.com',
    from: 'us@example.com',
    subject: 'Important message',
    body: source.text
  )
end

# Trailing dot for multi-line chains (or leading dot — pick one consistently)
one.two.three
  .four
  .five

# No trailing commas in method arguments
some_method(size, count, color)

# Spaces around = in default parameter values
def some_method(arg1 = :default, arg2 = nil, arg3 = [])
end
```

### Empty Lines

```ruby
# Empty lines between methods
def method_one
  # ...
end

def method_two
  # ...
end

# Empty lines after module inclusion
class Foo
  extend SomeModule
  include AnotherModule

  def foo; end
end

# Empty lines around access modifiers
class Foo
  def bar; end

  private

  def baz; end
end

# NO empty lines around method/class/module bodies
class Foo
  def foo
    # no empty line here at start
    do_something
    # no empty line here at end
  end
end
```

## Naming Conventions

```ruby
# snake_case for symbols, methods, variables, file names, directories
user_name = 'Alice'
def calculate_total; end
:some_symbol

# CamelCase for classes and modules
class InvoiceProcessor; end
module Authentication; end

# SCREAMING_SNAKE_CASE for constants
MAX_RETRIES = 3
DEFAULT_TIMEOUT = 30

# Predicate methods end with ?
def valid?; end
def admin?; end
def empty?; end

# Dangerous methods end with ! (paired with safe version)
def save!; end   # raises on failure
def save; end    # returns false on failure

# Prefix unused variables with _
_first, second = [1, 2]
array.each { |_key, value| puts value }

# One class per file, file name matches class (snake_case)
# invoice_processor.rb → class InvoiceProcessor
```

## Flow Control

```ruby
# No for loops — use .each
# bad
for element in array do
  puts element
end

# good
array.each { |element| puts element }

# if/unless as modifiers for single-line bodies
do_something if condition
raise 'Error' unless valid?

# unless for negative conditions, NEVER unless...else
# bad
unless success?
  # fail case
else
  # success case
end

# good
if success?
  # success case
else
  # fail case
end

# Ternary for simple conditionals, no nesting
result = condition ? value_a : value_b

# case over if-elsif when comparing same variable
case status
when :active   then activate
when :inactive then deactivate
else raise "Unknown: #{status}"
end

# No explicit return at method end
def full_name
  "#{first_name} #{last_name}"
end

# No explicit self unless required (assignment, comparison)
def greeting
  "Hello, #{name}"  # not self.name
end

# Guard clauses (early return) over nesting
def compute(thing)
  return unless thing
  return if thing.empty?

  thing.process
end

# No nested conditionals — flatten with guard clauses
# bad
if valid?(data)
  if authorized?(user)
    process(data)
  end
end

# good
return unless valid?(data)
return unless authorized?(user)
process(data)

# Safe assignment in condition
if (value = heavy_computation)
  do_something(value)
end
```

## Exceptions

```ruby
# raise over fail
raise SomeError, 'message'

# Don't specify RuntimeError explicitly
# bad
raise RuntimeError, 'message'
# good
raise 'message'

# Exception class with message in two arguments
# bad
raise SomeError.new('message')
# good
raise SomeError, 'message'

# No return from ensure
# bad
def foo
  return 42
ensure
  return nil  # this silently swallows any exception
end

# Implicit begin in method body
def foo
  do_something
rescue StandardError => e
  handle_error(e)
end

# Don't suppress exceptions
# bad
begin
  do_something
rescue StandardError
  # nothing
end

# Don't use rescue as modifier
# bad
value = do_something rescue nil

# Don't use exceptions for flow control
# bad
begin
  n / d
rescue ZeroDivisionError
  puts 'Cannot divide by zero'
end

# good
if d.zero?
  puts 'Cannot divide by zero'
else
  n / d
end

# Rescue specific exceptions, never bare Exception
# bad
rescue Exception => e  # catches everything

# good
rescue StandardError => e

# Order rescues from specific to general
rescue ActiveRecord::RecordNotFound => e
  handle_not_found(e)
rescue ActiveRecord::RecordInvalid => e
  handle_invalid(e)
rescue StandardError => e
  handle_generic(e)
```

## Strings

```ruby
# Prefer string interpolation over concatenation
# bad
email = user.name + ' <' + user.email + '>'
# good
email = "#{user.name} <#{user.email}>"

# No to_s inside interpolation
"#{user}"  # not "#{user.to_s}"

# Consistent quote style (single or double — pick one)
# common: single quotes for plain strings, double for interpolation
name = 'Alice'
greeting = "Hello, #{name}"

# Heredocs for long strings (squiggly for indented)
query = <<~SQL
  SELECT users.id, accounts.plan
  FROM users
  INNER JOIN accounts ON accounts.user_id = users.id
SQL

# Use sprintf/format for complex formatting
'%<first>s %<last>s' % { first: 'John', last: 'Doe' }
format('%<name>s is %<age>d', name: 'Alice', age: 30)
```

## Collections

```ruby
# Literal syntax for arrays and hashes
arr = []
hash = {}

# %w for word arrays, %i for symbol arrays
words = %w[foo bar baz]
symbols = %i[name email role]

# first/last over [0]/[-1]
arr.first
arr.last

# Symbols as hash keys (not strings)
{ name: 'Alice', age: 30 }

# Shorthand hash values (Ruby 3.1+)
{ name:, email: }  # same as { name: name, email: email }

# map/select/reject/reduce over manual iteration
users.map(&:name)
users.select(&:active?)
total = prices.reduce(0, :+)

# flat_map over map + flatten
# bad
parents.map { |p| p.children }.flatten
# good
parents.flat_map(&:children)

# each_with_object for building hashes
result = items.each_with_object({}) do |item, hash|
  hash[item.id] = item.name
end

# transform_keys / transform_values
hash.transform_keys(&:to_s)
hash.transform_values(&:upcase)

# Hash#fetch for required keys (raises KeyError if missing)
config.fetch(:api_key)
config.fetch(:timeout, 30)  # with default
```

## Blocks, Procs, and Lambdas

```ruby
# Single-line blocks use { }, multi-line use do...end
names = users.map { |u| u.name }

users.each do |user|
  send_notification(user)
  log_activity(user)
end

# Proc shorthand for single-method calls
names = users.map(&:name)

# Stabby lambda syntax
square = ->(x) { x**2 }
greet = -> { puts 'Hello' }

# proc over Proc.new
callback = proc { |x| x * 2 }

# Use &. for proc calls
callback.(42)   # or callback.call(42)
```

## Methods

```ruby
# Short methods (ideally under 10 lines)
# Parentheses for definitions with params, omit for no-params
def greet
  'Hello'
end

def greet(name)
  "Hello, #{name}"
end

# Always parentheses in method calls (except DSLs)
puts 'hello'          # DSL-like is ok
user.save!
Math.sqrt(4)

# Keyword arguments over positional for clarity
def create_user(name:, email:, role: :user)
  # ...
end

# Boolean keyword arguments
def render(partial:, cached: false)
  # ...
end

# Max 3-4 parameters, use options beyond that
# bad
def create(name, email, age, role, department, manager)

# good
def create(name:, email:, age:, role: :user, **options)

# Arguments forwarding (Ruby 2.7+)
def log(...)
  logger.info(...)
end
```

## Classes and Modules

```ruby
# Consistent structure
class User
  # 1. Module inclusions
  include Comparable
  extend ClassMethods

  # 2. Constants
  ROLES = %i[admin user].freeze

  # 3. Attribute macros
  attr_reader :name
  attr_accessor :email

  # 4. Other macros (validations, callbacks, etc.)

  # 5. Public methods
  def initialize(name, email)
    @name = name
    @email = email
  end

  def admin?
    role == :admin
  end

  # 6. Protected methods
  protected

  def compare(other)
    name <=> other.name
  end

  # 7. Private methods
  private

  def validate_email
    # ...
  end
end

# Modules for namespacing
module Admin
  class UsersController < ApplicationController
  end
end

# Prefer Struct.new for simple value objects
Point = Struct.new(:x, :y, keyword_init: true)
point = Point.new(x: 1, y: 2)

# Data.define for immutable value objects (Ruby 3.2+)
Point = Data.define(:x, :y)

# No class variables (@@) — use class instance variables
class Config
  @default_timeout = 30

  class << self
    attr_accessor :default_timeout
  end
end

# Duck typing over type checking
# bad
if object.is_a?(Array)
  object.each { ... }
end

# good
if object.respond_to?(:each)
  object.each { ... }
end
```

## Comments and Annotations

```ruby
# Comments explain WHY, not WHAT
# bad
# Increments counter by one
counter += 1

# good
# Server response times plateau after 1000 concurrent connections,
# so we cap the pool size to avoid wasting resources.
MAX_POOL_SIZE = 1000

# Annotations with description
# TODO: Extract this into a service object when we add more providers
# FIXME: Race condition when multiple threads access the cache
# HACK: Workaround for upstream bug in library v2.3
# OPTIMIZE: N+1 query — preload associations when list grows

# YARD for API documentation
# @param name [String] the user's full name
# @param email [String] the user's email address
# @return [User] the newly created user
# @raise [ArgumentError] if email is invalid
def create_user(name:, email:)
  # ...
end
```

## Metaprogramming

```ruby
# Avoid when unnecessary — prefer explicit code
# Use public_send over send (respects visibility)
obj.public_send(method_name, *args)

# Avoid method_missing when possible
# If you must, always define respond_to_missing?
def method_missing(name, *args)
  if name.to_s.start_with?('find_by_')
    # handle dynamic finders
  else
    super
  end
end

def respond_to_missing?(name, include_private = false)
  name.to_s.start_with?('find_by_') || super
end
```

## Miscellaneous

```ruby
# No flip-flops
# Prefer ranges or between for comparisons
score.between?(60, 100)
(60..100).include?(score)

# Array() for coercion
Array(nil)     # => []
Array([1, 2])  # => [1, 2]
Array('hello') # => ['hello']

# Functional code — avoid mutation when possible
# bad
list = [1, 2, 3]
list.map! { |x| x * 2 }

# good
doubled = list.map { |x| x * 2 }

# No param mutations
def transform(items)
  items.map { |i| process(i) }  # returns new array
end

# Use require_relative over require for project files
require_relative 'lib/my_class'
```
