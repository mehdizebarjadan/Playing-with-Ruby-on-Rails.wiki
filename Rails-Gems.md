###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Setting Up](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Setting-Up) > Gems

Gems are bits of code that you can use on your project to enhance functionality. 

### Pros of using Gems
* They often make complex tasks easier
* The less code you have to write, the more time you can focus on your project
* The best ones are very easy to use   

### Cons of using Gems   
* They are made by the community so it can be hard to ensure quality. Some gems are great and will make your life a lot easier. Some gems will just take you longer to integrate (than, for example, you building the functionalities from scratch) and may have a lot of bugs that are not fixed yet.
* Often times you only need a piece of the functionality of a gem but you must have the whole gem installed which can lower performance.
* Can make the code even more "magical" (not as easy to understand without an in-depth knowledge).
Installing a gem is pretty straightforward. First, you must find the gem you desire. Next, you need to go read the documentation. Go ahead, I'll wait. If you are reading this, then you have read the documentation, great! Next is to add it to our gemfile which is located in the root directory of our rails project. Generally speaking, you will simply put:
```
gem 'gem_name'
```
When we put gems in our gem file this way the installer will look for the latest version of that gem which can be great but we need to be careful here. If our app relies on a gem to verify logins and that gem was updated, it may break our app. So, if we want we can specify the version:
```
gem 'gem_name', '>= 1.3.0'
```
The next step is to go to our terminal or command prompt, make sure we are inside our rails project and enter bundle install. This will automatically find the gem we want and install it on our system. Once a gem is installed, we can add it to other projects without having to run `bundle install`. Once the gem is installed refer to the gem's documentation on how to use it.

*** 

### Couple of useful gems:

### hirb
Hirb puts your query results into a table so that you can see your data much more effectively when in the Rail's console. To use Hirb, simply add `gem 'hirb'` to your Gemfile, then run `bundle install`, enter the `Rails console` and type `Hirb.enable`.   
 **A tip on using Hirb:** whenever you enable Hirb, the table size of the query results will be the size of the terminal window when you enabled it. if you would like a larger table simply resize your window and type Hirb.disable and then Hirb.enable.

### bcrypt
This is an incredible gem. This gem deals with password authentication, and encrypting your passwords in an incredibly strong way. 

### simple_form
Simple form makes the creation of forms simpler. It also taps into the next gem for styling.

### bootstrap-sass
Bootstrap is the CSS library you learned way back at the end of the CSS section, and they have a gem for Rails. When this gem is included, you can use bootstrap throughout your project. Other gems may also use it, such as simple_form.

### carrierwave
Carrierwave is used for file upload. File upload in Rails can be a bit of a pain and this is one of the many file upload gems out there that aim to make it an easier experience.

### capybara and rspec
They help us do test driven development or TDD. 

### Footnotes
```
gem 'rails-footnotes', '>= 4.0.0', '<5'
bundle install
rails generate rails_footnotes:install
```