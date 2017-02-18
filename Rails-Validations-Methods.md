###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Models](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Models) > Validations / Methods

Rails has a number of methods to allow us to check user-input before we save anything to the database and to generate error messages for the parts of the user's input that fail.

To validate input, we simply add the validations that we want a model to have. First, we use the keyword validates followed by the name of the item that we want to validate, followed by the requirements we want.    
### Add this to the `user.rb` file under `<app_name>/app/models/user.rb`
```
class User < ActiveRecord::Base
  validates :first_name, presence: true
end
```
Make sure you run `reload!` after updating and saving this file.

The above code will validate that before a User object is saved, it will have to have a first_name field present. We can validate multiple fields and multiple validations on the same line.
```
class User < ActiveRecord::Base
  validates :first_name, :last_name, presence: true, length: { in: 2..20 }
end
```
Now we are validating that both the `first_name` and `last_name` fields are present and that their length is within the range 2 to 20.

There are many different kinds of validations and many different kinds of customizations that we can do to the ones that exist.
```
class User < ActiveRecord::Base
  EMAIL_REGEX = /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]+)\z/i
  validates :first_name, :last_name, presence: true, length: { in: 2..20 }
  validates :email, presence: true, uniqueness: { case_sensitive: false }, format: { with: EMAIL_REGEX }
end
```
Here we have defined our own regular expression, EMAIL_REGEX, to match the pattern of a valid email address. We're validating that our email is unique in our database (without worrying about case_sensitivity) and we're making sure that it is formatted with our EMAIL_REGEX regular expression.

Here is a short list of other types of validations:

* **:length** - validates the length of an attribute's value   
:minimum, :maximum, :in, :is   
* **:numericality** - validates whether an attribute is a numeric value    
: :odd, :even, and many others   
* **:presence** - validates that the specified attributes are not empty   
* **:uniqueness** - validates whether the value is unique in the corresponding database table.   
NOTE: always create a unique index in the database too.
* **:confirmation** - use this when you have two text fields that should receive exactly the same content; assumes the second field name has "_confirmation" appended   
* **validates_associated** - use this when your model has associations with other models and they also need to be validated
* **:acceptance** - validate whether a checkbox was checked when a form was submitted (usually for 'terms and conditions')
also, get familiar with :message and :on

For different kinds of validations go here.

Verifying passwords and encrypting them is an ever-so-important aspect of any web application. We will be using bcrypt for this, read more here. (We will use this in the next section but for now, you can use it to verify if two passwords match)

### callbacks
Often we are going to want an action to happen before or after we save / create / validate an object. Rails has built-in callback functions that allow us to easily do this.

```
before_validation
before_validation_on_create
after_validation
after_validation_on_create
before_save
before_create
after_create
after_save
```
We will generally only use the `before_validation`, `before_save` and `before_create` in our projects. These callbacks are useful for manipulating data before we store it in a database or validate it.
```
class User < ActiveRecord::Base
  EMAIL_REGEX = /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]+)\z/i
  validates :first_name, :last_name, presence: true, length: { in: 2..20 }
  validates :email, presence: true, uniqueness: { case_sensitive: false }, format: { with: EMAIL_REGEX }
  before_save do
    self.email.downcase!
  end
  before_create do
    self.admin = false #assuming there is an admin field with a boolean value
  end
end
```
The difference between `before_save` and `before_create` is that `before_create` will only happen the first time an object is created, but `before_save` will happen both on the creation of an object and when we update the object. In the above example, we set the default admin level to false when a user is created and make sure their email is down-cased. We also made it so that if they later update their information it will down case their email again. It is not too often you will use the `before_validation` but it can be useful for things such as allowing users to type in phone numbers, they may use a dash or a dot or a space to separate the numbers so we could use a `before_validation` to correctly format it before we validate it.

### methods
We have used many built-in methods so far such as `.all` `.find` `.create` but we can also define our own methods. The syntax for this is just like defining any method.
```
class User < ActiveRecord::Base
  EMAIL_REGEX = /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]+)\z/i
  validates :first_name, :last_name, presence: true, length: { in: 2..20 }
  validates :email, presence: true, uniqueness: { case_sensitive: false }, format: { with: EMAIL_REGEX }
  before_save do
    self.email.downcase!
  end
  before_create do
    self.admin = false #assuming there is an admin field with a boolean value
  end
  def full_name
    self.first_name + " " + self.last_name
  end
  def admin?
    self.admin
  end
end
```
Now in our console and throughout our programming, we can call these methods like we call `.update`.

`User.find(1).full_name` should return a string version with both first and last name.

We can also define class methods to gather information about our table and not a specific user much like `.all`.
```
class User < ActiveRecord::Base
  EMAIL_REGEX = /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]+)\z/i
  validates :first_name, :last_name, presence: true, length: { in: 2..20 }
  validates :email, presence: true, uniqueness: { case_sensitive: false }, format: { with: EMAIL_REGEX }
  before_save do
    self.email.downcase!
  end
  before_create do
    self.admin = false #assuming there is an admin field with a boolean value
  end
  def full_name
    self.first_name + " " + self.last_name
  end
  def admin?
    self.admin
  end
  def self.average_age
    users = User.all
    total_age = 0
    users.each do |user|
      total_age += user.age
    end
    total_age / User.count
  end
end
```
With the above model, we can now type anywhere in our program `User.average_age` and we would get the average age of all the users.


```
jon = User.new
jon.save
jon.errors
jon.errors.full_messages
add validation 
reload!
arya = User.new(first_name:"Jon", last_name:"Smith", email:"arya@email.com")
User.create(first_name:"Jon", last_name:"Smith", email:"arya@email.com")
arya.save
arya.errors.full_messages
arya[:last_name] = "Stark"
arya[:email] = "arya@Stark.com"
arya.valid?   #=> if retun true that means it can be save in data base
arya.errors.full_messages
Hirb.enable
User.all
arya[:email] = "arya@Stark.com"
arya.save
arya.all
User.first.destroy
```