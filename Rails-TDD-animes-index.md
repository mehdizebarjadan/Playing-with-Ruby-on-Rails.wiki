###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [TDD](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD) > animes#index

Writing a test for index page where displays all the animes.
whenever using capybara for test you want to put it in a folder name **features**

**spec/features/list_animes_spec.rb**
```
require 'rails_helper'

RSpec.describe 'listing animes' do
  it 'displays list of existing animes' do
    anime1 = Anime.create(name: "naruto")
    anime1 = Anime.create(name: "bleach")

    visit '/animes'

    expect(page).to have_text(animes1.name)
    expect(page).to have_text(animes2.name)
  end
end

```
run the test:
```
rspec spec
```
you'll get an error   
...   
make the model 
```
rails g model Anime name:string
rake db:migrate
```
run the test:
```
rspec spec
```
you'll get an error   
...   
go to **config/routes.rb**
```
get 'animes' => 'animes#index'
```
run the test:
```
rspec spec
```
you'll get an error   
...    
make the controller   
**app/controller/animes_controller.rb**
```
class AnimesController < ApplicationControlller
end
```
run the test:
```
rspec spec
```
you'll get an error   
...   
make the index method
**app/controller/animes_controller.rb**
```
class AnimesController < ApplicationControlller
  def index
  
  end
end
```
run the test:
```
rspec spec
```
you'll get missing template error   
....   
**app/views/animes/index.html.erb**
```
<h1>Hello</h1>
```
run the test:
```
rspec spec
```
you'll get an error   
...   
**app/views/animes/index.html.erb**
```
<h1>naruto</h1>
```
run the test:
```
rspec spec
```
you'll get an error    
...   
**app/views/animes/index.html.erb**
```
<h1>naruto</h1>
<h1>bleach</h1>
```
and our test is passing. 
and there is a model spec that we have not implement it yet. the generator to create the Model, it automatically create a test for us. we delete that later.
we made the test pass but not in a right way, we hard coded these names in there

**app/controller/animes_controller.rb**
```
class AnimesController < ApplicationControlller
  def index
    @animes = Anime.all
  end
end
```
**app/views/animes/index.html.erb**
```
<% @animes.each do |a| %>
  <p><%= a.name %></p>
<% end %>
```


* [animes#new](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-new)
* [animes#create](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-create)
* [animes#show](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-show)
* [animes#edit](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-edit)
* [animes#update](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-update)
* [animes#destroy](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-destroy)