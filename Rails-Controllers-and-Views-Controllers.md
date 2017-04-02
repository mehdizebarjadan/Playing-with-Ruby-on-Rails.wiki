###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Controllers and Views](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Controllers-and-Views) > Controllers


After the routes determine which controller and method should be run, it is up to the  **controller** to make sense of the request and produce the appropriate output. We have been making controller-like things in PHP with our process pages. In Rails, we will write most of our logic in our models, and use the controller for control flow.

While it is also important for a controller to be associated with a model, that doesn't mean that a controller can't access many other models. For example, you have a site that has many pictures on it, and each picture can have many comments made about it. The **_Pictures_** controller should be in charge of saving and grabbing the photos to be displayed. And when we display a picture, we are going to want to display the comments, so the 'Pictures' controller can fetch all of the comments it needs from the database for each picture it is displaying. Now, when someone wants to comment on a photo, the saving of this new comment should be handled by the 'Comments' controller.

To create a new controller, make sure you have a terminal window open and you are in the Rails project directory.
```
rails generate controller [controller name here]
```
Example: `rails generate controller Comments` 

This will generate an empty controller file. If you know what specific methods you want in the controller, you can enter them on the command line, and those methods will be automatically defined in the controller file that is generated. For example:
```
rails generate controller [controller name here] [list of methods separated by space]
```
Example: `rails generate controller Comments index new edit`

Or simply...
```
rails g controller [controller name here] [list of methods separated by space]
```
Notice that the controller name is capitalized and plural, which is the convention for naming a controller. If everything goes well you should see something like the following:

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/NewController.png)]()

After `rails g controller Users` you see two other words: `new` and `index`. These are methods that are going to be in my Users controller.

One of the issues people have with Rails is Rails can sometimes be magical. If you run the command above and go to your new Users controller you will see the following code:
```
class UsersController < ApplicationController
 def new
 end
 def index
 end
end
```
Seemingly, this code does nothing, but if you start up our rails server and go to http://localhost:3000/users/new you will see the following:

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/UsersNew.png)]()

So if the controller is responsible for picking which view to load, then how is this happening? This is called rendering by default. This means that unless your method specifically renders or redirects to another method, the method will attempt to load a view by the same name of the method (e.g. going to `http://localhost:3000/users/new` routes to the Users controller to the new method which renders the `new.html.erb` in the users view folder; note that each controller has its own view folder). If you don't want to load the default view, then we have two options.

### `render`
Option One: render.   
Render is used to create a full response (HTML, CSS, JavaScript) back to the user. If you want to display a page, you can use render to do that. We can use render to load whichever view we want. To render a different view than the method's default, we simply have to specify which view to load, using either render "filename" or render "folder/filename" if it is in a different view folder.
```
class UsersController < ApplicationController
  def index
   #renders the index.html.erb view in the views/users folder
  end
  def main
    render "home" #renders the home.html.erb view in the views/users folder
  end
  def list
    render "products/all" #renders the all.html.erb view in the views/products folder
  end
end
```
eg.
```
    # render js: "alert('Hello Rails');" didn't work!!!
    # render :text => 'test in browser'
    # :flash => { :success => "Your message was closed." }
    # puts "\n\n\n\n", @var.lastName.inspect , "\n\n\n\n"
    # render :text => 'test in browser'
    # render :plain => 'Plain test in browser'
    # render plain: "Plain test in browser"
    # render html: "<strong>hehe Not Found</strong>".html_safe
    # render body: "raw"
    # render formats: :xml
    # render formats: [:json, :xml]
```
### `redirect_to`
Option Two: redirect_to.    
redirect_to redirects the browser to another controller/method. This causes a browser redirect, so it actually makes the browser send another HTTP request; this will be important when we discuss passing variables around. redirect_to doesn't actually load any views; it is a way to invoke another controller/method to render a view for you.
```
class UsersController < ApplicationController
  def index
    #renders the index.html.erb view in the users view folder
  end
  def main
    if signed_in?
      redirect_to "/users/show" #we can route with /controller/method, 
 #but note that this is considered a bad practice in Rails.
 #We will learn how to route in Rails in the 'routes' section
    else
      redirect_to new_users_path #this is the proper way to route in Rails
    end
  end
  def show
  end
  def new
  end
end
```
### redirect_to vs render
when do I use render vs redirect_to?

It is important to understand the type of information we want to pass around and what type of action has just happened. If a user just registered at your site and the information was successfully saved to your database, then you are going to want to do a redirect_to. Why? Because if you submit a form and then a new view is rendered, you only sent one HTTP request; if you were to refresh the page, it would ask you to resubmit the form data and could possibly save the user again in the database, resulting in duplicate entries. By using redirect_to, then when the user refreshes the page, he is simply redoing the redirect_to action and loading a fresh new page.

On the other hand, if the registration was a failure, then we would want to render. If we render the view with an error message and then the user refreshes the page after this render, the page would still have the error message; but remember, it has already failed registration, so it won't save the user's information to the database. Rendering also allows us to store the errors in an `@instance_variable` to display on our view page.

For more information [read this](https://gist.github.com/jcasimir/1210155).

One other important thing to keep in mind is that redirect_to and render **are not like a return statement**. Any code you have after a render or redirect_to will still run.

***

### Passing Information to the Views Using @variables

Passing variables to the view is very easy in Rails. We just need to put @ in front of a variable name in the controller. This makes the variable an instance variable (remember the Ruby chapter) and it becomes automatically available to the view files.

For example, our application has an index page, which displays all the users we have. If a user comes to our index page, we need to query the database for all of our users and display them to the current user (on the index page).

When the browser makes the request to our server, we create an instance of our controller and perform the code we have in our method. So in our method we will query the database, and render a view with our new list of users.
```
class UsersController < ApplicationController
  def index
    @users = User.all
  end
end
```
Here we have queried for all the users, which we discussed in the models section, and rendered the index view (implicitly). Since we have  rendered the view, our instance variable, @users, is still alive, because we have yet to leave our back-end, (our instance of the controller). Perhaps the index view has HTML/CSS/JS code that makes a table out of all the users, and it can now send the HTML/CSS/JS back to the browser to display the table. Simple as that!

It is important to understand that these are, in fact, instance variables. This means that as soon as we render the view and send the results back to the user, our server terminates this instance - including all the instance variables. The same thing happens when we do a redirect_to: we are making the browser perform a new HTTP request, so any instance variables we had prior to doing the redirect_to are going to be erased - F-O-R-E-V-E-R. Or until the next request. But sometimes we are going to want to send information along with a redirect_to, and we can!

### An example of using @
Imagine that we wanted to create a simple web app shown below:

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/SimpleWebApp.png)]()

Although this is not exactly following the RESTful routes as technically in RESTful, we are supposed to have a new page on `localhost/products/new` that displays the form for the user to create a new product. Anyhow, let's not worry too much about making everything RESTful (most good developers use RESTful as good guidelines, but this does not mean you can't deviate a little bit).  

Let's create a model called `Product` with `name:string description:text` and also migrate these changes to the database. Once this is done, let's create a controller called `Products` and create a method called `index`. To do this, type the following in the terminal (in your current rails project directory):
```
rails g model Product name:string description:text
rake db:migrate
rails g controller Products index
```
Your code in the controller may look like below after adding a new method called create:
```
def index
  @products = Product.all
end
def create
  @product = Product.create( name: params[:name], description: params[:description])
  redirect_to '/products/index'
end
```
Before we proceed further, there are few additional things we'll need to do:

We'll need to tell `routes.rb` that we're following the RESTful routes for products. We do this by adding `resources :products` in that file. If you don't want to add all 7 restful routes, you can also add: `post "products" => "products#create"`.
Let's also create some fake products. We can do this by opening the rails terminal and creating new products by typing: `Product.create( name: 'Name01', description: 'Description01')`.   
Above codes assume that the form you have in the view file looks like below:
```
<form action='/products/' method='post'>
  <input name="authenticity_token" value="<%= form_authenticity_token %>" type="hidden">
  <input type='text' name='name' />
  <textarea name='description'></textarea>
  <input type='submit' value='Create' />
</form>
```
In essence, everything you did in the previous chapter (models) can be directly inserted in the controller and its appropriate method. This was precisely why we had you study the models as all the things you did in the console can be applied directly here! Also, note the hidden input called `authenticity_token`. Rails forms require an authenticity token as a built-in measure to avoid cross-site-scripting. If you don't have this in the form, Rails will throw you an error.

### flash
Flash is similar to session in that it can store values in between HTTP requests, but with one large exception:  it is only available for one request/response cycle. So we can store some error messages, redirect_to another method and still render the view there and have access to the flash variable. The flash is a hash (it rhymes so it has to be true) which means we have to store our information using a key in the flash variable.
```
class UsersController < ApplicationController
  def index
    if errors?
      flash[:error] = "You have errors"
      redirect_to '/users/' #pathing will be explained later
    else
      flash[:success] = "You did it!"
      redirect_to '/users/'
    end
  end
end
```
Even though we are using the redirect_to method, the flash isn't an instance variable so it will be available for one more HTTP request/response cycle. You will often see people using flash like this:
```
redirect_to root_url, flash: { referral_code: 1234 }
redirect_to root_url, notice: "You have successfully logged out."
redirect_to root_url, alert: "You're stuck here!"
```
The top example is the most common way to pass values to the flash. The next two examples are a shortcut in Rails. The symbols  `:notice` and `:alert` are so common as keys in flash that you do not have to use the keyword `:flash` beforehand. Rails knows that `:notice` and `:alert` are both inside the flash.

### session
Session in Rails is similar to session in PHP, except we do not need to start the session; it is there by default. Sessions in Rails should be used to store small objects such as id's. We should avoid using the session to store critical data, as sessions can be hijacked. For example, we will use the session to store the current user's id and not the user object itself; We will use the id in session to query the database when we need the user object. The session is just a hash: to store a new piece of data in it, simply set the key and value. It is important to remember that the session lives through HTTP request/response so when we want to remove a value we need to set the appropriate session key to nil. If you need to clear a whole session, you can use  session.clear (or: reset_session).
```
class UsersController < ApplicationController
  def create
    #adds the value in params[:id] to the :id key in session
    session[:id] = params[:id] #we will talk about params in a bit
  end
  def log_out
    #sets the session[:id] to nil, overwriting the previous value
    session[:id] = nil
  end
end
```

***

### Rendering Other Data

From our controller, we can also render different output.

For example, in the _**ProductsController**_ we can have
```
def index
  @products = Product.all
  render json: @products
end
def create
  @product = Product.create( name: params[:name], description: params[:description])
  puts @product
  render text: 'created a new product'
end
```
Whatever is printed on the controller shows up in the console.   
We can only render the type of response (jSON, view file, or text).   
Using render text to debug your rails application can become extremely helpful as you don't have to check the console but can immediately see a content of any variable directly on the screen.

### Simplifying the messages in the console
You may find what's logged in the console to be too much, making it harder for you to navigate things you printed/put in the controller as it may be buried underneath all the other logged messages. To prevent many logged activities from appearing in the console, you can adjust your `config/environments/development.rb` and add the following:
```
config.log_level = :warn
```
We also encourage you to adjust your config setting so that you can more easily find the information you print in the controller.

### Advanced Rendering 
You can refer to the Rail's official documentation to learn a lot more about different rendering methods (quickly scan through and spend no more than 5 minutes as you'll have a better understanding of all these after you've done all the assignments).

[Layouts and Rendering in Rails](http://guides.rubyonrails.org/layouts_and_rendering.html)