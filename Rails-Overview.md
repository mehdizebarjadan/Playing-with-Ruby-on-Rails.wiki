###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Setting Up](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Setting-Up) > Overview

### MVC Architecture
MVC (Model View Controller) architecture is a way of organizing codes to help create robust web applications.

Benefit of using an MVC framework enforces some rules, mainly that

* all things that deal with data/database need to be inside a folder/class called **Models**.
* all things that deal with HTML rendering need to be inside a folder/class called **Views**.
* all things that deal with handling the URL request need to be inside a folder/class called routes.
* all things that deal with business logic need to be inside a folder/class called **Controllers**.
* we'll have a config folder where things related to configuring the app (database, session, security encryption, etc) can be stored. This eliminates some of the configuration settings appearing randomly in the app.
* Once you know how to use one MVC framework, it becomes a lot easier to pick up another MVC framework, even if it's done in another language. So for example, after you learn Ruby on Rails, you'll more easily pick up other MVC frameworks like Django, Laravel, .NET, Spring Framework, YII, etc.

### Advantage

* Learning Ruby on Rails is your gateway to being a professional web developer. Amateur programmers do not normally develop web applications in Ruby on Rails. Compare this with PHP where amateur programmers flourish and where code quality is often very low (most PHP developers don't know how to use an MVC framework or even how to use OOP properly). In Ruby on Rails, you have to learn MVC, OOP, and ORM, and version control to build applications properly. This makes the code quality much higher but also poses a learning curve challenge. 
* Ruby on Rails, we think, has better test environment - we especially like Rspec and Capybara which are really powerful (Rspec tests both back-end and front-end while Capybara emulates what a real user can do on the browser, in other words, front end)
* You could use Heroku to deploy your Ruby on Rails application on the cloud for free and in minutes! (Heroku does not support PHP at the moment) - Heroku also scales your database and server needs automatically.
* Ruby is a beautiful language that sounds more like English (you'll know more about this when you go through the materials below)
* Using 'gem', it's pretty easy to install a bunch of libraries to work with your web app without writing any line of code. For example, we can have the user login, registration, forgot password, and email confirmation features all working with a few lines of codes using a gem called 'devise' or 'omni-auth'.
* Using 'rake migrate', it's pretty cool how you can track changes to the database structure with each version of the code - no longer revert the codes back to the previous version only to have the application not work because the database structure for the previous version is different than the current database structure.
* Ruby on Rails may save you writing a few additional lines of codes since it assumes a few things that may make your development a little faster

### Disadvantages 

* There is overhead to running a framework (as it loads a lot of files for each URL request). This could slow things down a little bit.
* There may be a security bug with the framework itself which you probably don't have control of.
* Whoever is supporting the development of that framework may go out of business and your framework may no longer be updated.
* Some of the methods/functions you are using were written by other developers so you will have less of a clue about what's actually happening behind the scenes. In a way, you're dependent on other people's codes, which may not be so bad, but also you have less control over what's happening in the code.
* Unless you already know OOP, MVC framework, and ORM, you'll not understand much. In other words, you can't go and build a web app if you are just a beginner (this could also be an advantage in some ways as it prevents amateur programmers from jumping in).
* You have to get really comfortable with writing command lines or consoles. This could be frustrating in the beginning.
* Because Ruby on Rails does a lot of things behind the scenes for you, you may not develop a solid understanding of how everything works. This is why I don't recommend someone to learn Ruby on Rails until they have mastered CodeIgniter.
* Some gems/libraries may have conflicts with each other and you may spend hours trying to solve something that is caused by other gems/libraries. This could be frustrating.
* Debugging codes in Ruby on Rails could be much harder and time-consuming, especially if you don't know exactly what's happening behind the scenes.