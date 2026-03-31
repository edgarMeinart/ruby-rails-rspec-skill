# RSpec Patterns Reference

Detailed spec patterns for every Rails spec type.

## Request Specs (API Testing)

Request specs replace controller specs. They test the full middleware stack.

```ruby
# spec/requests/api/v1/users_spec.rb
RSpec.describe 'Users API', type: :request do
  let(:user) { create(:user) }
  let(:auth_headers) { auth_headers_for(user) }

  describe 'GET /api/v1/users' do
    let!(:users) { create_list(:user, 3) }

    it 'returns all users', :aggregate_failures do
      get '/api/v1/users', headers: auth_headers
      expect(response).to have_http_status(:ok)
      expect(response.parsed_body.size).to eq(4)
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
    let(:valid_params) { { user: { name: 'Bob', email: 'bob@example.com', password: 'password123' } } }
    let(:invalid_params) { { user: { name: '', email: 'invalid' } } }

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

## Model Specs

```ruby
RSpec.describe User do
  describe 'validations' do
    it { is_expected.to validate_presence_of(:email) }
    it { is_expected.to validate_uniqueness_of(:email).case_insensitive }
    it { is_expected.to validate_length_of(:name).is_at_most(100) }
  end

  describe 'associations' do
    it { is_expected.to have_many(:posts).dependent(:destroy) }
    it { is_expected.to belong_to(:organization).optional }
    it { is_expected.to have_many(:comments).through(:posts) }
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
RSpec.describe UserRegistration do
  subject(:service) { described_class.new(params) }

  let(:params) { { name: 'Alice', email: 'alice@example.com', password: 'password123' } }

  describe '#call' do
    context 'with valid params' do
      it 'creates a user' do
        expect { service.call }.to change(User, :count).by(1)
      end

      it 'sends a welcome email' do
        expect { service.call }.to have_enqueued_mail(UserMailer, :welcome)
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

## System Specs (Browser Testing)

```ruby
RSpec.describe 'User signs in', type: :system do
  let(:user) { create(:user, password: 'password123') }

  before { driven_by(:rack_test) }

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

# Capybara configuration
# spec/support/capybara.rb
RSpec.configure do |config|
  config.before(:each, type: :system) do
    driven_by :rack_test
  end

  config.before(:each, type: :system, js: true) do
    driven_by :selenium_chrome_headless
  end
end

# Use have_no_selector over to_not have_selector
expect(page).to have_no_selector('input[type="submit"]')
```

## Job Specs

```ruby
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

# Sidekiq testing
require 'sidekiq/testing'

RSpec.describe HardWorker, type: :job do
  before { Sidekiq::Testing.fake! }

  it 'enqueues a job' do
    expect {
      described_class.perform_async('arg1')
    }.to change(described_class.jobs, :size).by(1)
  end
end
```

## Mailer Specs

```ruby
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

    it 'enqueues the email' do
      expect {
        described_class.with(user: user).welcome.deliver_later
      }.to have_enqueued_mail(described_class, :welcome)
    end
  end
end
```

## Mocking and Stubbing

### Verified Doubles

```ruby
# Always use verified doubles
payment = instance_double(PaymentGateway)
allow(payment).to receive(:charge).and_return(true)

article = object_double(Article.new, valid?: true)
notifier = class_double('Notifier')

# Partial doubles (verify_partial_doubles should be true)
allow(Article).to receive(:find).with(5).and_return(article)
```

### WebMock

```ruby
# spec/support/webmock.rb
require 'webmock/rspec'
WebMock.disable_net_connect!(allow_localhost: true)

# In specs
stub_request(:get, 'https://api.example.com/users')
  .to_return(status: 200, body: '[{"name":"Alice"}]',
             headers: { 'Content-Type' => 'application/json' })

stub_request(:get, 'https://api.example.com/users')
  .to_timeout  # simulate timeout

stub_request(:post, 'https://api.example.com/users')
  .with(body: { name: 'Alice' }.to_json)
  .to_return(status: 201)
```

### VCR

```ruby
# spec/support/vcr.rb
require 'vcr'

VCR.configure do |config|
  config.cassette_library_dir = 'spec/fixtures/vcr_cassettes'
  config.hook_into :webmock
  config.configure_rspec_metadata!
  config.filter_sensitive_data('<API_KEY>') { ENV.fetch('API_KEY', nil) }
  config.default_cassette_options = {
    record: :new_episodes,
    match_requests_on: %i[method uri body]
  }
end

# Usage with metadata
it 'fetches user data', :vcr do
  result = ExternalApi.fetch_user(123)
  expect(result.name).to eq('Alice')
end

# Explicit cassette
it 'fetches user data' do
  VCR.use_cassette('external_api/fetch_user') do
    result = ExternalApi.fetch_user(123)
    expect(result.name).to eq('Alice')
  end
end
```

## Time-Dependent Tests

```ruby
# Include in rails_helper.rb
RSpec.configure do |config|
  config.include ActiveSupport::Testing::TimeHelpers
end

# freeze_time — freezes Time.current
it 'records the creation timestamp' do
  freeze_time do
    user = create(:user)
    expect(user.created_at).to eq(Time.current)
  end
end

# travel_to — set specific time
it 'expires after 30 days' do
  user = nil
  travel_to(30.days.ago) { user = create(:user, :with_trial) }
  expect(user.trial_expired?).to be true
end

# travel — advance time
it 'sends a reminder after 7 days' do
  create(:subscription)
  travel 7.days
  expect { ReminderService.run }.to have_enqueued_mail(ReminderMailer, :weekly)
end
```

## Shared Examples and Contexts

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

RSpec.shared_examples 'a paginated endpoint' do
  it 'includes pagination metadata' do
    make_request
    expect(response.parsed_body).to have_key('meta')
    expect(response.parsed_body['meta']).to include('total', 'page', 'per_page')
  end
end

# spec/support/shared_contexts/authenticated_user.rb
RSpec.shared_context 'with authenticated user' do
  let(:current_user) { create(:user) }
  let(:auth_headers) { auth_headers_for(current_user) }
end

# Usage
RSpec.describe 'GET /api/v1/users' do
  include_context 'with authenticated user'
  it_behaves_like 'an authenticated endpoint'
  it_behaves_like 'a paginated endpoint'
end
```

## Metadata Tags

```ruby
# Tag specs
it 'processes large dataset', :slow do; end
describe 'Stripe', :external do; end
it 'does something', :focus do; end

# Configuration
RSpec.configure do |config|
  config.filter_run_when_matching :focus
  config.filter_run_excluding :slow unless ENV['RUN_SLOW']
  config.filter_run_excluding :external unless ENV['RUN_EXTERNAL']
end

# Running with tags
# rspec --tag focus
# rspec --tag ~slow
# rspec --tag type:request
```

## Custom Matchers

```ruby
RSpec::Matchers.define :have_json_body_including do |expected|
  match do |response|
    body = response.parsed_body
    expected.all? { |key, value| body[key.to_s] == value }
  end

  failure_message do |response|
    "expected body to include #{expected}, got #{response.parsed_body}"
  end
end

# Usage
expect(response).to have_json_body_including(name: 'Alice')
```

## Speed Optimization

1. Use `build_stubbed` instead of `create` when DB not needed
2. Use lazy `let` (not `let!`) unless records must pre-exist
3. Mock external HTTP with WebMock/VCR
4. Skip Rails boot for pure Ruby: `require 'spec_helper'` only
5. Use Spring or Bootsnap for faster boot
6. Run parallel with `parallel_tests` gem
7. Use `transactional_fixtures` (default) for DB rollback
8. Profile: `rspec --profile 10`
