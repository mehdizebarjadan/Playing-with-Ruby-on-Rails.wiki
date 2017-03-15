###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Controllers and Views](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Controllers-and-Views) > Form / Hash Table / Security

## Submitting a Hash Table Using an HTML form

When you observe the codes generated from scaffolding, you'll see that the way they store the information in the form is unique.  For example:

```
<form action='/users/' method='post'>
  ...
  <input type='text' name='user[first_name]' />
  <input type='text' name='user[last_name]' />
  <input type='text' name='user[email]' />
  <input type='text' name='user[birthday]' />
  <input type='text' name='user[age]' />
  <input type='text' name='user[birth_place]' />
  <input type='text' name='user[hobbies]' />
  <input type='text' name='user[favorite_food]' />
  ...
</form>
```
The information submitted then becomes available by calling params[:user][:first_name] and params[:user][:last_name]. Storing all of the user information inside params[:user] allows us to do something like below:
```
User.create(params[:user])
```
Isn't this beautiful?!!!  If you didn't pass the information in the form via an array/hash-table, your code in the controller would have looked more like below.
```
User.create(first_name:params[:first_name], last_name:params[:last_name], email:params[:email], birthday:params[:birthday], age:params[:age], ..., favorite_food: params[:favorite_food])
```
Note that by passing the information via an array/hash-table, your controller is kept extremely concise!