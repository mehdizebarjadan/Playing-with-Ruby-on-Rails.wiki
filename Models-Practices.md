###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Models](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Models) > Practices

* ### [Users](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#users-)
* ### [Dojo Ninjas](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#dojo-ninjas-)
* ### [Blogs/Posts/Messages](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#blogspostsmessages-)
* ### [Blogs/Posts/Messages II](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#blogspostsmessages-ii-)
* ### [Polymorphism](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#polymorphism-)
* ### [Friends](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#friends-)
* ### [Playing with Migrations](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#playing-with-migrations-)

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/ruby02.png)](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices)


## Users [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#home----rails--models--practices)

Create a new project called 'user_login_project'. Create a new model called 'User' that has the following fields/attributes


[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/users-fields-attributes.png)](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#users-)

Please do the following

1. Create a new project, using rails new user_login_project
2. Create a new model called 'User' with the information above.
3. Rails will automatically create the automatic increment of the primary field called ID as well as created_at and updated_at time stamps.
4. Create a few records in the users table using the Ruby console.
5. Get familiar with .save, .valid?, .new_record?
6. Make sure prior to validations, you know how to add a new record even if some of the fields are empty.
7. Now add validations to the model so that...      
-it requires the presence of the all four fields.   
-it requires the age to be numeric.   
-it requires the first_name and the last_name to be at least 2 characters each.   
-it requires the age to be at least 10 and below 150 (look into http://apidock.com/rails/ActiveModel/Validations/HelperMethods/validates_numericality_of for some help).   
-use .errors and .errors.full_messages so that you can see/display the error messages when the validations are failing   
8. Using the Ruby console...   
-See if it allows you to insert some records when the fields are not meeting the validation rules we set (e.g. try to create a record where age is 5 or above 150, or where the first name is just one character, etc).   
-Make sure your console returns appropriate error messages when you try to save something that's not meeting the validation rules.   
-Know how to retrieve all users.   
-Know how to get the first user.   
-Know how to get the last user.   
-Know how to get the users sorted by their first name (order by first_name DESC).   
-See ordering rules and more here: http://guides.rubyonrails.org/active_record_querying.html#ordering   
-Get the record of the user whose id is 3 and UPDATE the person's last_name to something else. Know how to do this directly in the console using .find and .save.   
-Know how to delete a record of a user whose id is 4 (use something like User.find(2).destroy...).   

### Answers

```
1.new record

    item = Item.new
    item.new_record? #=> true

    2.persisted

    item.save
    item.persisted? #=> true

    3.changed

    item.name = "other"
    item.changed? #=> true

    4.destroyed

    item.destroy
    item.destroyed? #=> true

    User.all.sort_by{|h| h[:first_name] }
    User.all.sort_by{|h| h[:first_name] }.reverse!

    User.order(created_at: :desc)
    User.order("created_at DESC")
    User.order(:created_at)
    User.order("created_at")
    User.order('first_name DESC')
    User.order(id: :desc)
    User.order(id: :asc)
    User.order(:first_name)
    User.order('id ASC').reorder('first_name DESC')
    User.find(2).update(first_name:"July")
    a = User.create(first_name:"te",last_name:"tes",email:"tet@test.ca",age:43)
    User.find(4).destroy
```
```
    rails new user_login_project
    cd user_login_project
    > add needed Gems eg. gem 'hirb'
    gem 'rails-footnotes', '>= 4.0.0', '<5'
    bundle install
    rails generate rails_footnotes:install

```

```
    rails g model User first_name:string last_name:string email_address:string age:integer
    rake db:migrate
    rails c
```

```
    user1 = User.new(first_name:"Cercei", last_name:"Lannister", age:35) or you can do the following
    User.create(first_name:"Fname", last_name:"Lname", email_address:"emial@address.com", age:21)  #=> doesn't need variable and return object back to us in case want to do somthing fancy on page
    User.create(first_name:"Fname1", last_name:"Lname1", email_address:"emial1@address.com", age:21)
    User.create(first_name:"Fname2", last_name:"Lname2", email_address:"emial2@address.com", age:22)
    User.create(first_name:"Fname3", last_name:"Lname3", email_address:"emial3@address.com", age:23)
    User.create(first_name:"Fname4", last_name:"Lname4", email_address:"emial4@address.com", age:24)
    User.create(first_name:"Fname5", last_name:"Lname5", email_address:"emial5@address.com", age:25)
    m = User.new(first_name:"Fname6", last_name:"Lname6", email_address:"emial6@address.com", age:26)
    User.all
    m.save
    User.all
    m.valid? #=> true
    m = User.find(6)
    m[:first_name] = "FnameChanged"
    User.all
    m.save
    User.all
    User.create(first_name:"Fname7", last_name:"Lname7", email_address:"emial7@address.com", age:27)
    User.last.destroy
    User.all
```
    
Add validation in: [**`app/model/user.rb`**](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/Rails/Models/Users/user_login_project/app/models/user.rb)
```
    class User < ActiveRecord::Base
        EMAIL_REGEX = /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]+)\z/i
        validates :first_name, :last_name, presence: true, length: { in: 2..20, :message => "shold be between 2 to 20"}
        validates :email_address, presence: true, uniqueness: { case_sensitive: false }, format: { with: EMAIL_REGEX }
        validates :age, inclusion: { in: 10..150, :message => "shold be between 10 and 150"  }, presence: true, numericality: true
        # numericality: { only_integer: true } #  numericality: { greater_than_or_equal_to: 10, less_than: 150, :message => "The age shold be between 10 and 150"}
        # m[:age] = 350 and m.save this way the validation does not invoke, only on create and update the validation would be invoke
        # m.errors.full_messages

        before_save do
          self.email_address.downcase!
        end
        # The difference between before_save and before_create is that before_create will only happen
        # the first time and object is created, but before_save will happen both on the creation of an
        # object and when we update the object.
    end
```

In console:
```
    reload!
    m = User.last
    m.update(age: 500) #=> return false
    m.errors.full_messages
    User.all
    User.first
    User.last
    User.order('first_name DESC')
    User.order(created_at: :desc)
    User.order("created_at DESC")
    User.order('id DESC').reorder('first_name ASC')
    User.find(5).update(age: 15)
    m = User.find(5)
    m[:age] = 15
    m.save
    User.find(4).destroy
    
    a = User.create(first_name:"te",last_name:"tes",email_address:"tet@test.ca",age:43)

```

***

## Dojo Ninjas [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#home----rails--models--practices)

Create a new project called 'dojo_ninjas' and have it use the default SQLite database for both development and testing environment. For this project, you're going to need the following tables/models

1-Dojo
* Have it include the name of the dojo and the city and state of each dojo   
-Have the first dojo be "CodingDojo Silicon Valley" in "Mountain View", "CA".   
-Have the second dojo be "CodingDojo Seattle" in "Seattle", "WA".   
-Have the third dojo be "CodingDojo New York" in "New York", "NY".   

2-Ninja   
* Have it include first_name, last_name of each ninja in the dojo.   
* Each dojo can have multiple ninjas and each ninja belongs to a specific dojo.  
 
Please see the following diagram:   

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/DojoNinjas-attributes.png)]()

**IMPORTANT INFO:** you should NEVER reference the foreign key. For example, Ninja.create(dojo_id: 5, ...) is BAD!  You should instead do something like this: Ninja.create(dojo: Dojo.first).  Always remember that if you're referencing a foreign key, you're doing something wrong!

This is what you'll do:

1. Start a new project (the name of the project should be 'dojo_ninjas')   
2. Create appropriate tables/models using "rails generate model", "rake db:create" and "rake db:migrate".   
3. Using Ruby console:   
-Create 3 dojos (insert some blank entries just to make sure it's allowing you to insert empty entries   
4. Change your models so that it does the following validations:   
-For the dojo, require the presence of the name, city, and state; also require the state to be two characters long   
-For the ninja, require the presence of the first name and last name   
5. Make sure that your ninja model belongs to the dojo (specify this in the model for both the dojo and the ninja)   
6. Using ruby console   
-Delete the three dojos you created (e.g. Dojo.find(1).destroy; also look up destroy_all method)   
-Create 3 additional dojos by using Dojo.new().    
-Try to create a few more dojos but without specifying some of the required fields. Make sure that the validation works and generates the errors.   
-Create 3 ninjas that belong to the first dojo you created.   
-Create 3 more ninjas and have them belong to the second dojo you created.   
-Create 3 more ninjas and have them belong to the third dojo you created.   
-Make sure you understand how to get all of the ninjas for any dojo (e.g. get all the ninjas for the first dojo, second dojo, etc).   
-How would you only retrieve the first_names of the ninja that belongs to the second dojo and order the result by created_at DESC order?   
-Delete the second dojo. How could you adjust your model so that it automatically removes all of the ninjas associated with that dojo?   
-Make sure that you feel completely comfortable with using .all, .valid?, .where, .order, .limit, .save, .create, .errors, and other methods.

```
# db:migrate runs (single) migrations that have not run yet.
# db:create creates the database	
.all 
.valid? 
.errors
.create
.order 
.save 

.limit  
.where 

User.where("id = 2")
User.find(1).products.find([2,3])
```

```
rails new dojo_ninjas
cd dojo_ninjas
> add needed Gems eg. gem 'hirb'
gem 'rails-footnotes', '>= 4.0.0', '<5'
bundle install
rails generate rails_footnotes:install
```

```
rails g model Dojo name:string city:string state:string
rails g model Ninja first_name:string last_name:string dojo:references
rake db:migrate
```

```
class Ninja < ActiveRecord::Base
  belongs_to :dojo
  validates :first_name, :last_name, presence: true
end
```

```
class Dojo < ActiveRecord::Base
  has_many :ninjas, dependent: :destroy
  validates :name, :city, :state, presence: true
  validates :state, length: { is: 2 }
end
```

in console:
```
Dojo.create(name: "CodingDojo Silicon Valley", city: "Mountain View", state: "CA")
Dojo.create(name: "CodingDojo Seattle", city: "Seattle", state: "WA")
Dojo.create(name: "CodingDojo New York", city: "New York", state: "NY")

Dojo.find(1).destroy
Dojo.destroy_all

Dojo.new(name: "CodingDojo Silicon Valley", city: "Mountain View", state: "CA").save
Dojo.new(name: "CodingDojo Seattle", city: "Seattle", state: "WA").save
Dojo.new(name: "CodingDojo New York", city: "New York", state: "NY").save
m = Dojo.new(name:'moreName', city: 'moreCity')

m.errors.full_messages

Dojo.first.ninjas.create(first_name:'fn1', last_name:'ln1')
Dojo.first.ninjas.create(first_name:'fn2', last_name:'ln2')
Dojo.first.ninjas.create(first_name:'fn3', last_name:'ln3')

Dojo.all
Ninja.all 
Dojo.first.ninjas.all
Ninja.first.dojo

Dojo.last.ninjas.create(first_name:'fn1_last', last_name:'ln1_last')
Dojo.last.ninjas.create(first_name:'fn2_last', last_name:'ln2_last')
Dojo.last.ninjas.create(first_name:'fn3_last', last_name:'ln3_last')

Dojo.last.ninjas.all
Dojo.first.ninjas.all
Dojo.find(2)

Dojo.find(2).ninjas.create(first_name:'fn1_2nd', last_name:'ln1_2nd')
Dojo.find(2).ninjas.create(first_name:'fn2_2nd', last_name:'ln2_2nd')
Dojo.find(2).ninjas.create(first_name:'fn3_2nd', last_name:'ln3_2nd')

Dojo.all
Ninja.all 
Dojo.first.ninjas.all
Ninja.first.dojo
Ninja.find(2).dojo
Ninja.last.dojo
Dojo.find(2).destroy
Dojo.first.ninjas.order(created_at: :desc)
Dojo.find(2).ninjas.order(created_at: :desc)
Ninja.where(first_name: 'fn2_last')
```

***

## Blogs/Posts/Messages [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#home----rails--models--practices)

Start a new project and create the models for the ERD below. This is an application that allows people to create blogs, write posts for each blog, and leave messages for a post.

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/blog-post-msg-fields-attributes.png)]()

Create the migration files as well as the models for the application above.

Implement the following validations:

1. require the presence of name and description for the blog.   
1. require the presence of title and content for the posts, require the title to be at least 7 characters long.   
1. require author and message for the messages. Require the message to be at least 15 characters long.   

IMPORTANT INFO: When you do any of these assignments in this chapter, you should NEVER reference the foreign key.  For example, Post.create(blog_id: 5, ...) is BAD!  You should instead do something like this: Post.create(blog: Blog.find(5)).  Always remember that if you're referencing a foreign key, you're not doing something right!   

Using the console:   

1. create 5 new blogs.   
1. create several posts for each blog.   
1. create several messages for the first post.   
1. know how to retrieve all posts for the first blog.   
1. know how to retrieve all posts for the last blog (sorted by title in the DESC order).   
1. know how to update the first post's title.   
1. know how to delete the third post (have the model automatically delete all messages associated with the third post when you delete the third post).   
1. know how to retrieve all blogs.   
1. know how to retrieve all blogs whose id is less than 5.   
1. think of other potential information you may need for this application and get comfortable being able to pull information using the console.   


### Answers

```
rails new blog-post-message
cd blog-post-message
> add needed Gems eg. gem 'hirb'
bundle install
rails g model Blog name:string description:string
rails g model Post title:string content:string blog:references
rails g model message author:string message:string post:references
rake db:migrate
```

```
class Blog < ActiveRecord::Base
  has_many :posts, dependent: :destroy
  validates :description, presence: true
  validates :name, presence: true
end
```

```
class Post < ActiveRecord::Base
  has_many :messages
  belongs_to :blog
  validates :content, presence: true
  validates :title, length: { minimum: 7 }
end
```

```
class Message < ActiveRecord::Base
  belongs_to :post
  validates :message, presence: true
  validates :author, presence: true
end
```

in console:
```
Blog.create(name: "blog1", description: "description1")
Blog.create(name: "blog2", description: "description2")
Blog.create(name: "blog3", description: "description3")
Blog.create(name: "blog4", description: "description4")
Blog.create(name: "blog5", description: "description5")

Blog.first.posts.create(title:"title01", content:"content1")
Blog.first.posts.create(title:"title02", content:"content2")
Blog.first.posts.create(title:"title03", content:"content3")
Blog.find(2).posts.create(title:"title01", content:"content1")
Blog.find(2).posts.create(title:"title02", content:"content2")
Blog.find(2).posts.create(title:"title03", content:"content3")
Blog.find(3).posts.create(title:"title01", content:"content1")
Blog.find(3).posts.create(title:"title02", content:"content2")
Blog.find(3).posts.create(title:"title03", content:"content3")
Blog.find(4).posts.create(title:"title01", content:"content1")
Blog.find(4).posts.create(title:"title02", content:"content2")
Blog.find(4).posts.create(title:"title03", content:"content3")
Blog.last.posts.create(title:"title01", content:"content1")
Blog.last.posts.create(title:"title02", content:"content2")
Blog.last.posts.create(title:"title03", content:"content3")

Blog.first.posts.first.messages.create(author:"author1", message:"message1")
Blog.first.posts.first.messages.create(author:"author2", message:"message2")
Blog.first.posts.first.messages.create(author:"author3", message:"message3")

Blog.first.posts.all 
Blog.last.posts.all.order(title: :DESC)
Blog.first.posts.first.update(title:'1stPostUpdated')
Post.first.update(title:'1stPostUpdated')
Post.third.destroy
Blog.all
Blog.where('id < 5')
```

## Blogs/Posts/Messages II [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#home----rails--models--practices)

Our blog just got a little bit more complicated. We're going to make all of our blogs private and only allow certain users to access different blogs. We're also only going to allow the registered users from leaving messages and comments. Here is the new ERD.

Before doing this, please read: [Active Record Associations](http://guides.rubyonrails.org/association_basics.html#the-has_many-through-association)

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/Blogs-Posts-Messages_II-fields-attributes.png)]()

IMPORTANT INFO: When you do any of these assignments in this chapter, you should NEVER reference the foreign key. For example, Message.create(post_id: 1, user_id: 5, ...) is BAD! You should instead do something like this: Message.create(post: Post.first, user: User.find(5)). Always remember that if you're referencing a foreign key, you're not doing something right!

**CLARIFICATION:** When you do these assignments, when we state that we want to get all the blogs by User 1, we're referring to all blogs who are owned by User 1 and NOT the blogs where User 1 wrote posts. This distinction is important.

Based on the new diagram:

* Create appropriate models
* Create appropriate validations (think about what fields you would need to require, what other validation rules you would need)

Using the console

1. Create 5 users
1. Create 5 blogs
1. Have the first 3 blogs be owned by the first user
1. Have the 4th blog you create be owned by the second user
1. Have the 5th blog you create be owned by the last user
1. Have the third user own all of the blogs that were created.
1. Have the first user create 3 posts for the blog with an id of 2. Remember that you shouldn't do Post.create(user: User.first, blog_id: 2) but more like Post.create(user: User.first, blog: Blog.find(2)). Again, you should never reference the foreign key in Rails.
1. Have the second user create 5 posts for the last Blog.
1. Have the 3rd user create several posts for different blogs.
1. Have the 3rd user create 2 messages for the first post created and 3 messages for the second post created
1. Have the 4th user create 3 messages for the last post you created.
1. Change the owner of the 2nd post to the last user.
1. Change the 2nd post's content to be something else.
1. Retrieve all blogs owned by the 3rd user (make this work by simply doing: User.find(3).blogs).
1. Retrieve all posts that were created by the 3rd user
1. Retrieve all messages left by the 3rd user
1. Retrieve all posts associated with the first blog as well as who left these posts.  
1. Retrieve all messages associated with the first blog along with all the user information of those who left the messages.
1. Grab all user information of those that own the first blog (make this work by allowing Blog.first.owners to work).
1. Change it so that the first blog is no longer owned by the first user.

### Answers


```
rails new blog-post-message-II
cd blog-post-message-II
> add needed Gems eg. gem 'hirb'
bundle install
rails g model User first_name:string last_name:string email_address:string 
rails g model Owner user:references blog:references
rails g model Post title:string content:string blog:references user:references 
rails g model Blog name:string description:string 
rails g model Message author:string message:string user:references post:references
rake db:migrate
```

```
class User < ActiveRecord::Base
  EMAIL_REGEX = /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]+)\z/i
  has_many :owners
  has_many :messages
  has_many :posts
  has_many :blogs, through: :owners
  
  validates :first_name, presence: true
  validates :last_name, presence: true
  validates :email_address, presence: true
  validates :email_address, format: { with: EMAIL_REGEX }  
end
```

```
class Post < ActiveRecord::Base
  belongs_to :blog
  belongs_to :user
  has_many :messages

  validates :content, presence: true
  validates :title, presence: true
end
```

```
class Owner < ActiveRecord::Base
  belongs_to :user
  belongs_to :blog
end
```

```
class Message < ActiveRecord::Base
  belongs_to :user
  belongs_to :post

  validates :author, presence: true
  validates :message, presence: true
end
```

```
class Blog < ActiveRecord::Base
  has_many :owners
  has_many :posts
  has_many :users, through: :owners

  validates :name, presence: true
  validates :description, presence: true
end
```

Using the console

1.Create 5 users
```
User.create(first_name:"Fname1", last_name:"Lname1", email_address:"emial1@address.com")
User.create(first_name:"Fname2", last_name:"Lname2", email_address:"emial2@address.com")
User.create(first_name:"Fname3", last_name:"Lname3", email_address:"emial3@address.com")
User.create(first_name:"Fname4", last_name:"Lname4", email_address:"emial4@address.com")
User.create(first_name:"Fname5", last_name:"Lname5", email_address:"emial5@address.com")
```

2.Create 5 blogs
```
Blog.create(name:"blogName1", description:"blogDescription1")
Blog.create(name:"blogName2", description:"blogDescription2")
Blog.create(name:"blogName3", description:"blogDescription3")
Blog.create(name:"blogName4", description:"blogDescription4")
Blog.create(name:"blogName5", description:"blogDescription5")
```

3.Have the first 3 blogs be owned by the first user
```
u = User.first 
b1 = Blog.first 
b2 = Blog.find(2) 
b3 = Blog.find(3)
o = Owner.new
o.user = u
o.blog = b1
o.save
o = Owner.new
o.user = u
o.blog = b2
o.save
o = Owner.new
o.user = u
o.blog = b3
o.save

simple way:
Owner.create(user: User.first, blog: Blog.first)
Owner.create(user: User.first, blog: Blog.find(2))
Owner.create(user: User.first, blog: Blog.find(3))
```

4.Have the 4th blog you create be owned by the second user
```
b4 = Blog.find(4)
u = User.find(2) 
o = Owner.new
o.user = u
o.blog = b4
o.save

simple way:
Owner.create(user: User.second, blog: Blog.find(4))
```

5.Have the 5th blog you create be owned by the last user
```
b5 = Blog.find(5)
u = User.last
o = Owner.new
o.user = u
o.blog = b5
o.save

simple way:
Owner.create(user: User.last, blog: Blog.find(5))
```

6.Have the third user own all of the blogs that were created.
```
u = User.find(3) 
b1 = Blog.first 
b2 = Blog.find(2) 
b3 = Blog.find(3)
b4 = Blog.find(4) 
b5 = Blog.find(5)
o = Owner.new
o.user = u
o.blog = b1
o.save
o = Owner.new
o.blog = b2
o.save
o = Owner.new
o.blog = b3
o.save
o = Owner.new
o.blog = b4
o.save
o = Owner.new
o.blog = b5
o.save

simple way:
Owner.create(user: User.third, blog: Blog.first)
Owner.create(user: User.third, blog: Blog.find(2))
Owner.create(user: User.third, blog: Blog.find(3))
Owner.create(user: User.third, blog: Blog.find(4))
Owner.create(user: User.third, blog: Blog.last)
```

7.Have the first user create 3 posts for the blog with an id of 2. 
```
#   Remember that you shouldn't do Post.create(user: User.first, blog_id: 2) 
#   but more like Post.create(user: User.first, blog: Blog.find(2)). 
#   Again, you should never reference the foreign key in Rails.
Post.create(user: User.first, blog: Blog.find(2), title:"title1", content:"content1")
Post.create(user: User.first, blog: Blog.find(2), title:"title2", content:"content2")
Post.create(user: User.first, blog: Blog.find(2), title:"title3", content:"content3")
```

8.Have the second user create 5 posts for the last Blog.
```
Post.create(user: User.find(2), blog: Blog.last, title:"title1", content:"content1")
Post.create(user: User.find(2), blog: Blog.last, title:"title2", content:"content2")
Post.create(user: User.find(2), blog: Blog.last, title:"title3", content:"content3")
Post.create(user: User.find(2), blog: Blog.last, title:"title4", content:"content4")
Post.create(user: User.find(2), blog: Blog.last, title:"title5", content:"content5")
```

9.Have the 3rd user create several posts for different blogs.
```
Post.create(user: User.find(3), blog: Blog.first, title:"title1", content:"content1")
Post.create(user: User.find(3), blog: Blog.find(3), title:"title2", content:"content2")
Post.create(user: User.find(3), blog: Blog.last, title:"title3", content:"content3")
```

10.Have the 3rd user create 2 messages for the first post created and 3 messages for the second post created
```
Message.create(user: User.find(3), post: Post.first, author:"author1" , message:"message1")
Message.create(user: User.find(3), post: Post.first, author:"author2" , message:"message2")
Message.create(user: User.find(3), post: Post.second, author:"author1" , message:"message1")
Message.create(user: User.find(3), post: Post.second, author:"author2" , message:"message2")
Message.create(user: User.find(3), post: Post.second, author:"author3" , message:"message3")
```

11.Have the 4th user create 3 messages for the last post you created.
```
Message.create(user: User.fourth, post: Post.last, author:"author1" , message:"message1")
Message.create(user: User.fourth, post: Post.last, author:"author2" , message:"message2")
Message.create(user: User.fourth, post: Post.last, author:"author3" , message:"message3")
```

12.Change the owner of the 2nd post to the last user.
```
Post.second.update(user: User.last)
```

13.Change the 2nd post's content to be something else.
```
Post.second.update(content:"something else")
```

14.Retrieve all blogs owned by the 3rd user (make this work by simply doing: User.find(3).blogs).
```
class User < ActiveRecord::Base
  has_many :blogs, through: :owners
end

User.find(3).blogs
```

15.Retrieve all posts that were created by the 3rd user
```
User.find(3).posts
```
16.Retrieve all messages left by the 3rd user
```
User.find(3).messages
```

17.Retrieve all posts associated with the first blog as well as who left these posts.  
```
b = Blog.first.posts
b.select("user_id")
Blog.first.posts.select("user_id")

Blog.find(1).posts.select(:id, :title, :content, :first_name, :last_name).joins(:user)
```

Join the users table and posts table, establish which columns I wan't to select.    
It's important to remember that where always returns an array of users     
Even if only one instance is found its going to be an array and you're going to     
have to use .first, and when we get to actually displaying them it's going to be .each   
That is why I added the .first at the end of the query   
 
18.Retrieve all messages associated with the first blog along with all the user information of those who left the messages.
```
Blog.first.posts.joins(:user).select("*")
Blog.first.posts.joins(:user).select(:first_name, :last_name, :message, :id)
```

19.Grab all user information of those that own the first blog (make this work by allowing Blog.first.owners to work).
```
class Blog < ActiveRecord::Base
  has_many :users, through: :owners
end
```

```
Blog.first.owners
```

20.Change it so that the first blog is no longer owned by the first user.
```
Owner.find_by(user_id=1, blog_id=1).update(user_id: 2)
```

## Polymorphism [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#home----rails--models--practices)

In Ruby on Rails, there is a concept called Polymorphism and we can easily allow a single model to take multiple forms. This allows the model to belong to more than one model at a time.

We're going to add another model (Comment) to our previous assignment. Let's say that we want to allow the user to leave a comment for either a user, blog, post or a message. Instead of creating a new comment table for each element (e.g. user_comments, blog_comments, post_comments, message_comments), we just want to create a single comments table but have a field in the comments table that specifies which model/table (user, blog, post, message) the comment is for.

Polymorphism in Rails 4, can be easy to implement. Be self sufficient and look around for the polymorphic command to generate a Polymorphic model. By general rule, the polymorphic column is the table name with an added able on the end. (i.e. commentable: references{polymorphic} )

Add a new model to the previous assignment where now a model called Comment can take comments for a user, blog, post, or a message.

Test using the console and make sure it allows you to add, update, delete comments for a user, blog, post, and a message. 

Note:
For more Polymorphism knowledge study this: [Polymorphic Associations](http://guides.rubyonrails.org/association_basics.html#polymorphic-associations)

## Answers

```
rails new blog-post-message-II
cd blog-post-message-II
> add needed Gems eg. gem 'hirb'
bundle install
rails g model User first_name:string last_name:string email_address:string 
rails g model Owner user:references blog:references
rails g model Post title:string content:string blog:references user:references 
rails g model Blog name:string description:string 
rails g model Message author:string message:string user:references post:references
rails g model Comment comment:string
rake db:migrate
```
```
class Comment < ActiveRecord::Base
  belongs_to :commentable, polymorphic: true
end
```
```
class User < ActiveRecord::Base
  EMAIL_REGEX = /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]+)\z/i
  has_many :owners
  has_many :messages
  has_many :posts
  has_many :blogs, through: :owners
  has_many :comments, as: :commentable
  
  validates :first_name, presence: true
  validates :last_name, presence: true
  validates :email_address, presence: true
  validates :email_address, format: { with: EMAIL_REGEX }  
end
```

```
class Post < ActiveRecord::Base
  belongs_to :blog
  belongs_to :user
  has_many :messages
  has_many :comments, as: :commentable

  validates :content, presence: true
  validates :title, presence: true
end
```

```
class Owner < ActiveRecord::Base
  belongs_to :user
  belongs_to :blog
end
```

```
class Message < ActiveRecord::Base
  belongs_to :user
  belongs_to :post
  has_many :comments, as: :commentable

  validates :author, presence: true
  validates :message, presence: true
end
```

```
class Blog < ActiveRecord::Base
  has_many :owners
  has_many :posts
  has_many :users, through: :owners
  has_many :comments, as: :commentable

  validates :name, presence: true
  validates :description, presence: true
end
```

## Friends [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#home----rails--models--practices)

Given the following ERD:

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/Friends-ERD.png)]()

Come up with a way to do the following:

1. User.first should retrieve the first user information
1. User.first.friends should display all the friend information of the first user (this should include the first name and last name of all the friends of User.first).
1. Find out how you can retrieve all users who are NOT a friend with the first User.   

So far our models have been able to reference the associated model without any issue (i.e. rails g model Blog user:references). Usually we have a column such as user which references the User Class and allows us to query from Blog to the User who created that Blog (i.e. Blog.first.user.name). However with this assignment we are going to have a friends column that references a Class of Friends? Wait that doesnt seem quite right. Our friend column should reference a User through our Friendships table. In this way we can then use our Friendships table to specify that our friend should belong to the class of "User". This will allow our reference to come back to point at a User Object. (i.e. User.first.friends)

**Study some more!**

[Self Joins](http://guides.rubyonrails.org/association_basics.html#self-joins)

[The has_many :through Association](http://guides.rubyonrails.org/association_basics.html#the-has-many-through-association)

## Playing with Migrations [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#home----rails--models--practices)

The importance of being able to manipulate your database cannot be overstated, both through using ActiveRecord but also being able to modify your rails files, here we reiterate how to do migrations and reinforce model manipulation.

Make a new rails project.

```
rails new migration_practice
```

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/migrations-practice.gif)]()   
[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/migrations-DB.png)]()

Great! Now go to that folder: cd migration_practice

Let's make a migration called users_table:
```
rails g migration users_table
```
Our DB folder looks like this:

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/migrations-DB-folder.png)]()

Let's open that file sitting in migrate folder, should look like this:
```
class UsersTable < ActiveRecord::Migration
 def change
  create_table :contents do |t|
  end
 end
end
```
Let's modify our migration with a few lines to create a table!
```
class UsersTable < ActiveRecord::Migration
 def change
  create_table :contents do |t|
   t.string :user_name
   t.string :last_name
   t.timestamps
  end
 end
end
```
Now, let's migrate it:
```
rake db:migrate
```
Rails builds a few new files!

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/migrations-DB-NewFile.png)]()

If we open up that schema now...
```
ActiveRecord::Schema.define(version:20150810170144)
do
 create_table :contents, force: :cascade do |t|
  t.string "user_name"
  t.string "last_name"
  t.datetime "created_at"
  t.datetime "updated_at"
 end
end
```
Something doesn't look right - the table name is contents, but we want to name it user. Let's make a new migration to fix that!

```
rails g migration update_users_name
```

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/migrations-DB-Update.png)]()

Note this is an empty file again!

Let's fix that!
```
class UpdateUsersName < ActiveRecord::Migration
#the migration had update_users_name, rails automatically adjusts the class to UpdateUsersName
 def change
  rename_table :contents, :users
#rename_table is the method of change, :contents is the old name, :users is the new name.
  end
 end
end
```
But it's not migrated... let's migrate it:
```
rake db:migrate
```
Now our schema looks like this!
```
ActiveRecord::Schema.define(version:20150810173613)
do
 create_table "users", force: :cascade do |t|
  t.string "user_name"
  t.string "last_name"
  t.datetime "created_at"
  t.datetime "updated_at"
 end
end
```
Let's add a column to our table:
```
rails g migration users_new_column_friends
```
Again this is an empty migration - let's solve that.
```
class UsersNewColumnFriends < ActiveRecord::Migration
 def change
  add_column :users, :friends, :string
#add_column is a method of change, :users is our table that we are targeting, :friends is the column we are adding and :string is the data type of that column.
  end
 end
end
```
And migrate it:
```
rake db:migrate
```
And now our schema looks like this:
```
ActiveRecord::Schema.define(version:20150810174613)
do
 create_table "users", force: :cascade do |t|
  t.string "user_name"
  t.string "last_name"
  t.datetime "created_at"
  t.datetime "updated_at"
  t.string "friends"
 end
end
```
 List of Migration Methods:
```
create_table :table_name, (options)
drop_table :table_name
change_table :table_name, (options)
rename_table :table_name, :new_name
add_column :table_name, :column_name, :column_type, (options)
rename_column :table_name, :column_name, :new_column_name
change_column :table_name, column_name, :column_type,(options)
remove_column :table_name, :column_name, :column_type, (options)
add_index :table_name, :column_names, (options): Adds a new index with the name of the column. Other options include :name, :unique (e.g. { name: 'users_name_index', unique: true }) and :order (e.g. { order: { name: :desc } }).
remove_index :table_name, column: :column_name Removes the index specified by column_name.
remove_index :table_name, name: :index_name Removes the index specified by index_name.
```
What about removing stuff???

Two options - add migrations to change things using the above methods

**rollback**

Let's show a rollback!

Okay - let's say we don't actually want friends in our users table.
```
rake db:rollback
```
And now our schema is back to looking like this:
```
ActiveRecord::Schema.define(version:20150810173613)
do
 create_table "users", force: :cascade do |t|
  t.string "user_name"
  t.string "last_name"
  t.datetime "created_at"
  t.datetime "updated_at"
 end
end
```
If we run a rake:
```
rake db:migrate
```
Now, we will re-add friends. 

Let's go back to our friendless schema by rolling back:
```
rake db:rollback
```
Now delete the migration! Our file structure now looks like this:

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/migrations-DB-Update.png)]()

We can now run a migration with no problems - and our friends column will not be re-added!

WARNING: DON'T DELETE A MIGRATION BEFORE YOU ARE ROLLED BACK PAST IT AND MAKE SURE THAT ANY MIGRATION THAT IS AFTER THIS DOESN'T DEPEND ON THE DELETED MIGRATION!

That's why sometimes its just better to add new modifying migrations.

One last thing:
```
rails g model model_name
```
... will generate an initial model as well as an initial migration of the _create_table_ type if you want to eliminate the model and migration from your project, rather than rollback and delete, use rails destroy model _model_name_ which will remove the migration as well as the associated files.