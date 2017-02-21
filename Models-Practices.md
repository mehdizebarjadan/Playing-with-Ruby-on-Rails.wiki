###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Models](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Models) > Practices

# [Users](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Models-Practices#users-)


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
* it requires the presence of the all four fields.   
* it requires the age to be numeric.   
* it requires the first_name and the last_name to be at least 2 characters each.   
* it requires the age to be at least 10 and below 150 (look into http://apidock.com/rails/ActiveModel/Validations/HelperMethods/validates_numericality_of for some help).   
* use .errors and .errors.full_messages so that you can see/display the error messages when the validations are failing   
8. Using the Ruby console...
1. See if it allows you to insert some records when the fields are not meeting the validation rules we set (e.g. try to create a record where age is 5 or above 150, or where the first name is just one character, etc).
2. Make sure your console returns appropriate error messages when you try to save something that's not meeting the validation rules.
3. Know how to retrieve all users.
4. Know how to get the first user.
5. Know how to get the last user.
6. Know how to get the users sorted by their first name (order by first_name DESC).
See ordering rules and more here: http://guides.rubyonrails.org/active_record_querying.html#ordering
7. Get the record of the user whose id is 3 and UPDATE the person's last_name to something else. Know how to do this directly in the console using .find and .save.
8. Know how to delete a record of a user whose id is 4 (use something like User.find(2).destroy...).