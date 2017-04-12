###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [TDD](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD) > animes#new

**spec/features/new_animes_spec.rb**
```
require 'rails_helper'

RSpec.describe 'new anime page' do
  it 'displays correct fields to create new anime' do
    visit '/animes/new'
    expect(page).to have_field('name')
  end
end
```
run the test:
```
rspec spec
```
you'll get an error   
...    
**config/routes.rb**
```
get 'animes/new' => 'animes#new'
```
run the test:
```
rspec spec
```
you'll get an error    
...   
**app/controller/animes_controller.rb**
```
class AnimesController < ApplicationControlller
  def index
    @animes = Anime.all
  end

  def new

  end
end
```
run the test:   
```   
rspec spec
```
you'll get an error    
...   
**app/views/animes/new.html.erb**
```
Hello
```
run the test:   
```   
rspec spec
```
you'll get an error    
...   
**app/views/animes/new.html.erb**
```
<form action="/animes" method="post">
  <input type="hidden" name="authenticity_token" value="<%= form_authenticity_token %>">
  <label for="name">Name</label>
  <input id="name" name="name" type="text">
  <input type="submit" value="Create Anime">
</form>
```
