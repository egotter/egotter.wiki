```
heroku git:clone -a app_name
cd app_name
heroku run rake errbit:bootstrap

# Copy email and password

heroku logs -t 
```

Add a new app on UI

```ruby
# Require the airbrake gem in your App.
# ---------------------------------------------
#
# Ruby - In your Gemfile
# gem 'airbrake', '~> 5.0'
#
# Then add the following to config/initializers/errbit.rb
# -------------------------------------------------------

Airbrake.configure do |config|
  config.host = 'HOST'
  config.project_id = 1 # required, but any positive integer works
  config.project_key = 'KEY'
  config.performance_stats = false

  # Uncomment for Rails apps
  # config.environment = Rails.env
  # config.ignore_environments = %w(development test)
end
```