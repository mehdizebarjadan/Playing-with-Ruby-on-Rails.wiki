###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [TDD](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD) > animes#edit

* [animes#index](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-index)
* [animes#new](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-new)
* [animes#create](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-create)
* [animes#show](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-show)

**spec/features/edit_anime_spec.rb**
```
require 'rails_helper'

RSpec.describe 'editing anime' do
  it 'displays a form with values already prepopulated' do
    anime = Anime.create(name: "Naruto")
    visit "/animes/#{anime.id}/edit"

    expect(find_field('Name').value).to eq(anime.name)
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
get 'animes/:id/edit' => 'animes#edit'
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

  def create
    Anime.create(name: params[:name])
    redirect_to '/animes'
  end

  def show
    @anime = Anime.find(params[:id])
  end

  def edit
    @anime = Anime.find(params[:id])
  end
end
```
run the test:
```
rspec spec
```
you'll get an error    
...   
**app/views/animes/edit.html.erb**
```
<h1>Editing <%= @anime.name %></h1>
<form action="/animes/<%= @anime.id %>" method="post">
  <input type="hidden" name="authenticity_token" value="<%= form_authenticity_token %>">
  <input type="hidden" name="_method" value="patch">
  <label for="name">Name</label>
  <input id="name" name="name" type="text" value="<%= @anime.name %>">
  <input type="submit" value="Update Anime">
</form>
```

* [animes#update](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-update)
* [animes#destroy](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-destroy)