###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Controllers and Views](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Controllers-and-Views) > Patch / Delete

## Patch/Delete
Here are a few tips and tricks that you will definitely want to use when you are making your own RESTful resources and form stuff without form helpers or simple_form. These are not workarounds as much as they are the insight into how Rails does some of its magic as well as why it bothers to do it. After doing some of these things by hand, hopefully, you will start to realize just how much Rails does for you in the background, so be grateful!

### RESTful Forms - Using the PATCH Method
Ruby on Rails is a powerful development tool, which can be used to churn out polished products quite quickly. The trade off for such rapid development is that to get the speed, you must use the built-in tool Rails provides. This is especially true with the Rails form helpers. Using RESTful architecture and the form helpers, Rails forms are a breeze and can work seamlessly with your models. However, for some of our assignments, we ask you to build these HTML forms from scratch, so we should probably offer you a hand ourselves...Right?

If you don't know how to make your form for the edit/update routes using the correct HTTP method, fear not. By adding a hidden element to your form containing the following code:
```
<form method='post'>
    <input type="hidden"name="_method"value="patch">
</form>
```
You can achieve the correct result. What happens here is that most browsers (Chrome included), will only allow GET and POST requests to be sent. This code basically prepackages a PATCH request that can be unwrapped by a Rails server.

Credit due to this Stackoverflow comment (the answer under the most popular one--a good example of why it pays to be vigilant when searching the web for answers!)

## Delete Method - Using the DELETE Method
Another key RESTful tool that is much harder to make from scratch ( ie, without scaffolds) is sending a DELETE HTTP request. If you're using Rails 4 (this sometimes works for Rails 3), you can make this happen by using a link that resembles the following. In this example, we are using blogs as our resource:

<a href= "blogs/<%= blog.id %>" data-method='delete'>delete this blog!</a>
Notice that we embed some Ruby code in our href attribute. You could just hard code a number in there like "blogs/5" but we normally use a tool like this from within an iterator loop (like .each, for instance). This works because of a JavaScript file included in the scaffolding code, which automatically looks for data-method in the anchor tag and submits a post with the _method parameter set to delete, like in the form above.

If this doesn't work for you, consult this [article](http://stackoverflow.com/questions/4606860/rails-3-link-to-to-destroy-not-working?rq=1).