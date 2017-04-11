###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Setting Up](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Setting-Up) > PostgreSQL

# Setup
### Mac Installation:
We can run the following command on an OSX machine with Homebrew.
```
brew install postgresql
```
Now, let's set up our database server. Run the following command to finish the creation of the database:
```
initdb /usr/local/var/postgres
```
Next, we are going to create a launch agent to start our Postgres server at login. This will allow us to have Postgres running in the background.
```
mkdir -p ~/Library/LaunchAgents
ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
```
This is a requirement if we want to deploy something on Heroku. Heroku is a hosting service that is specifically tailored towards deploying Ruby applications (Matz works there).

If there are other issues starting your Postgres server refer to this: How to start Postgres Sever Mac (http://stackoverflow.com/questions/7975556/how-to-start-postgresql-server-on-mac-os-x)

Continue:

We can create a new Rails application using Postgres and also skip the generation of the default testing framework with the following command:
```
rails new seeks --database=postgresql --skip-test-unit
```
Let's add BCrypt, Rspec, Capybara, and Database Cleaner to our application:

## Gemfile
```
source 'https://rubygems.org'
gem 'rails', '4.1.8'
gem 'pg'
gem 'sass-rails', '~> 4.0.3'
gem 'uglifier', '>= 1.3.0'
gem 'coffee-rails', '~> 4.0.0'
gem 'jquery-rails'
gem 'turbolinks'
gem 'jbuilder', '~> 2.0'
gem 'sdoc', '~> 0.4.0',          group: :doc
gem 'spring',        group: :development
gem 'rename'
# Use ActiveModel has_secure_password
gem 'bcrypt', '~> 3.1.7'
group :test, :development do
  gem 'rspec-rails'
  gem 'database_cleaner'
end
group :test do
  gem 'capybara'
end
```
We need to use the particular version of BCrypt that is specified already (commented out) on our Gemfile. This version works incredibly well with Rails and it is just as secure as generating a salt for each user and hashing the password.

Let's install all the dependencies (we need to have Postgres installed locally already):
```
bundle install
```
Now type this command to see what generators are available to us:
```
rails g
```
We see that we can install RSpec. Let's install RSpec into our application with the following command:
```
rails g rspec:install
```
Let's install our database cleaner in the rails_helper.rb which will be included in all of our tests.

**spec/rails_helper.rb**
```
# ...
RSpec.configure do |config|
  config.fixture_path = "#{::Rails.root}/spec/fixtures"
  config.use_transactional_fixtures = true
  config.infer_spec_type_from_file_location!
  config.include Capybara::DSL

  config.before(:suite) do
    DatabaseCleaner.clean_with(:truncation)
  end
  config.before(:each) do
    DatabaseCleaner.strategy = :transaction
  end
  config.before(:each) do
    DatabaseCleaner.start
  end
  config.after(:each) do
    DatabaseCleaner.clean
  end
end
```

To create our Postgres Database we have to run the following command:
```
rake db:create
```