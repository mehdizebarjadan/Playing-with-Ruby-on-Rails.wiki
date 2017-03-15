###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Controllers and Views](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Controllers-and-Views) > Form Helpers

## Form Helpers
The form helpers are especially useful to let Rails handle creating forms based on your model. To cite the example of the API documentation:

The following code...
```
<% form_for :person, @person, :url => { :action => "create" } do |f| %>
  <%= f.text_field :first_name %>
  <%= f.text_field :last_name %>
  <%= submit_tag 'Create' %>
<% end %>
```
generates this HTML.
```
<form action="/persons/create" method="post">
  <input id="person_first_name" name="person[first_name]" size="30" type="text" />
  <input id="person_last_name" name="person[last_name]" size="30" type="text" />
  <input name="commit" type="submit" value="Create" />
</form>
```
All that these tools are doing are helping you generate proper HTML from the Ruby Model/objects. In fact, you don't need to use any of these helpers and we think it's actually better (educationally) if you don't use the form helpers in the beginning. This will help you understand what is happening behind the scene. Also, we have seen many developers get stuck on trying to get the form helpers to work that it would have saved them a lot of time if they just directly wrote the HTML output directly (instead of relying on these form helpers to generate the HTML for you).

For now, go through these form helpers quickly just to get a high-level understanding on what may be happening and later, you can decide to use these form helpers if you would like.

## Using Rail's Default Form Helper
The default form helper that's available in Rails starts by using the form_for method. You can pass an instance of the model and it will create the label, input type='text' or other form fields for you. Again, there is no magic here. It's just taking what you supply and at the end, creating an HTML output which you can also see if you were to have the rails server render this page. Use Google Chrome to right click and go to 'View Page Source' to see this.
```
<%= form_for(@post) do |f| %>
  <% if @post.errors.any? %>
   <div id="error_explanation">
     <h2><%= pluralize(@post.errors.count, "error") %></h2>
     <ul>
        <% @post.errors.full_messages.each do |msg| %=>
        <li><%= msg %></li>
        <% end %>
      </ul>
   </div>
  <% end %>
  <div class="field">
    <%= f.label :name %><br />
    <%= f.text_field :name %>
  </div>
  <div class="field">
    <%= f.label :title %><br />
    <%= f.text_field :title %>
  </div>
  <div class="field">
    <%= f.label :content %><br />
    <%= f.text_area :content %>
  </div>
  <div class="actions">
    <%= f.submit %>
  </div>
<% end %>
 ```
## Simple Forms
A simple form is a neat tool that makes form creation a lot easier! By identifying the column type for each field (whether it's string, number, foreign key to another table, text area, etc), it can quickly identify whether you need <input type='text'>, <textarea>, <select>, etc. For a web application that has a lot of information that needs to be filled out and which can get saved directly in the model, using simple_form could save you a lot of time and headaches.

All these tools/gems are super useful if you use it for exactly what they are built for but as soon as you need to customize some features and do something that the original gem/tool wasn't quite built for, you may end up spending hours/days tweaking something only to realize that it may have been way faster if you didn't use the gem at all. However, if you again use it for exactly what the gem was built for, it could save you a lot of time.

**full documentation:** [https://github.com/plataformatec/simple_form](https://github.com/plataformatec/simple_form)

**Example of using simple_form to build the form above**
```
<%= simple_form_for @post do |f| %>
<%= f.input :name %>
<%= f.input :title %>
<%= f.input :content %>
<%= f.button :submit %>
<% end %>
```
Make sure that you add simple_form in the Gem file as well.

### Advantages of using Form Helpers (important)
1. When using a form helper, it automatically adds a hidden attribute in the form called authenticity_token.   
This is used by Rails to prevent cross-site request forgery (please make sure you read the top response in http://stackoverflow.com/questions/941594/understanding-the-rails-authenticity-token). This is an important concept to understand. Even without using the form helpers, you can add the authenticity token manually and you'll get to practice this in one of the assignments.
1. When building a form with a lot of fields, using the 'simple_form' gem could save you lots of time!

### Disadvantages of using Form Helpers (important)
1. Developers may spend too much time studying these methods and get stuck too often trying to find the exact method that would produce the desired HTML output. As developers often have to work in multiple languages/frameworks, getting too comfortable with one framework's form helpers may also get them confused when jumping on to another framework who would most likely have very different syntaxes for its own form helpers.
1. These form helpers are great for building simple HTML strings. Whenever you have to customize the form more than what these gems are naturally built for, it normally takes way more time to customize the HTML form using these helper methods than if you were to simply write the HTML out on the view file.
1. For someone who is just learning to code, it may make the developer too reliant on the form helpers without truly understanding what these form helpers are doing behind the scene.