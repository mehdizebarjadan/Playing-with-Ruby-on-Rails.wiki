###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Models](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Models) > Overview

Models are the M in the MVC. The job of a model is to represent some data and logic. A lot of the creation of our models will be done in the terminal.

For the following commands/examples, I will be running the following code first:
```
rails new test_project
cd test_project
```
And I will install the **Hirb** gem in the **Gemfile**.

To create a User model, we can simply type:
```
rails g model User
```
This will give us a User model. This model has no attributes, like a first name, a username, or a password. When we say attribute, we mean that this will be a field in our database: if we give our User model a 'first_name' attribute, we will have a column in our Users database that is called 'first_name'.

Let's make a user model that has a first_name, a last_name, an email address, a password, and an age value:
```
rails g model User first_name:string last_name:string email:string password:string age:integer
```
Now this is a model with some attributes. Notice the name of the model is **capitalized** and **singular**. You may have noticed that we didn't add a primary key or the created_at and updated_at fields. Rails is designed to add those three automatically.

### Data types that we could put after our attributes.
```
:binary
:boolean
:date
:datetime
:decimal
:float
:integer
:primary_key
:references
:string
:text
:time
:timestamp
```
We will talk about the  **:references** datatype in the [relationship section](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Relationships#home----rails--models--relationships).

When you create a new model, you should see it create a couple of files. One will be the model file, named after the model name. Another one is the migration file, which we'll cover more in depth in another section.The migrations are a way to grow/change your database schema over time, so once a migration file is created we need to migrate it to our database.   
To do this, we type ` rake db:migrate` after each time there is a migration file made. This will actually create the database attached to our model.