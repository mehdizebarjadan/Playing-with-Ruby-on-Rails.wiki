###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Models](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Models) > Console

The Rails console lets you interact with your Rails app from the command line. Rails console is built on top of IRB so typical Ruby commands work too, but this is mostly used for manipulating data in your app. In the Rails console, we can create new entries in our database, edit old ones or simply view some of our data, all without opening the web page.

To enter the console all you need to do is type  `rails console` or simply: `rails c`

For the following commands/examples, I will be running this code first:
```
rails new test_project
cd test_project
rails g model User first_name:string last_name:string email:string password:string age:integer
rake db:migrate
rails c
```
It is important to remember when we created the model we created a class called User and we are going to learn some of the built-in methods from ActiveRecord::Base, the class our object inherit from by default. Let's learn some commands:

### .new

The .new command creates a new object, much like any other class. If we type in `User.new` we should see it create a new User but, just like creating other objects, we need to capture this new object in a variable. So we can do:
```
user1 = User.new
```
and we will have a new user with some empty attributes. We can then set the attributes with the hash syntax:
```
user1[:age] = 40 
user1[:first_name] = "Eddard"
user1[:last_name] = "Stark"
```
If we then type user1 and press enter we should see that the first name, last name, and age are different but the other fields should be nil.

It is important to understand that right now  user1 is not saved in the database, this exists only for this console session, to save it to our database we will be using the `.save` method.
```
user1.save
```
Now the user1 data is saved into the next row in the database. It can be a pain to have to add each attribute one by one so what we can do instead is to provide all the arguments to the  `.new`.
```
user2 = User.new(first_name:"Cersei", last_name:"Lannister", email:"queen@landing.com", age:35)
```
and then we can save it like we normally would with  `.save`. There is a way of combining the two steps new and save: `.create`.
```
User.create(first_name:"Jon", last_name:"Stark", email:"jon@thewall.com", age:17)
```
There is no need to capture this in a variable as it will automatically save to the database.

Next, we are going to look at some information in our database. There are going to be a couple of methods for this depending on what data you want. First, we will want to get  all the records.
```
User.all
```
If you have more than one record in your database then when you put that in you probably got a wall of text back. The search commands do nothing to format the results in the console so we will be using a gem for this. The gem is called `hirb` and once you install you restart your rails console by typing exit and re-entering the rails console. Then you need to enable it with:
```
Hirb.enable
```
Now, when we do `User.all` we should see a nicely formatted table. One thing to keep in mind is that rails console is an interactive rails environment so all the queries we use here, like `User.all` and `User.create()`, are the same ones we will be using in our actual code to do these things.

Next, we are going to find a specific user. To do this we will use the  `.find` command. The find command looks up records based on primary keys.
```
user1 = User.find(2)
```
This would find a user with the primary key of 2. There is also  `.first` and `.last` which find the first and last entry respectively.

We also are going to update a record information and to do that we will use  `.update`. To update an object, it is important we are selecting an object first.
```
User.update(3, first_name: "Greg", last_name: "Smith")
```
Using these methods above we can interact with our data, manipulate it and create new entries all through the console. This is especially helpful when our server is not on our localhost.

### in console
```
User.new
user1 = User.new
user1[:first_name] = "Eddard"
user1[:last_name] = "Stark"
user1[:age] = 40
user1.save
user2 = User.new(first_name:"Cercei", last_name:"Lannister", age:35)
User.create(first_name:"Jon", last_name:"Snow", age:17, email:"know@zarrt.co", password:"password")  #=> doesn't need variable and return object back to us in case want to do somthing fancy on page
User.all
Hirb.enable
User.all
User.first
User.last
User.find(5)
User.find_by(first_name:"Jon")
User.last.update(age:18)
User.first.update(first_name:"Ned", email:"dead@dead.com")
```