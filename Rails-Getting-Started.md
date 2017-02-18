###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Setting Up](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Setting-Up) > Getting Started

### Creating a New Rails Project

1. **rails new [project_name]**
2. cd to your [project_name]
3. Start a new web server: **rails server** or **rails s**   
To stop the web server, use **ctrl+C**


```
rails new project_name
gem 'rails-footnotes', '>= 4.0.0', '<5'
gem 'hirb'
bundle install
rails generate rails_footnotes:install
```

### Console
```
rails console  or  rails c
```
### Database use
By default, Rails does not use MySQL. Rails uses a database called SQLite, which is the one we recommended you develop in as it is incredibly easy and all of your database information is actually contained in a single file. If you want to deploy your app, you may have to switch (i.e., deploying to Heroku will require you to use PostgreSQL). But for the most part, if you are able to write code that works with SQLite, you will have no problem switching to a different database for production.