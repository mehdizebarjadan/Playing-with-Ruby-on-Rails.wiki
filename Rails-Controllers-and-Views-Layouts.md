###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Controllers and Views](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Controllers-and-Views) > Layouts

## Layouts
We gave you the impression that when the controller loads the view, it just renders the view. What really happens is that the controller loads the view and passes the view to what's called the layout file. If your controller is called ProductsController it would initially look for a layout file called products.html.erb (in the views/layout folder). If this file doesn't exist, then it loads application.html.erb.

Now imagine that in your view file, you had several buckets of information such as one to hold the jquery information that would be executed as soon as the document is ready, one that has the HTML information for the left column (say your website is a two column layout), HTML information for the right column, one that you wanted to be inserted between the `<head>`   (e.g. unique title tag, unique JavaScript or CSS file you wanted to include, etc). 

In this case, let's re-organize our view files to look like below:

**/views/products/index.html.erb**
```
<% content_for :jquery do %>
   console.log('I am here!');
   $('body').append('hello!');
<% end %>
<% content_for :left_column do %>
   <h2>Left Column Information</h2>
   <p>Sample Data...</p>
   <img src='awesome.png' />
<% end %>
<% content_for :right_column do %>
   <h1>Main Content</h1>
   <p>Paragraph ...</p>
   <p>Another Paragraph</p>
<% end %>
<% content_for :head do %>
   <title>Welcome to my page!</title>
   <meta name='description' content='Description. This shows up in the search result' /> 
<% end %>
```
We can then create a new layout file that may look like below.

**/views/layouts/products.html.erb**
```
<!DOCTYPE html>
<html>
<head>
  <%= yield :head %>
  <%= stylesheet_link_tag    "application", media: "all", "data-turbolinks-track" => true %>
  <%= javascript_include_tag "application", "data-turbolinks-track" => true %>
  <%= csrf_meta_tags %>
  <script type="text/javascript">
    $(document).ready(function(){
      <%= yield :jquery %>
    });
  </script>
</head>
<body>
  <div class='container'>
    <div id='left_column'><%= yield :left_column %></div>
    <div id='right_column'><%= yield :right_column %></div>
  </div>
</body>
</html>
```

## Helpful Notes
1. Use **stylesheet_link_tag** to include necessary CSS files you need for that particular layout.
1. Use **javascript_include_tag** to include necessary javascript files you need for that particular layout.
1. Include **csrf_meta_tags** for cross-site request forgery protection.
1. You'll note that in Rails, when you create a new controller, it automatically creates a separate javascript file and a stylesheet file for each controller (e.g. /app/assets/javascripts/comments.js.coffee and /app/assets/stylesheets/comments.css.scss). By default the view file accesses the default layout file which is **/views/layouts/application.html.erb**. By default application.html.erb layout file accesses application.js and application.css which includes ALL JavaScript files and ALL CSS files that are available in the app/assets/javascripts and app/assets/stylesheets folder. This is fine for a small application but if you only need specific javascript files or stylesheet files for different controllers, it's recommended that you create a new layout file and only call the necessary JavaScript files and CSS files for that particular layout. In the assignment section, you'll get to practice the use of layout files.

### Why bother with a new layout?
You may be wondering why we even have to bother about creating a layout. This is a valid question and if your application is very simple you probably won't need any new layout file, but you can probably just use the application layout (the one that's automatically created when you start a new rails project).

Let's say that your application gets quite complicated and your view file has several components that need to be inserted in different places (like the left_content, footer content, jquery content, etc). Let's also say that your application requires several different looks: maybe one where it has a three column layout and another with a column layout. Let's also say that you're building a new backend for the admins and this interface looks completely different from the other view files you generated.  In these cases, it makes sense to have different layouts that the view file can leverage.

Also, let's say that one controller only needs access to 3 CSS files and 5 JavaScript files whereas another controller needs 10 completely different CSS and JavaScript files. Instead of loading all the CSS and the JavaScript files for all the controllers, by using a different layout (where each layout only retrieves the CSS/JS files it needs), you can make your web application run a little bit smoother as well. Also, we'll later introduce about 'Asset Pipeline' which minifies the CSS/JS files for you and combines them into a single file (one for the CSS and one for the js file). This is also possible because of the concept of a layout. This concept also appears when you study other MVC frameworks like .NET MVC.

### References
* [3 Structuring Layouts](http://guides.rubyonrails.org/layouts_and_rendering.html#structuring-layouts)