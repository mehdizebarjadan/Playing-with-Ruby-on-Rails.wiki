###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Controllers and Views](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Controllers-and-Views) > Routes and RESTful

# Routes
For any MVC framework, the routing file is one of the first files to handle the HTTP request. Its job is to take the HTTP request and determine which controller and which method in that controller should handle that HTTP request. It is in this file (routes.rb) where we can also specify custom URL paths.

# Restful Routes and Routes in Rails
For us to really understand how to best use Rails, we have to understand how RESTful routes work. Imagine that you wanted to build a simple web application to do some simple CRUD operations (create, read/retrieve, update, destroy) for users. Imagine that the wireframe for such app looks like below:

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/RESTful_wireframe.png)]()

## RESTful Routes
Now there are many ways you could have named the URL and which controller/method you would have in your MVC framework. For example, to display the first page (where it displays all the products) one developer could have that page be render when the user types "localhost/products_all' or someone else could have the URL be 'localhost/product/show_all' or 'localhost/products/all'.  Now, since most web applications are ready to provide an interface where the user can create, delete, update, or retrieve particular information, you could understand how confusing it could be when different developers all use different standards for naming the URL as well as the method name that would handle different URL structures. For example, someone could have index method handle that request, whereas someone else had the show_all or showall method handle that HTTP request. To avoid some confusions and to introduce some standards into practice, someone wrote a paper and introduced a rule called RESTful. This guy (who also wrote a thesis about this) claimed the following:

All CRUD applications can really be broken down into 7 unique actions. For example, let's say that we want to create a web application that allows us to create/update/edit/delete products. The web application needs to provide the following 7 pages/features.

1. A page that displays all the products.
1. A page that displays a specific product information
1. A page that allows the user to add a new product
1. A page that allows the user to edit existing product information
1. A URL that processes the information submitted in step 3.
1. A URL that processes the information submitted in step 4.
1. A URL that allows a product to be deleted (often the link is provided on the page outlined in step 4).

### Rules
The guy added more rules and gave each of the pages a unique URL and decided which controller and which method should handle each URL request. This is what the guy proposed.

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/RESTful-Rules.png)]()

### Most Important Routes
In the routes.rb (in the config folder), you can specify different rules to direct different HTTP request to appropriate controller/method. If you're going to follow the RESTful routes/rules, you could simply put something like below:
```
resources :products
```
This will allow all the 7 URL requests for /products to work and navigates different URL request to appropriate methods in the products controller. in console type:
```
rake routes
``` 
the result would be:

![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/RakeRoutes.png)

If you want to create non-RESTful routes, you can also do something like this:
```
get '/products/' => 'products#index'
get '/products/:id' => 'products#show'
#when the user wants to post information to /products/:id (e.g. products/1) have the products controller and edit method handle that request
post '/products/:id' => 'products#edit'
```
### Advanced Routing Rules (not important)
There are many other fancy ways of putting together routing rules but for now, please focus on what we have outlined above. If you want to do more fancy routing, you can go through the information below:

**Non-Resourceful Routes (see examples below)**
```
1. match 'photos/show' => 'photos#show', :via=> [:get, :post]
2. match ':controller/:action/:id/:user_id'
3. match ':controller/:action/:id/with_user/:user_id'
4. match 'exit'=> 'sessions#destroy', :as=> :logout (creates logout_url/logout_path)
5. match "/stories"=> redirect("/posts")
6. match "/stories/:name"=> redirect("/posts/%{name}")
7. root :to=> 'pages#main'
```