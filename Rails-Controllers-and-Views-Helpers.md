###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Controllers and Views](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Controllers-and-Views) > Helpers

## Helpers

Creating a resourceful route will also expose a number of helpers to the controllers and views in your application. In the case of resources :photos:

* **photos_path** returns /photos
* **new_photo_path** returns /photos/new
* **edit_photo_path(:id)** returns /photos/:id/edit
  * for instance,edit_photo_path(10) returns /photos/10/edit
* **photo_path(:id)** returns /photos/:id
  * for instance, photo_path(10) returns /photos/10

You can see which helpers are available through your routes by typing in the terminal.
```
rake routes
```
This allows you to do something like below:
```
def create
  ..
  redirect_to photos_path
end
def update
  ..
  redirect_to edit_photo_path(params[:id])
end
```
This will show you all the helpers available (just append _path to the name you see on the left).

Although some of these helpers are there to help you, we think it actually makes it harder and discourage you from using them. The reason we bring it up now is because you will probably see these helpers (anything that ends with _path) appear when you see other tutorials and we want you to be at least familiar with these terms and know what they are. We believe it's easier and better if you don't use any of these helpers so please have that in mind as you follow our tutorials and do the assignments.

For full documentation read: [Rails Routing from the Outside In](http://guides.rubyonrails.org/routing.html)

### Creating Custom Helpers
It's also possible to create custom helpers and make these available to your controller and views.  Later in one of the assignments, you will have the opportunity to get exposed to these as well.