###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [TDD](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD) > animes#destroy

* [animes#index](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-index)
* [animes#new](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-new)
* [animes#create](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-create)
* [animes#show](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-show)
* [animes#edit](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-edit)
* [animes#update](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-update)

**spec/features/destroy_anime_spec.rb**
```
require 'rails_helper'

RSpec.describe 'deleting anime' do
  it 'destroys anime' do
    Anime.create(name: "Naruto")

    visit '/animes'
    expect(page).to have_text("Naruto")
    click_button 'delete'
    expect(page).to_not have_text("Naruto")
  end
end
```
run the test:
```
rspec spec
```
you'll get an error    
...   
**app/views/animes/index.html.erb**
```
<% @animes.each do |a| %>
  <p><%= a.name %></p>
  <form action="/animes/<%= a.id %>" method="post">
    <input type="hidden" name="_method" value="delete">
    <input type="hidden" name="authenticity_token" value="<%= form_authenticity_token %>">
    <input type="submit" value="delete">
  </form>
<% end %>
```
run the test:
```
rspec spec
```
you'll get an error    
...   
**config/routes.rb**
```
get 'animes/:id' => 'animes#destroy'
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

  def update
    anime = Anime.find(params[:id])
    anime.name = params[:name]
    anime.save
   
    redirect_to '/animes'
  end

  def destory
    anime = Anime.find(params[:id])
    anime.destroy
    redirect_to '/animes'
  end
end
```