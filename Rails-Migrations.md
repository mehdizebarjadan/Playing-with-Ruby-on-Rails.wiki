###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Models](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Models) > Migrations

1. **Migrations**    
 * **Purpose**    
            1. Rails Migration allows you to use Ruby to define changes to your database schema, 
            making it possible to use a version control system to keep things synchronized with 
            the actual code. If multiple developers are working on the code base, or you have 
            multiple machines with copies of the code base, using migrations will enable you to 
            keep all of the code synchronized with each update. Additionally, it is easier to 
            update the production database without requiring you to manually access the database 
            and make changes to it.

 * **rails g migration [name of the migration]**    
   (e.g. `rails g migration addNewColumnToBooks`)

 * **Functions**   
            1. create_table(name, options)   
            2. drop_table(name)   
            3. rename_table :old_name, :new_name   
            4. add_column :table_name, :column_name, :type, options   
            5. rename_column :table_name, :column_name, :new_column_name  
            6. change_column :table_name, :column_name, :type, options   
            7. remove_column :table_name, :column_name  
            8. add_index :table_name, :column_name, index_type    
            9.remove_index :table_name, :column_name   
            10. add_reference :table_name, :referenced_model, index:true   

 * **Different data types**   
            1. string - for small data types (less than 256 characters)   
            2. text - for longer text (more than 256 characters)   
            3. integer - for whole numbers    
            4. float - for decimals   
            5. datetime and timestamp - store the date and time into a column   
            6. date and time - store either the date only or time only (not used very often)   
            7. binary - for storing data such as images, audio, or movies (not used very often)   
            8. boolean - for storing true or false values   

2. **Rake**    
        1. rake routes   
        2. rake db:migrate   
        3. rake db:rollback - rollback the change; do this if you made a mistake   
            `rake db:rollback STEP=3` - rollback the last 3 changes made in the migrations.   


### To add a column to products:
```
rails generate migration AddCategoryToProducts
```

we go to **db/migrate/xxx_add_category_to_products.rb**
```
class AddCategoryToProducts < ActiveRecord::Migration
  def change
    add_column :products, :category, :string
    # remove_column :products, :name
  end
end
```
```
rake db:migrate
```
check the `schema.rb` file to make sure  

### in console:
```
Product.all
```

