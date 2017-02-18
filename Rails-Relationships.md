###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Models](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Models) > Relationships

One of the datatypes we could declare when making a new model is called `:references`. Using `:references` will establish a relationship between the model we are creating and the model that we are referencing by adding a foreign key in the new model. To create a relationship, simply type the name of the model it references followed by references.
```
rails g model Product name:string price:float description:text user:references
```
This will create a model that contains a `user_id` column in the database. We should also see a model that looks like the following:
```
class Product < ActiveRecord::Base
  belongs_to :user
end
```
This means that this class **'_belongs to_'** a particular user, meaning it has a foreign key for the users table.    
**Always use the singular term for references.**

Just like with MySQL, we can have different kinds of relationships between tables.

### `has_one`:
```
class User < ActiveRecord::Base
  has_one :address
end
```
```
class Address < ActiveRecord::Base
  belongs_to :user
end
```
This means that a row in the address table can belong to one user and that a user can have one address. We don't use this very often, but it can be a nice way to save space. We don't have to recall the user's address every time we query the user. It's important when we make the Address model that we use **user:references**, but we don't have to tell the owner (in this case the User) that they own another model in creation. We simply have to open the model and add the **has_one :address** manually. This is important because it is not a database field, it is a function.

Because **has_one** is a function, we can now do a query in rails console like this:
```
User.find(4).address
```
The above query will find the 4th user and find the address attached to the user.

### `has_many`: 
This is just like has_one, but it indicates that an owner can have more than one (i.e,  many) of the other object:
```
class User < ActiveRecord::Base
  has_many :messages
end
```
```
class Message < ActiveRecord::Base
  belongs_to :user
end
```
Same idea as **has_one**, except this time in the model that has the 'has_many', we use the **plural** of the model. We will use the `has_many` anytime the model can have many of the object, in this case, a user can have more than one message so we use `has_many`. This also allows us to do queries like:
```
User.first.messages.all
User.find(4).messages.find(5)
```
The last association we will cover is the **has_many :through**. This allows associations even when there isn't a direct connection between the models. Take these models for example:
```
class User < ActiveRecord::Base
  has_many :blogs
  has_many :messages, through: :blogs
end
class Blog < ActiveRecord::Base
  belongs_to :user
  has_many :messages
end
class Message < ActiveRecord::Base
  belongs_to :blog
end
```
Now, this doesn't add a column in the message for the user, but instead uses the connection through blogs to find all the messages that belong to a user allowing us to do queries like:
```
User.first.messages
```
Allowing us to get all the messages attached to all the blogs by the first user.

### in console
```
Hirb.enable
User.all
Product.new
User.first.products.new
User.first.products.create(name:"Ipad Gen 1", price:"199.99", description:"Used, but hey it still works!")
User.first.products.create(name:"McBook Pro", price:"10.99", description:"Used, as is!")
User.first.products.create(name:"McBistro", price:"1.99", description:"Used, but better than new!")
Product.all
User.first.products
User.last.products.create(name:"Zoomba", price:"1.99", description:"New, very good!")
User.last.products.create(name:"Zoomzoom", price:"1.99", description:"New, very bad!")
User.first.products
Product.all
User.last.products.all
Product.first
Product.first.user
Product.first.user.first_name

rails g model Address address:string user:references
rake db:migrate

User.find(4).address

User.first.messages.all
User.find(4).messages.find(5)
```