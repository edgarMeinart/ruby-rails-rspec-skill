# RSpec Configuration Templates

## spec_helper.rb (Pure RSpec, no Rails)

```ruby
require 'simplecov'
SimpleCov.start 'rails' do
  add_filter '/vendor/'
  add_filter '/spec/'
  add_group 'Services',    'app/services'
  add_group 'Serializers', 'app/serializers'
  add_group 'Jobs',        'app/jobs'
  minimum_coverage 85
  refuse_coverage_drop
end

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

  config.profile_examples = 10 if ENV['RSPEC_PROFILE']
end
```

## rails_helper.rb (Rails-Specific)

```ruby
require 'spec_helper'
ENV['RAILS_ENV'] ||= 'test'
require_relative '../config/environment'

abort('Running in production!') if Rails.env.production?

require 'rspec/rails'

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

  config.include FactoryBot::Syntax::Methods
  config.include ActiveSupport::Testing::TimeHelpers
  config.include Devise::Test::IntegrationHelpers, type: :request
  config.include Devise::Test::IntegrationHelpers, type: :system
end
```

## .rspec

```
--require spec_helper
--format documentation
--color
--order random
```

## .rspec-local (gitignored)

```
--tag ~slow
--profile 5
--fail-fast
```

## spec/support/factory_bot.rb

```ruby
RSpec.configure do |config|
  config.include FactoryBot::Syntax::Methods

  config.before(:suite) do
    FactoryBot.find_definitions
  end
end
```

## spec/support/shoulda_matchers.rb

```ruby
Shoulda::Matchers.configure do |config|
  config.integrate do |with|
    with.test_framework :rspec
    with.library :rails
  end
end
```

## spec/support/webmock.rb

```ruby
require 'webmock/rspec'
WebMock.disable_net_connect!(allow_localhost: true)
```

## spec/support/vcr.rb

```ruby
require 'vcr'

VCR.configure do |config|
  config.cassette_library_dir = 'spec/fixtures/vcr_cassettes'
  config.hook_into :webmock
  config.configure_rspec_metadata!
  config.filter_sensitive_data('<API_KEY>') { ENV.fetch('API_KEY', nil) }
  config.filter_sensitive_data('<AUTH_TOKEN>') { ENV.fetch('AUTH_TOKEN', nil) }
  config.default_cassette_options = {
    record: :new_episodes,
    match_requests_on: %i[method uri body]
  }
end
```

## spec/support/capybara.rb

```ruby
RSpec.configure do |config|
  config.before(:each, type: :system) do
    driven_by :rack_test
  end

  config.before(:each, type: :system, js: true) do
    driven_by :selenium_chrome_headless
  end
end
```

## spec/support/database_cleaner.rb

Only needed when transactional fixtures are insufficient (JS system specs, multiple DB connections).

```ruby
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

  config.before(:each) { DatabaseCleaner.start }
  config.after(:each) { DatabaseCleaner.clean }
end
```

## spec/support/helpers/json_helpers.rb

```ruby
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

## Directory Structure

```
spec/
  factories/           # FactoryBot factories
    users.rb
    posts.rb
  fixtures/
    files/             # File attachments
    vcr_cassettes/     # VCR recordings
  models/              # Model unit tests
  requests/            # API/HTTP tests (replaces controller specs)
    api/v1/
  services/            # Service object tests
  jobs/                # Background job tests
  mailers/             # Mailer tests
  system/              # Browser tests (replaces feature specs)
  support/             # Config, helpers, shared examples
    shared_examples/
    shared_contexts/
    helpers/
  rails_helper.rb
  spec_helper.rb
```
